# Wood CNC router

> Concept model. Nothing here has been built or certified. A qualified person must check the design before any use.

![Frame from the simulation](images/overview.png)

Nesting router for sheet material. A moving gantry carries a 12 kW spindle, a nine-spindle boring block and a sheet pusher over a six-zone vacuum table.

**[Film (MP4)](https://github.com/sergiudanstan/wood-cnc-router/releases/download/film-1/wood-cnc-router.mp4)**, recorded from the interactive simulation.

![Views](images/views.png)

## Main data

| Item | Value |
|---|---|
| Gantry travel, X | 2730 mm |
| Saddle travel, Y | 1270 mm |
| Spindle lift | 146 mm |
| Boring block lift | 236 mm |
| Vacuum table | 3100 × 1536 mm, six zones |
| Tools | one in the spindle, 8 in the carousel |
| Model | 76 bodies, about 5.5 t (large parts use estimated masses) |

## Working cycle

It routs two panels and a disc from a plywood sheet, bores two hole patterns and pushes the sheet onto the outfeed rollers.

![Cycle](images/cycle.png)

Routing, chips, vacuum hold-down and sound are illustrated, not simulated. The tool change is not animated.

## What was checked

- Start position: no parts overlap (exact check by the CAD kernel).
- Each axis moved on its own through its travel, sampled at intervals. The only contact left is the tools, brush skirt and pusher meeting the sheet, spoil board, table or hood.
- The full cycle ran in the physics simulation and every axis reached its target.

Not checked: strength, stiffness, vibration, welds, bolts, anchoring, cutting forces, and combinations of axis positions outside the cycle.

## Unresolved hazards

- **The moving gantry can crush.** The model has fences, two light curtains and bumpers, but none of them is sized or certified as a safety function.
- **Thrown parts or cutter pieces.** The hood has only a brush skirt. Small nested parts can also come loose when vacuum drops, so the spindle needs a vacuum interlock.
- **Wood dust can burn or explode.** The dust collector needs explosion protection, earthing and suitable placement.
- **Falling spindle and boring block** on power loss. They need brakes.
- **Only one emergency stop** is drawn, at the operator desk.

## Files

- `wood-cnc-router.step`: full assembly, in mm
- `model/`: parametric Partdown source (`main.asm.txt` is the assembly, `try_it.tab.txt` the scene)
