# Food Printer (Ender 3)

A 3D printer converted into a food decorating machine. A food-safe edible pen is mounted on an Ender 3, and custom G-code moves the pen over food items such as a cup and a pancake and presses it to draw on them.

> **Course:** RSE2109 (Robotics) | **Type:** Team project | **Year:** [2024]

[Watch: printing on a drink (SEP2drink.mp4)](media/SEP2drink.mp4)
[Watch: printing on a pancake](media/SEP2pancake.mp4)

## Why we built it
[We wanted to automate the process of manually printing on food]

## How it works

1. The user activates the printer.
2. The Ender 3 moves the print head to the programmed coordinates.
3. A push-button motor presses the food pen's button to start printing.
4. The pen draws on the food item.
5. A roller belt spins [to advance/position the food item. Edit or delete if this is wrong].
6. The print is confirmed by the user.

![Sequence diagram](docs/sequence-diagram.png)

### The key trick
The G-code never extrudes filament. Instead, it enables cold extrusion (`M302 P1`) and uses the extruder motor (`E` axis) to drive the pen-pressing mechanism. Each stroke moves the X axis while the extruder motor turns by -80 mm, which presses the pen for the length of the stroke.

[Check this paragraph against how your mechanism really works, and fix it if the push-button motor is separate from the extruder.]

## Hardware

| Part | Purpose |
|------|---------|
| Creality Ender 3 | XYZ motion platform |
| Edible food pen | Draws on the food |
| Custom 3D-printed pen mount | Holds the pen on the print head (`cad/`) |
| Push-button motor | Presses the pen to start and stop drawing |
| Roller belt | [What it does] |

## Repository layout

```
food-printer-ender3/
├── README.md
├── generate_gcode.py          # Generates the G-code files
├── gcode/
│   ├── print_on_cup.gcode
│   └── print_on_pancake.gcode
├── cad/
│   └── stl/                   # 3D-printable pen mounts
├── docs/
│   └── sequence-diagram.png
└── media/                     # Demo videos
```

## Using it

### 1. Print the mounts
Print the parts in `cad/stl/`. [Material, layer height, infill, supports.]

### 2. Generate the G-code
Ready-made files are already in `gcode/`. To regenerate them or change the pattern:

```bash
python generate_gcode.py cup     -o gcode/print_on_cup.gcode
python generate_gcode.py pancake -o gcode/print_on_pancake.gcode

# Custom stroke positions (Y values in mm)
python generate_gcode.py cup --ys 145 155 165 -o gcode/custom.gcode
```

Requires Python 3.9 or newer. There are no other dependencies.

### 3. Print
1. Mount the pen and fix the food item in place.
2. Load the G-code onto the Ender 3 (SD card or USB).
3. Start the print and watch the first stroke.

## About the G-code

Each file follows the same pattern: a startup sequence, then one repeated block per stroke, then a park-and-home sequence.

| Command | What it does |
|---------|--------------|
| `M302 P1` | Allow extruder moves with a cold hotend |
| `M201 X3000 Y3000 Z100` | Set max acceleration (mm/s²) |
| `G28` | Home all axes |
| `M106 S2` / `M107` | Fan on at about 0.8%, then off [say why the fan is pulsed] |
| `G1 X145 Y<y> F5000` | Fast travel to the stroke start |
| `G92 E0` | Zero the extruder position |
| `G1 E-80 X45 F700` | Slow stroke along X while the pen is pressed |
| `G4 P1000` | Pause for 1 s after each stroke |

**Cup vs pancake:** the cup is tall, so the head parks at **Z93** and moves in two steps (Z first, then XY). The pancake is flat, so the head parks at **Z10** and moves in one combined step.

Both files draw 4 strokes at Y = 145, 160, 175 and 190, each sweeping from X = 145 to X = 45.

## Challenges and what we learned
- The pen mount initially did not hold the pen straight, so we redesigned it to have a firm grip while keeping the pen facing the food surface directly 
- The original G-code was written by hand, with the same block copied for every stroke. Writing `generate_gcode.py` made it easy to change the pattern and fixed several wrong comments.

## Future improvements
- Convert images or SVGs into toolpaths automatically
- Add a sensor to detect the food surface height instead of using fixed Z values
- Support curved strokes, not just straight lines along X


## Credits
Course project for RSE2109 from Singapore Institute of Technology 
