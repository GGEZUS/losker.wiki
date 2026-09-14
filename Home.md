# losker

Touch-first **greetd greeter and ext-session-lock-v1 session locker** with a
built-in on-screen keyboard, written in Rust + GTK4 and wearing a
terminal/CRT phosphor look.

It exists because a tablet with no keyboard attached needs two things a
normal desktop takes for granted: a login screen you can type into with your
fingers, and a screen lock you can unlock the same way. losker is one binary
that does both, with the same CRT-terminal UI.

| invocation | role | auth |
|---|---|---|
| `losker` | greetd greeter (no keyboard at boot) | greetd IPC handshake |
| `losker --lock` | in-session **screen locker** (ext-session-lock-v1) | PAM against `$USER` |
| `losker --demo-g` | greeter UI without greetd/PAM, safe to run anywhere | fake |
| `losker --demo-l` | lock view in a plain preview window, never locks, PAM never armed | fake |
| `losker --config` | ratatui TUI for the look-and-feel config | — |
| `losker --version` | version | — |

## Highlights

- **Real locking.** Not a fullscreen window: an ext-session-lock-v1 lock
  surface. The compositor enforces that nothing renders above it, routes
  keyboard and touch into it, and disables its own keybinds while locked.
  On unsupported compositors it refuses to lock (exit 1) rather than fake it.
- **A keyboard that is part of the UI.** The OSK is drawn in cairo, styled
  by the same phosphor palette as everything else: typewriter-staggered
  QWERTY, shift that latches into caps (with an LED on the cap), a symbols
  layer covering every ASCII special character, and keypress feedback that
  inverts the keycap. The deck starts stowed behind a small tab so it never
  covers the screen uninvited.
- **CRT chrome.** Scanlines, vignette and glow over a phosphor palette
  derived from a single configurable accent color; every UI color is
  generated from it, and no config file yields the stock green, byte for
  byte (enforced by a unit test).
- **Spinning ASCII distro logos.** Pre-rendered 3D rotations baked into
  frame files: 10 distros out of the box, three resolution tiers each,
  three on-screen sizes, plus live generation for any fastfetch logo key.
- **One config, one TUI.** `/etc/losker/config.toml`, edited by hand or by
  the built-in ratatui configurator with a live logo preview.

## Requirements

- Linux + Wayland; a compositor speaking
  [ext-session-lock-v1](https://wayland.app/protocols/ext-session-lock-v1)
  for the locker role (niri, sway, hyprland ≥ some version, …)
- `gtk4` ≥ 4.12, `gtk4-layer-shell` ≥ 1.2 (build and runtime), `linux-pam`,
  `rustc` ≥ 1.92, `pkg-config`
- [greetd](https://git.sr.ht/~kennylevinsen/greetd) for the greeter role

## Quick start

```bash
cargo build --release && cargo test
losker --demo-g   # greeter UI, fake auth, safe anywhere
losker --demo-l   # lock view preview: ESC closes, password 'demo' grants
```

Then see [Installation](Installation).

## Pages

- [Installation](Installation): build, greeter setup (greetd + niri), locker
  setup (PAM, keybind supervisor, suspend hook), tested scope and what
  moves on other distros
- [Noctalia](Noctalia): coexisting with the noctalia shell (disable its
  suspend lock, fix its session menu; the two-config trap)
- [Updating](Updating): what system updates can and cannot touch, the watch
  list, the two-minute check
- [Configuration](Configuration): config.toml keys, the TUI, the theming
  system
- [OSK](OSK): how the on-screen keyboard is designed and drawn
- [Logos](Logos): the spinning ASCII art pipeline, tiers, regen recipes
- [Troubleshooting](Troubleshooting): known traps (PAM fallbacks, faillock
  lockouts, compositor quirks) and their fingerprints
- [Development](Development): architecture, testing, exit codes, hard-won
  platform lessons
