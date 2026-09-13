# Logos

The spinning distro logo is pre-rendered ASCII art: a Python pipeline turns
[fetch](https://github.com/areofyl/fetch)'s 3D rotation into static frames
baked into one text file, and losker just flips through them at runtime. No
animation code, no math at runtime; a frame file does all the work.

Ground truth for the shipped arch capture:

| | |
|---|---|
| Frames | 210 (one full revolution) |
| Canvas | 78 cols x 37 rows (high tier), constant every frame |
| Cadence | 50 ms/frame (fetch's native 20 fps) |
| Revolution | 210 x 50 ms = 10.5 s |
| File size | high 615 KB, medium 164 KB, low 45 KB |

## Resolution tiers and on-screen sizes

Two independent config keys combine:

- `logo_res = high|medium|low`: which baked capture tier to draw
  (`<key>.txt` / `<key>-med.txt` / `<key>-low.txt`; baked at fetch `--size`
  2 / 1 / 0.5, so higher tiers draw the same logo with finer characters).
- `logo_size = large|medium|small`: how much of the screen the logo fills
  (~100% / 65% / 40% of the safe box).

Measured on a 1080p panel (px scale with the screen; the `--config` TUI
shows live numbers for the selected logo/tier/size):

| res \ size | large | medium | small |
|---|---|---|---|
| **high** (78x37) | 987x950 | 611x588 | 423x408 |
| **medium** (40x19) | 964x929 | 627x604 | 386x372 |
| **low** (20x10) | 928x942 | 603x612 | 374x379 |

Layout rules: the logo is always vertically centered, and its fit budget
ends above the OSK dock tab's band. The deck may overlay the logo; the
tab's territory is off limits.

## The pipeline

### Ingredients

- **fetch**, vendored as a git submodule at `tools/vendor/fetch`. It points
  at the [GGEZUS/fetch](https://github.com/GGEZUS/fetch) fork (main @
  `1459018`) because upstream caps the canvas at 36 rows (`wcap =
  ANIM_WIDTH*3/5` in `apply_layout`), silently defeating `--size`; the
  fork's one-line patch scales `anim_width` by `size_scale`. Needs
  fastfetch installed, that is where the logo comes from. If upstream
  merges the fix, point `.gitmodules` at upstream and re-pin.
- **`tools/gen-ascii-art.py`**: the pipeline (capture, split, loop-find,
  normalize, write). `--logo KEY` selects any fastfetch builtin logo
  (`fastfetch --list-logos`, keys case-insensitive).
- **`tools/preview-art.py`**: terminal playback of the exact deployed file,
  parser and cadence included. Always eyeball before deploying.

### Step by step

1. **Capture.** fetch sizes its canvas from the `TIOCGWINSZ` ioctl on its
   controlling terminal: no pty, no output. The script opens a pty pair,
   sets the size (120x60 at `--size 1`, scaled up with the size), spawns
   fetch on the slave and reads frames off the master until quiet:
   `fetch -l arch --no-info --no-color --rotate-y -s 1 --frames 260`.
2. **Split.** fetch repaints in place: every frame starts with a
   cursor-home (`ESC[H`). Split on that, strip ANSI escapes and NULs, split
   rows. Keep leading spaces and every canvas row verbatim; trimming
   happens later, globally.
3. **Find the loop, by bounded near-match.** The obvious method, first
   byte-for-byte repeat of frame 0, is wrong: in a 2000-frame run the first
   exact realign lands around frame 1886, which mis-scales the rotation
   rate 10x (the "spinning like crazy" build). Instead, search a bounded
   window (frames 160-220) for the offset whose frame has the smallest
   Hamming distance to frame 1. The rate itself is measured ground truth:
   speed 1 is about 210 frames/rev at 20 fps.
4. **Normalize to the union bounding box** (the anti-jitter trick).
   Trimming each frame to its own silhouette makes the label size/position
   shift every frame and the logo visibly jitters. Instead compute ONE
   bounding box for the whole loop (union of every frame's non-blank rows
   and columns) and crop ALL frames to that box, padding blanks: every
   frame shares one canvas, the GTK label never re-layouts, and the
   runtime hero-fit does the scaling.
5. **Write the frame file:**

   ```
   # delay: 50
   <frame 0>
   ---
   <frame 1>
   ```

   The `# delay: <ms>` header sets cadence; the runtime parser clamps to
   16-1000 ms (default 100 if absent). Frames are separated by `---`; mid-
   art `#` characters are safe, only the exact `# delay:` prefix is a
   header. The parser (`parse_frames` in `src/ui/ascii.rs`) is a pure,
   unit-tested function; `preview-art.py` is a line-for-line mirror of it.
6. **Play.** A `glib::timeout_add_local` timer flips frames every `delay`
   ms. The timer closure must strongly own what it updates (label clone +
   frame data): state held only in build() locals is dropped when building
   ends, and a Weak reference freezes the animation on frame 0.

### Regenerating

```bash
git submodule update --init        # tools/vendor/fetch -> GGEZUS/fetch
make -C tools/vendor/fetch         # needs fastfetch installed
python3 tools/gen-ascii-art.py --size 2   --out assets/losker-ascii.txt       # high
python3 tools/gen-ascii-art.py --size 1  --out assets/losker-ascii-med.txt    # medium
python3 tools/gen-ascii-art.py --size 0.5 --out assets/losker-ascii-low.txt   # low
python3 tools/preview-art.py assets/losker-ascii.txt   # eyeball it first
```

The script prints what it found (`loop: 210 frames, wrap mismatch N chars,
78x37 canvas, 10.5s per revolution`): sanity-check that line before
deploying. Sanity gates per logo: frames in [160, 220], small wrap
mismatch, sane canvas.

All three tiers of any distro:

```bash
for size in 2 1 0.5; do
  case $size in 2) sfx="";; 1) sfx="-med";; 0.5) sfx="-low";; esac
  python3 tools/gen-ascii-art.py --logo cachyos --size $size --out "assets/logos/cachyos$sfx.txt"
done
```

Pre-baked distros in `assets/logos/`: arch, cachyos, debian, fedora,
ubuntu, linuxmint, opensuse, manjaro, endeavour, nixos. For logos not
shipped, install the generator and bake straight into the runtime dir:

```bash
sudo cp tools/gen-ascii-art.py /usr/local/bin/losker-genart
sudo cp tools/vendor/fetch/fetch /usr/local/lib/losker/fetch
losker-genart --logo void --size 2 --out /etc/losker/logos/void.txt        # high, ~15 s
losker-genart --logo void --size 1 --out /etc/losker/logos/void-med.txt   # medium
losker-genart --logo void --size 0.5 --out /etc/losker/logos/void-low.txt # low
```

The TUI's generate action passes the selected tier's `--size` automatically.

### Changing the pace

`--speed` divides the frame count (`--speed 2` is ~105 frames/rev, ~5.25 s
at 50 ms). For a different pace at the same smoothness, prefer regenerating
with a different `--delay`, or just edit the header (16 ms floor, 1000 ms
ceiling, enforced by the parser).
