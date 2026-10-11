# Updating

What system updates can and cannot touch in an installed losker stack,
ranked by real risk, and the two-minute check worth running after the risky
ones. (Verified on Arch-family with pacman; the same logic applies to any
package manager: updates only overwrite files the packages own.)

## Updating losker itself

First, losker's own updates — that is `install.sh`, and it is the same
command for the first install and for every later update:

```bash
./install.sh          # from a clone; or with no clone at all:
curl -sSL https://raw.githubusercontent.com/GGEZUS/losker/main/install.sh | bash
```

What it does to a machine, precisely:

- replaces `/usr/local/bin/losker`; the previous build is kept as
  `losker.old`, and `./install.sh --rollback` swaps it back
- refreshes the files coupled to the binary: `/etc/losker/logos/`, the
  legacy `/etc/greetd/losker-ascii*.txt`, and the `losker-suspend-lock`
  helper — the last only where that helper already exists
- creates `/etc/pam.d/losker` only when it is missing; an existing one may
  be hand-tuned (faillock-free stacks) and is never rewritten
- never touches `/etc/greetd/config.toml`, `niri-greeter.kdl`,
  `/etc/losker/config.toml`, an existing suspend unit, or `/var/lib/losker`
- stamps the deployed commit into `/var/lib/losker/installed-commit` —
  that is what makes `./install.sh --status` meaningful and a
  current machine a no-op

The build runs the test suite first (~2 s); `--no-test` skips that gate,
`--force` rebuilds even when the stamp says current.

Devices without a toolchain (the touch tablet) update from the rolling
GitHub release. The building machine publishes it — one command that also
updates itself first:

```bash
./install.sh --release     # update here, test, then republish 'latest'
```

The release carries the tested x86_64 binary, an art tarball, and a commit
stamp. A device then updates with one word, `losker-update`, bootstrapped
once by typing this on the device (it installs the updater itself):

```bash
sudo sh -c 'curl -fsSL https://raw.githubusercontent.com/GGEZUS/losker/main/dist/losker-update | sh'
losker-update
```

`losker-update` verifies the downloaded binary actually runs before touching
the installed one, swaps it in by atomic rename (no half-written binary on
power loss), keeps the previous build as `losker.old` (`losker-update
--rollback` swaps back), refreshes the art, and stamps the commit exactly
like install.sh. It is a no-op when the stamp already matches the released
commit: reruns neither re-download nor bury `losker.old` under a duplicate
of the current build. Downloads retry on transient network errors and fail
with a message, not silence. On a device without a keyboard, run it from a
real terminal (foot) so sudo prompts inline; a graphical askpass over the
touch OSK is a mistype farm. For a device that cannot reach GitHub at
all, `./install.sh --push user@host` ships the fresh binary over ssh
instead. Either way, a running locker picks the new build up at its next
start; an update never disturbs a lock in progress.

The rest of this page is about the *other* kind of updates: what the
system's package manager can and cannot do to a deployed stack.

## Why updates mostly cannot break it

None of the deployed files are package-owned:

```bash
$ pacman -Qo /etc/greetd/niri-greeter.kdl /etc/pam.d/losker /etc/losker/config.toml /usr/local/bin/losker
error: No package owns /etc/greetd/niri-greeter.kdl
error: No package owns /etc/pam.d/losker
error: No package owns /etc/losker/config.toml
error: No package owns /usr/local/bin/losker
```

The same goes for the logo dirs, `/var/lib/losker/`, the niri config, the
suspend unit, and the desktop-shell settings. Package updates never
overwrite files they do not own.

The stack also fails visibly rather than dangerously:

- the locker **refuses to lock** (exit 1) instead of locking you out
- the greeter **watchdog restart-loops** instead of showing a dead screen
- the suspend hook **fails open**: worst case an unlocked resume, never a
  locked-out one

Keep your pre-losker greeter config as a rollback (one `cp` back plus
`systemctl restart greetd`), and the TTY stays available as the escape
hatch.

## Ranked watch list

1. **The desktop shell.** The most likely silent regression. Shells rename
   their settings (noctalia did), and the symptom is quiet: the shell's own
   lock screen returns on suspend and wins the race (the losker trace shows
   `::failed`, lock already held). After a shell update, suspend once and
   check whose lock screen appears. For noctalia: [Noctalia](Noctalia).
2. **pambase / PAM.** `/etc/pam.d/losker` is one line, but
   `auth include login` couples it to the package-owned `/etc/pam.d/login`;
   a pambase update can change what that pulls in, most notably the
   pam_faillock `deny`/`unlock_time` behavior (see
   [Troubleshooting](Troubleshooting#account-temporarily-locked-after-failed-passwords-or-test-runs)).
3. **greetd.** It does own `/etc/greetd/config.toml`, but updates drop a
   `.pacnew` next to your modified file instead of overwriting it; merge
   deliberately, do not blindly adopt. It also owns `/etc/pam.d/greetd`,
   the login-screen auth stack (same faillock note as above).
4. **gtk4 / gtk4-layer-shell.** ABI-stable in theory, but the UI leans on
   measured GTK sizing and CSS behavior. After a big toolkit bump, run the
   demos below before your next lock or reboot. One edge: if a library ever
   goes missing, the keybind supervisor respawns the failing binary about
   twice a second until you kill the parent `sh`; noisy, not harmful, and
   the trace or journal names the missing library.
5. **The compositor.** A niri (or sway) update changing ext-session-lock
   behavior is the only compositor change that touches this stack. If you
   build the compositor yourself, updates arrive only through your own
   flow; distro-packaged compositors arrive with the package manager.

## The two-minute check

After any update touching the shell, PAM, greetd, gtk4, or the compositor:

```bash
losker --demo-l    # lock view renders, the OSK raises and types
systemctl suspend  # wake: expect the losker lock screen, unlock once
```

For compositor or toolkit updates, also reboot at leisure (knowing the
rollback above is one `cp` away). Everything else in an update run is
irrelevant to the stack.
