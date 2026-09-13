# Development

## Architecture

One crate, one binary, two roles selected at startup by argv. Greeter and
locker share the entire UI stack; the lock view (`src/ui/lock.rs`) builds
the same widgets minus greeter-only rows.

| Module | Job |
|---|---|
| `greetd_ipc` | greetd client: create_session / post_auth_message_response / start_session / cancel_session over the IPC socket. **Framing is `[len: u32 native endian][JSON]`, NOT newline-delimited JSON** (the original login bug, proven by trace) |
| `auth` | orchestrates the handshake; writes the trace |
| `sessions` | session list from `/usr/share/wayland-sessions/*.desktop` |
| `state` | persists last user + session to `/var/lib/losker/state.toml` |
| `config` | hand-rolled `/etc/losker/config.toml` parser (no toml dep) |
| `pam` | hand-rolled libpam FFI (no crates) for `--lock`; conv callback feeds the typed password to the first `PAM_PROMPT_ECHO_OFF` |
| `ui/mod.rs` | greeter view + shared wiring |
| `ui/lock.rs` | lock view (ext-session-lock-v1 session, one surface per monitor, shared password buffer) |
| `ui/theme.rs` | accent to `@define-color` token block; byte-identity with the stock palette |
| `ui/crt.rs` | scanline / vignette / bloom overlay |
| `ui/osk.rs` | the cairo OSK deck (see [OSK](OSK)) |
| `ui/ascii.rs` | frame-file parser, logo resolution, hero-fit sizing |
| `ui/theater.rs` | boot-log line theater (currently hidden in the views, still fed) |
| `tui/` | ratatui configurator (`--config`) |

Crates worth noting: gtk4-rs 0.11 (feature `v4_14`),
gtk4-session-lock 0.4 (feature `v1_2`, mandatory: it maps the session-lock
API of gtk4-layer-shell ≥ 1.2), ratatui + crossterm for the TUI. Everything
PAM and greetd is hand-rolled FFI, zero auth crates.

Boot chain (greeter role): `greetd` spawns `niri -c /etc/greetd/niri-greeter.kdl`,
niri fullscreens losker (window-rule, app-id-agnostic), losker speaks the
IPC handshake on `$GREETD_SOCK`; on successful login greetd tears the whole
greeter session down. If losker dies, the spawn line falls through to
`niri msg action quit`, so greetd restarts the greeter instead of showing a
dead screen.

## Exit codes

| code | meaning | wrapper |
|---|---|---|
| 0 | authenticated, unlocked | stop |
| 1 | lock refused: protocol unsupported, lock held by another locker, or `/etc/pam.d/losker` missing/empty | stop |
| 2 | gtk init failed (no display) | stop |
| 3 | lock lost without auth (compositor-side unlock, lock client killed) | respawn |
| 4 | PAM unusable at auth time, failed open (unlocked without auth) | respawn |
| other (101, 134/SIGABRT, ...) | crash; a panic inside a glib callback aborts (134), it does not exit 101 | respawn |

Exit discipline: the locker never exits while `is_locked()`. All exits go
through `request_exit`, which unlocks first and quits on `::unlocked`. A
SIGKILLed locker leaves the session locked (spec); niri and sway let a NEW
locker take over the dead lock, which is why the keybind is a respawn
supervisor.

## Testing

```bash
cargo test                # includes PAM canary + layout/theme invariants
losker --demo-g           # greeter UI, fake auth
losker --demo-l           # lock view preview: ESC closes, 'demo' grants
python3 tools/mock-greetd.py    # fake greetd speaking the true framing
tools/nested-lock-test.sh       # lock drills in a nested compositor
```

- **PAM canary rule: tests only ever authenticate a nonexistent user.**
  The service stack is `auth include login`, which pulls pam_faillock
  (deny=3): a test failing auth as a REAL user strikes that user's tally,
  and enough runs lock the real account for ten minutes. The canary user
  can never lock anything. If you write new PAM tests, keep that property.
- `--demo-l` is the no-risk way to iterate on lock UI: a plain fullscreen
  window, PAM never armed, ESC quits, the literal password `demo` plays the
  granted path.
- The nested drill harness acquires a lock, checks the conflict path
  (second locker exits 1) and the SIGKILL takeover path. Never run live
  lock tests and nested drills concurrently: a drill's blanket `pkill` can
  kill a live rescue locker.

### Invariants locked by unit tests

- No config file yields the byte-identical stock theme (token-block
  identity).
- The OSK layout: typewriter cascade, the right-edge BKSP/Enter column at
  equal width, Z in the A-to-S gap with shift staying wide, centered space,
  deck bounds.
- The symbols layer covers every ASCII special exactly once.
- The frame-file parser (delay clamps, separators) and the hero-fit
  constants.

## Platform lessons (GTK4 / Wayland / PAM)

Things that cost debugging time and are easy to reintroduce:

- **Lock-surface geometry**: niri protocol-kills commits whose buffer size
  differs from the acked configure; the exact-size `DrawingArea` backdrop
  in the lock view is the fix. See
  [Troubleshooting](Troubleshooting#niri-surface-dimensions-do-not-match-acked-configure).
- **No popups on lock surfaces**: tooltips/menus do not display while
  locked (gtk4-layer-shell). The UI is labels + cairo by design.
- **`can_target(false)` on a container blocks its children too**; GTK's
  input picker does not descend into untargetable widgets.
- **Overlay z-order is `add_overlay` order**; there is no reorder API in
  gtk4-rs 0.11.
- **CSS padding is ignored on labels** in this stack; use `min-*` for touch
  targets. GTK swallows CSS parse errors unless you hook
  `connect_parsing_error`.
- **Duplicate `@define-color` winners are unspecified**; every token is
  defined exactly once, generated in code.
- **greetd IPC is length-prefixed**, not line-delimited; a trace of the
  raw socket proves framing bugs fastest.
- **PAM deny-all fingerprint**: `pam_warn` with no `pam_unix` lines means
  the service file fell back to `other`.
- A panic inside a glib callback is SIGABRT (134), not exit code 101;
  supervisor wrappers must treat it as a crash.

## Trace

`auth::trace` writes to `/var/lib/losker/trace.log` when writable (greeter
context) and falls back to stderr otherwise (lock context), so the same
call site serves both roles. Allocation probes log window/art/OSK geometry
on a delay; they are the fastest way to answer "what size did GTK actually
pick".
