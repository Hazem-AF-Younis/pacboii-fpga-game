# PACboii: a PAC-MAN-style maze game in VHDL (Altera DE2)

Final project for EE 4750 Advanced Digital Design at UW–Platteville (December 2018), by Joshua Afolabi, Brandon Dane, Lucas Gonçalves, Alex Giberson and Hazem Younis.

PACboii runs on an Altera DE2 board (Cyclone II EP2C35) and draws to a 640×480 VGA monitor.

![PACboii on the monitor](docs/screenshot.png)

## How it plays

- Four push buttons move the player up, down, left and right.
- The maze walls and boxes are constants measured in pixels; the game checks the player's position against them, so neither PACboii nor the ghost can move through a wall.
- The score goes up by one for each pill eaten. PACboii wins by eating every pill before the ghost catches it.
- A switch chooses whether the player controls PACboii or the ghost, and a reset switch puts everything back at its starting position.

## How it is built

| File | What it does |
|---|---|
| `vgaA.bdf` | Top-level block diagram, Quartus project `vgaA.qpf` / `vgaA.qsf` |
| `VGASYNC.vhd` | 640×480 VGA sync generator (pixel row and column counters, sync pulses) |
| `msgHello.vhd` | Game logic and drawing: movement, wall checks, pills, score, banner |
| `Maze.vhd` | Maze layout |
| `CHAR_ROM.VHD`, `PACBOY.mif`, `PACBOY2.mif` | Character ROM with the 16×16 PACboii and ghost sprites |
| `RANDN_ROM.vhd`, `randnnn.mif` | Second on-chip ROM used by the game logic |
| `clock_div.vhd`, `clkdiv.vhd` | Clock dividers for game speed and the VGA pixel clock |
| `YAKUZA_CONV.vhd` | Turns each 1-bit pixel into 10-bit red, green and blue values (yellow or black) for the DE2 VGA DAC |
| `pacboy*.xlsx` | Sprite bitmaps worked out cell by cell before writing the MIF files |
| `docs/report.pdf` | Final report |

![PACboii sprite bitmap](docs/pacboii-sprite-bitmap.png)

## Opening it

Open `quartus/vgaA.qpf` in Quartus II (13.0sp1 or another release with Cyclone II support), compile, and program the DE2.

More projects: [hazem-af-younis.github.io/projects](https://hazem-af-younis.github.io/projects/)
