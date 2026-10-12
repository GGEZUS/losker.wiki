# Noctalia

[noctalia](https://github.com/noctalia-dev/noctalia) is a desktop shell with
its own lock screen, and it wires three paths into it: its lock keybind, a
pre-suspend lock, and the session menu. If losker owns locking on your
machine, those have to be taken away from noctalia, or you get two lock
screens racing (noctalia always wins the pre-suspend one).

Everything on this page was verified on 2026-09-14 against **noctalia 5.0.1**
on CachyOS, with niri as the compositor, and both edits were still in force
under **5.2.1** as of 2026-10-12: the explicit `[[shell.session.actions]]`
table survives noctalia rewriting its own settings.toml (observed through a
2026-09-29 rewrite), and the running 5.2.1 instance honors it. noctalia has
renamed these settings before (see the trap below); if its behavior does not
match this page, check your version's source before anything else. After
every noctalia update, re-check both edits: it is the top entry on the
[Updating](Updating) watch list.

## The two-config trap

noctalia has two config layers, and they do not do what the file names
suggest:

| file | keys | what it is |
|---|---|---|
| `~/.config/noctalia/settings.json` | camelCase | the legacy QML layer; some keys are dead leftovers |
| `~/.local/state/noctalia/settings.toml` | snake_case | the C++ layer that actually gates behavior |

`general.lockOnSuspend` in the json looks exactly like the switch you want.
It is dead. The real key lives in the toml. The kebab-case
`settings.schema.*` strings inside the binary are settings-panel i18n keys,
not file keys; the authoritative names live in noctalia's source tree
(`src/config/schema/config_schema.cpp`).

## 1. Disable the pre-suspend lock

noctalia locks the moment logind broadcasts `PrepareForSleep`, which is
always before any `sleep.target` hook can run. Disable it, do not try to
race it:

```toml
# ~/.local/state/noctalia/settings.toml
[lockscreen]
lock_before_suspend = false
```

## 2. Fix the session menu

The default session panel's Sleep button is a hardcoded lock-then-suspend
(`lock_and_suspend`) and is NOT gated by the key above. Define the five
actions explicitly, with Sleep downgraded to a plain suspend so your own
sleep hook owns locking:

```toml
[[shell.session.actions]]
action = "lock"
shortcut = "1"

[[shell.session.actions]]
action = "logout"
shortcut = "2"

[[shell.session.actions]]
action = "suspend"
shortcut = "3"

[[shell.session.actions]]
action = "reboot"
shortcut = "4"

[[shell.session.actions]]
action = "shutdown"
shortcut = "5"
variant = "destructive"
```

Restart noctalia after both edits (it does not reliably hot-reload the toml):

```bash
kill $(pgrep -x noctalia); niri msg action spawn -- noctalia
```

Adjust the respawn half for your compositor; noctalia is a regular process.

## What stays noctalia's

The session menu's Lock button still opens noctalia's own lock screen: the
actions enum (`lock`, `logout`, `suspend`, `reboot`, `shutdown`) has no
custom-command entry, so it cannot be pointed at losker. Bind a key to
losker instead
(see [Installation](Installation#keybind-respawn-supervisor)); pointing the
menu at losker would need an upstream noctalia feature.

## Rare: noctalia boots with no bar and ignores everything

noctalia can rarely boot-wedge: a silent UI-thread deadlock right after
startup. Symptoms: no bar or panels, SIGTERM ignored, its IPC socket dead,
and its log (`~/.cache/noctalia/noctalia.log`) stops mid-startup with no
error line. It is a noctalia bug, not a losker interaction; recovery:

```bash
kill -9 $(pgrep -x noctalia); niri msg action spawn -- noctalia
```

## Other shells

No other shell has been tested with losker. Nothing in losker talks to any
shell; the only conflict surface is the shell's own lock features, and the
rule is always the same: exactly one thing may own locking. Reports for
other shells are welcome.
