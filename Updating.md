# Updating

What system updates can and cannot touch in an installed losker stack,
ranked by real risk, and the two-minute check worth running after the risky
ones. (Verified on Arch-family with pacman; the same logic applies to any
package manager: updates only overwrite files the packages own.)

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
