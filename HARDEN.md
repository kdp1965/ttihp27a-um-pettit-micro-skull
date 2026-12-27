# Hardening Micro Skulls on the ttihp27a micro tile

The log of fitting `tt_um_pettit_micro_skull` (the gf180mcu Micro Skulls of ttgf26e) on the IHP
sg13cmos5l micro tile of ttihp27a: 86.40 x 68.04 um, a core of 4877 um2 (16 rows of 168 sites of
0.48 um), routing on Metal1 to Metal3, with only `clk`, `rst_n`, `ui_in` and `uo_out`. The flow is
the one worked out for the MicroCPU and the ADPCM on this shuttle (their HARDEN.md files hold the
reasoning): `harden/configure.py` merges `src/config.json`, the tile and `harden/recipe.json`,
`harden/flow.py` adds two steps to LibreLane's Classic flow, `make harden TAG=x` runs it.

## The recipe (2026-12-26)

`harden/recipe.json` is the margin-stripe tile as promoted for the MicroCPU (mc2e) and the ADPCM
(ma1e) the same day. The template's Metal2 power stripe pairs sit 3.24-6.36 and 80.04-83.16 um into
the core, and no standard cell is ever legalized under them: 16 of 168 site columns, 9.5% of the
core. Here the rows reach the edge sites (margins 1 site) and a VPWR + VGND pair of 0.8 um Metal2
stripes at the template's 0.72 um spacing sits in each 2.88 um die margin instead (VPWR 0.24-1.04 +
VGND 1.76-2.56 on the left, mirrored on the right); hard placement blockages keep every cell inside
the template's core 2.88-83.52 (`Tile.PlacementBlockages`). The LEF's Metal3 power pins are kept at
the template's strap extent, which the shuttle's `micro_container.py` check requires, and the Metal2
stripes are declared obstructions (`Tile.TemplatePowerPins`). Pending Tiny Tapeout's word on metal in
the margins. The rest of `src/config.json` is the ADPCM's: `SYNTH_STRATEGY` AREA 0, hold margins
0.04 / 0.03, the project SDC with the hold uncertainty at 0.05 ns, no delay cells, a one-cluster
clock tree of buf_2 / buf_4, `CTS_APPLY_NDR` none, fanout 24, no input buffers; `CLOCK_PERIOD` 39
for the 25.175 MHz pixel clock.

## Synthesis (2026-12-26)

| run | design | synthesized | of 4877 |
|---|---|---|---|
| s1 | the gf180 design as it is (synchronous reset) | 4708 um2 | 96.5% |
| s2 | every flop on the asynchronous reset (`trials/trial_arst.json`) | 4173 um2 | 85.6% |

39 flops are 1910 um2 (dfrbpq_1, 49 um2 each). Every flop of this library has a RESET_B pin: with
the design's synchronous reset each gets a tiehi cell (39 x 7.3 um2) and the reset becomes a gate on
every D input; with the reset asynchronous both go away, 535 um2. The MicroCPU and the ADPCM, which
start from 4148 and 4235 um2, both hardened clean at 95% of the core, so s2's design is the design
for this chip (`src/tt_um_pettit_micro_skull.v`; the output register is on the reset too, which the
bench cannot tell: its first compare is after the first clock). 274 cells: the 39 flops and 235
gates. The RTL bench passes on it: 2,533,000 clocks against the model, 0 mismatches.

## k1: the first harden (2026-12-26)

`make harden TAG=k1`: the asynchronous-reset design on the margin-stripe tile, density 94.

| run | synthesized | after CTS (of 4877) | wire | router | result |
|---|---|---|---|---|---|
| k1 | 4178 | 4453, 86.2% (clock tree 131, repair buffers 138, 425 of fill) | 7845 um | 380 367 319 215 191 191 156 146 146 146 114 54 36 33 10 0 | CLEAN at the first draw: route DRC 0, Magic DRC 0, LVS 0, antenna 0, slew 0; hold +0.134 ns fast; setup +28.9 ns slow (a 39 ns clock); IR drop 68 uV worst, 38 average, at 71 uW; the 428 cells all between x 2.88 and 83.52 |

The stripes are where the recipe puts them (0.8 um at centres 0.64, 2.16, 84.24 and 85.76), the
LEF's power pins are the two VPWR and two VGND Metal3 straps at 2.88-83.52 and nothing else, and
the shuttle's `check_micro_tile` says OK. Precheck PASSED on its GDS. The gate-level bench passes on its netlist: 2,533,000 clocks against the model, 0
mismatches (the testbench no longer wires power pins: the IHP netlist, final/nl, has none).

PROMOTED (Ken, 2026-12-26: "Promote k1, create the repo and push"): `make promote RUN=runs/k1`;
local_build/ is k1, `check_micro_tile` OK on local_build itself; the repository created on GitHub
and pushed. Pending Tiny Tapeout's word on metal in the margins, as the MicroCPU and the ADPCM.
