# First Light at the Purr & Crumb

[![make.fun competition](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf.svg)](https://make.fun/bounty/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)
[![rank](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/fouroneadoa/cat-christmas-bakery-20261224/rank.svg)](https://make.fun/bounty/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)
[![reward](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/fouroneadoa/cat-christmas-bakery-20261224/reward.svg)](https://make.fun/bounty/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)

A cat secretly running a Christmas bakery, caught at first light: at six
o'clock on 24 December, before any human arrives, the ginger baker of the
Purr & Crumb is piping icing onto a gingerbread house, a tray of mince pies
in the other paw, flour on its nose and paw prints across the counter. The
door sign says CLOSED / NO HUMANS; the brick oven is already firing, the
stollen is iced, and dawn is coming up over snowy rooftops outside.

`main.py` is a standard-library-only Python program. It draws the picture
with its own supersampled (2x) scanline rasterizer - polygons, ellipses,
bezier strokes, gradients, seeded paper grain - using real glyph outlines
(extracted at build time from DejaVu Serif Bold and embedded as data) for
the lettering, box-downsamples to 1024x1024, and writes a PNG with a
hand-rolled zlib encoder to `$MAKEFUN_OUTPUT_DIR/entry.png`
(falling back to `$OUT_DIR`, then `/output`).

Run: `MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py`

Entry for the make.fun bounty "A Cat Secretly Running a Christmas Bakery:
Picture Contest". MIT licensed.
