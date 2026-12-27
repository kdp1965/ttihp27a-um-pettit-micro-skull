![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Micro Skulls: VGA in a Tiny Tapeout micro tile

Skulls drifting across a VGA display, from 39 flip-flops and about 235 gates in the experimental
IHP sg13cmos5l **micro tile** of ttihp27a (86.40 x 68.04 um; `tiles: "micro"`, with only `clk`,
`rst_n`, `ui_in` and `uo_out`). The top module is `tt_um_pettit_micro_skull`. It is the
[gf180mcu Micro Skulls](https://github.com/kdp1965/ttgf26e-um-pettit-micro-skull) of ttgf26e, with
the reset made asynchronous (every flop of this library has a reset pin) and hardened on a tile
whose Metal2 power stripes sit in the die margins ([HARDEN.md](HARDEN.md)).

![The display](docs/skulls.png)

**[Open it in the VGA Playground](https://vga-playground.com/?repo=https://github.com/kdp1965/ttihp27a-um-pettit-micro-skull)**: the design running in the browser, with its Verilog beside it.

The 48 x 48 skull is symmetric, so only its half is stored, as logic. It repeats every 256 pixels
and 256 lines, and it moves because its two counters wait a little more or less than a whole
period in the blanking. [The datasheet](docs/info.md) has the details.

| | |
|---|---|
| `src/` | `tt_um_pettit_micro_skull.v`, the design; `skull_rom.v`, the half picture (generated) |
| `tools/skull.py` | The skull (drawn from a few shapes), the ROM generator, a model of the chip, and a frame as a PNG |
| `test/` | cocotb bench: every clock against the model (`make`, or `make GATES=yes` on the hardened netlist) |
| `fpga/` | The design on the Tiny Tapeout FPGA breakout: `make`, `make upload` |
| `harden/` | Local LibreLane harden on the margin-stripe tile (`recipe.json`, `flow.py`): `make harden TAG=k1`, then `make promote RUN=runs/k1`; [HARDEN.md](HARDEN.md) is the log |
| `local_build/` | The GDS, LEF and netlists of the clean local run that the `gds` workflow publishes and prechecks (`custom_gds`), and which passes the shuttle's own micro tile container check |

To change the picture, edit `bone()` in `tools/skull.py` and run
`python3 tools/skull.py rom > src/skull_rom.v` (`python3 tools/skull.py show` prints it).
