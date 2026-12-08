# String Art

**Portrait string art G-code for a stock 3D printer.**

A wooden board with hand-set nails is clipped to the print bed. The hotend nozzle is replaced by a thread nozzle on the same axis. For each line the printer travels above the nail tops, drops just outside the nail circle, and slides along the outside behind the next nail, so the thread wraps it. The nozzle never has to fit between nails, so its tip size does not limit the nail count.

A single self-contained HTML file, like the coil winder. No build step, no dependencies, no server. Open `index.html` and it runs. Photos stay on your computer.

---

## What it does

- Loads a photo. You drag and zoom it inside the nail circle and set brightness, contrast and gamma.
- Solves the nail order with a greedy solver: from the current nail, it picks the line through the darkest part of what is left of the picture, then lightens those pixels by one thread's real darkness.
- Stops by itself once one more line would make the board darker than the photo. That is usually 600 to 1,500 lines on a 19 cm board with 0.15 mm thread.
- Shows a preview drawn at the real thread width, close to what the board will look like.
- Finds the board's centre and rotation on the bed from X/Y readings over three nails, plus an optional centre mark. It flags any nail more than 0.5 mm off.
- Writes the G-code, a nail-order CSV, a preview PNG, and a short alignment check file.
- Reports thread length, run time, the most wraps on any nail, and any move that leaves the bed.

---

## You need

| | |
|---|---|
| Printer | Ender 3 class, stock Marlin, 220 × 220 bed |
| Nozzle | A thread or wire nozzle in place of the hotend nozzle, on the same axis |
| Board | 220 × 220 mm, 12 mm plywood or MDF, painted white |
| Nails | 1.2 × 20 mm panel pins, 8 mm deep, 12 mm proud; 180 by default |
| Thread | Black polyester sewing thread, about 0.15 mm, fed from a spool above the head |
| Template | A 1:1 paper template of the nail circle, printed at 100% |

---

## Quick start

> [!WARNING]
> **Never send `G28 Z` with the board on the bed.** The nozzle would drive into the nails long before the Z switch trips. The generated files never send it. Homing X and Y is safe, because neither moves Z.

> [!CAUTION]
> **Do not press *Stop print* while the nozzle is low.** Creality's abort runs `G28XY` at the current height, which drags the nozzle through the nails. Pause, raise Z clear, then stop.

**1 — Make the board.** Tape the paper template to the painted board and prick every mark. Drill 1.0 mm pilot holes 8 mm deep, using tape on the bit as a depth stop. Tap each nail in until it bottoms out. Pencil the centre cross back on the board.

**2 — Clip it to the bed** near the middle, with nail 0 roughly toward +X (right). Number the nails counter-clockwise seen from above.

**3 — Measure where it landed.** Raise Z by hand and send `G28 X Y`. Jog the nozzle just above nail 0, nail 60 and nail 120, look straight down, and read X/Y off the LCD. Type them into panel 04.

**4 — Make the string art.** Load a photo, set the crop and tone, and press *Make string art*. Check the preview and the notes.

**5 — Check the alignment.** Save and run the check file. It stops over the centre and each reference nail. If the nozzle sits over each nail, the alignment is good.

**6 — Run it.** Rest the nozzle on a sheet of paper on the bare board centre, then start the G-code. It sets Z0 there, lifts above the nails, homes X/Y, and pauses for you to tie the thread on the start nail. At the end it pauses again so you can tie off.

---

## Settings that matter

| Setting | Default | Notes |
|---|---|---|
| Nails | 180 | 3.32 mm pitch on a 190 mm circle; 2.1 mm gap between 1.2 mm nails |
| Min nail skip | 20 | Shorter chords make the nozzle reach far past the gap |
| Line weight | 1 | 1 = one thread's real darkness. Raise it for fewer, bolder lines |
| Travel Z | 15 mm | Must clear the nail tops |
| Wrap Z | 2 to 8 mm | Climbs 0.15 mm per visit to a nail |
| Path outside nails | 4.7 mm | Nail radius + thread + nozzle tip radius + clearance + placement error |
| Z feed | 300 mm/min | Z is the slowest axis and sets most of the run time |

---

## Status

First version, tested in a browser with a synthetic face only. It has not been run on a printer yet. Watch the first wraps closely, and try a short test board before a full portrait.
