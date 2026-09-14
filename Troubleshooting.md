# Troubleshooting

Known traps, ordered by how much they hurt. Each entry has the fingerprint
(the observable symptom) and the fix.

## Every password refused at unlock, forever

Fingerprint: wrong password always; journal shows `pam_warn` lines with NO
`pam_unix` lines under the losker service.

Cause: `/etc/pam.d/losker` is missing or empty, so PAM falls back to its
deny-all `other` stack. Cruel detail: `pam_start` still succeeds, so the
failure surfaces only as every-auth-denied. Fix:

```
# /etc/pam.d/losker
auth include login
```

losker refuses to lock (exit 1) when this file is missing or empty, so you
should never meet this from the locker itself; you meet it from PAM stacks
copied by hand.

## "Account temporarily locked" after failed passwords or test runs

Fingerprint: even the CORRECT password is denied; no `pam_unix` journal line
for it (faillock denies pre-auth).

Cause: `/etc/pam.d/losker` is `auth include login`, which pulls in
**pam_faillock** (default deny=3). Three failed attempts, real or from
anything else authenticating as you through this stack, lock the account
for the faillock timeout. Escape hatch on a locked machine: switch to a TTY
(Ctrl+Alt+F3; its per-service tally is untouched), log in, and run
`faillock --user <you> --reset`.

Two corollaries:

- **Never let tests authenticate a real account.** losker's PAM test canary
  authenticates a nonexistent user, which can never strike a real tally.
  If you hack on pam code, keep it that way; see
  [Development](Development#testing).
- On a touch-only device, three fat-fingered OSK passwords locking the
  machine for ten minutes is its own incident. Use a faillock-free stack
  for this service (`auth sufficient pam_unix.so` style) or relax
  `deny`/`unlock_time` in `/etc/security/faillock.conf`.

## Greeter crash-loops at boot

Fingerprint: the greeter session starts and dies repeatedly; the compositor
restarts it (that is the watchdog doing its job).

Cause: missing `NO_AT_BRIDGE=1 GTK_USE_PORTAL=0` on the spawn line. The
greeter session has no a11y/portal buses and GTK's machinery for them
crash-loops without these. Fix on the
[Installation](Installation#greetd-greetd) page.

## Greeter screen is doubled / the OSK is half off-screen

Cause: the compositor auto-picked a 2x output scale on a touch panel,
halving the logical viewport. Fix: pin the scale in the greeter compositor
config (`output "eDP-1" { scale 1.0 }`).

## Lock surface is blank, but typing still unlocks

Fingerprint: unlock by keyboard works; the screen is fully black.

Cause class: the lock window has no child attached (a build regression
showed exactly this once). The fix in-tree is the child being set in
`build_lock_view`; if you fork and the screen goes black, check that first.
The alloc trace line (window + art geometry) exists to make this class of
bug visible without guessing.

## niri: "Surface dimensions do not match acked configure"

Fingerprint: the lock acquires and immediately dies on some machines;
journal shows the protocol error from Smithay.

Cause: niri protocol-kills any lock-surface commit whose buffer size
differs from the acked configure, and GTK's first frame races the configure
at the window's natural size. Known-useless mitigations: `set_default_size`
(clamped by natural size), `set_size_request` (sets a minimum, not the
size), frame freezes (no GTK4 symbols), settle delays alone. The fix that
holds: an exact-size transparent `DrawingArea` backdrop as the overlay's
main child, pinning the window's measured size to the monitor so every
frame matches the configure. It is in-tree; if you fork the lock view, keep
it.

## Logo animation frozen on frame 0

Cause: the frame-flip timer holds its state in `Weak` references or build()
locals that were dropped. The timer closure must strongly own the label
clone and the frame data. See [Logos](Logos#the-pipeline).

## Logo visibly jitters while spinning

Cause: frames were trimmed per-frame (each to its own silhouette) instead
of to the union bounding box of the whole loop, so the label re-layouts
every frame. The shipped pipeline normalizes correctly; if you regenerate
with a modified script, re-read step 4 of the pipeline.

## CSS changes do nothing

Two flavors:

- **GTK swallows CSS parse errors silently.** losker logs them via
  `connect_parsing_error`; check the trace/journal when a sheet misbehaves.
- **`padding` is ignored on GTK4 labels in this stack.** `font-size`,
  `color`, `min-width`, `min-height` all apply; padding (shorthand and
  longhand) does not. Build touch targets from `min-*`.

## A second locker exits 1 instead of locking

That is the conflict path working as designed: only one client may hold the
ext-session-lock. If a previous locker was SIGKILLed, the session is still
locked (spec behaviour) and a fresh `losker --lock` takes over the dead
lock (niri logs "replacing existing dead lock"). This is why the keybind is
a respawn supervisor; see [Installation](Installation#locker---lock).

## The wrong lock screen appears on suspend or from the session menu

Symptom: suspending (or the shell's Sleep button) shows the desktop shell's
own lock screen instead of losker, and a sleep hook like
[Installation: suspend locking](Installation#suspend-locking-systemd-sleep-hook)
seems to never run: the losker trace shows `::failed`, lock already held.

Fingerprint: two lockers, and the shell's one wins the race. Desktop shells
lock on logind `PrepareForSleep`, which fires before any `sleep.target`
hook, so a hook can never win. Disable the shell's suspend-lock instead of
racing it: for noctalia that is two settings edits
([Noctalia](Noctalia)); note that the session menu's Sleep button is a
separate hardcoded lock-then-suspend that needs its own fix. The same
applies to any other shell with a lock feature: exactly one thing may own
locking.

## Where the diagnostics go

- Greeter: `/var/lib/losker/trace.log`. greetd gives the greeter a private
  `/tmp` (PrivateTmp), so /tmp and stderr are useless there.
- Locker: `/var/lib/losker/trace.log` when your user can append there (the
  ACL one-liner on [Installation](Installation)); otherwise stderr, i.e. the
  user session journal (`journalctl --user -b | grep losker`).
