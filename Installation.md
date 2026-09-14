# Installation

## Build

```bash
cargo build --release && cargo test
```

Dependencies: `gtk4` (≥ 4.12), `gtk4-layer-shell` **≥ 1.2** (the session-lock
API lives in the C library, the Rust crate only wraps it;
`pacman -S gtk4-layer-shell`), `linux-pam`, `rustc ≥ 1.92`, `pkg-config`.
The greeter role does not need gtk4-layer-shell at runtime, only `--lock`
does.

Install the binary:

```bash
sudo cp target/release/losker /usr/local/bin/
```

## Greeter (greetd)

losker is a greetd greeter client: greetd runs the compositor, the
compositor runs losker fullscreen, and losker talks to greetd over its IPC
socket (`$GREETD_SOCK`) to drive the login handshake. The reference setup
uses niri as the greeter compositor; any compositor that can fullscreen a
window works, but the snippets below are niri.

### `/etc/greetd/config.toml`

```toml
[terminal]
vt = 1

[default_session]
command = "niri -c /etc/greetd/niri-greeter.kdl"
user = "greeter"
```

Enable the service: `systemctl enable greetd`. The repo ships both config
templates (`greetd-config.toml`, `niri-greeter.kdl`) ready to copy.

### `/etc/greetd/niri-greeter.kdl`

The four things that matter:

```kdl
// 1. pin the output scale: auto-pick can double the scale on touch panels,
//    halving the logical viewport and pushing the OSK deck off-screen
output "eDP-1" { scale 1.0 }

// 2. fullscreen whatever the greeter shows, without caring about app-ids
window-rule { open-fullscreen true }

// 3. host losker with the a11y/portal buses disabled, and fall through to
//    a quit so greetd restarts the greeter if losker ever dies
spawn-at-startup "sh" "-c" "NO_AT_BRIDGE=1 GTK_USE_PORTAL=0 losker; niri msg action quit --skip-confirmation"
```

**`NO_AT_BRIDGE=1 GTK_USE_PORTAL=0` is not optional.** The greeter session
has no accessibility or portal buses; GTK's machinery for them crash-loops
without these variables. Plain `gtk4::init()`, no `GtkApplication`.

The trailing `niri msg action quit` is the watchdog: if losker dies, niri
exits, greetd restarts the greeter session instead of showing a dead screen.
On successful login greetd tears the whole greeter session down itself.

### Files the greeter needs on the machine

The login form prefills its username from the last successful login
(`/var/lib/losker/state.toml`). On a machine with no state file yet it
derives the single human account from `/etc/passwd` (uid ≥ 1000, real
login shell). If neither resolves, the field stays empty and submit
refuses rather than guess: the form displays the username but has no
username entry. Single-user machines (the design target) always prefill
correctly; on a shared machine, seed it once by hand:

```bash
echo 'user = <name>' | sudo tee /var/lib/losker/state.toml
```

| path | what |
|---|---|
| `/usr/share/wayland-sessions/*.desktop` | the session picker source (package-provided) |
| `/etc/greetd/losker-ascii.txt` | the legacy spinning logo (or distro logos, below) |
| `/etc/losker/logos/*.txt` | pre-baked distro logo tiers, world-readable (user `greeter` reads them) |
| `/var/lib/losker/` | runtime state + `trace.log`, writable by user `greeter` |

### Distro logos

```bash
sudo mkdir -p /etc/losker/logos
sudo cp assets/logos/*.txt /etc/losker/logos/
sudo chmod 644 /etc/losker/logos/*
sudo cp assets/losker-ascii.txt assets/losker-ascii-med.txt assets/losker-ascii-low.txt /etc/greetd/
```

Missing tiers fall back to the plain capture, so a partial install never
breaks boot; it just ignores `logo_res`. See [Logos](Logos).

## Locker (`--lock`)

### PAM service file

The lock authenticates `$USER` through PAM service `losker`:

```
# /etc/pam.d/losker
auth include login
```

**This file is load-bearing.** If it is missing or empty, PAM falls back to
its deny-all `other` stack: `pam_start` still succeeds and EVERY password is
refused, a permanent lockout. The binary therefore refuses to lock (exit 1)
when the file is missing or empty, instead of locking you out. See
[Troubleshooting](Troubleshooting) for the fingerprint of this failure and
for the pam_faillock interaction.

On a touch-only device, consider a faillock-free stack for this service
(`auth sufficient pam_unix.so` style) or relaxed `deny`/`unlock_time` in
`/etc/security/faillock.conf`: three fat-fingered passwords locking a
keyboard-less device out for ten minutes is its own incident.

### Keybind: respawn supervisor

Wrap the lock keybind in a supervisor keyed on exit codes (table in
[Development](Development#exit-codes)):

```kdl
Mod+Shift+L hotkey-overlay-title="Lock Screen: losker" {
    spawn-sh "sh -c 'while :; do NO_AT_BRIDGE=1 GTK_USE_PORTAL=0 losker --lock; rc=$?; [ $rc -eq 0 ] || [ $rc -eq 1 ] || [ $rc -eq 2 ] && break; sleep 0.5; done'";
}
```

Why the loop: if the lock client dies, the session stays locked (spec
behaviour; outputs stay blanked, keybinds stay dead). niri and sway let a
new locker take over a dead lock, so a respawned instance recovers the
screen. Without the wrapper, recovery is SSH or a VT. The `NO_AT_BRIDGE`
pair matters in-session too, same crash-loop risk as the greeter.

### Cleanup

The lock surface is not a regular window: any old window-rule matching a
lock window title (the pre-rewrite locker used title `osk-lock`) is dead
weight that only masks bugs. Remove it.
