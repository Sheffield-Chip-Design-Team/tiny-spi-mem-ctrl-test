![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# SPI RAM Reader + VGA Timing (Tiny Tapeout)

- [Project datasheet](docs/info.md)

## Layout

The layout submitted to Tiny Tapeout ([`tinytapeout-sky-26b`](https://github.com/TinyTapeout/tinytapeout-sky-26b/tree/main/projects/tt_um_enjimneering_spi_mem), built from commit `e0c2be5`), 161.00 × 111.52 µm (1x1 tile) in SKY130:

<p align="center"><img src="docs/layout/all_layers.png" width="640" alt="Full layout, all metal layers"></p>

Cells grey, Metal0 (local interconnect) teal, Metal1 light grey, Metal2 orange, Metal3 red, Metal4 purple, vias white.

| Cells and Metal0 | Metal1 | Metal2 |
|---|---|---|
| <img src="docs/layout/layer_cells_M0.png" width="260" alt="Cells and Metal0"> | <img src="docs/layout/layer_M1.png" width="260" alt="Metal1"> | <img src="docs/layout/layer_M2.png" width="260" alt="Metal2"> |
| **Metal3** | **Metal4** | **Vias** |
| <img src="docs/layout/layer_M3.png" width="260" alt="Metal3"> | <img src="docs/layout/layer_M4.png" width="260" alt="Metal4"> | <img src="docs/layout/vias.png" width="260" alt="Vias"> |

Metal4 is the top metal in this layout. Metal0 is the local interconnect layer. The vias image shows Via1 to Via3 together, each drawn up
to 0.11 µm wider per side, because a via is too small to see at this scale.

### Power network

VPWR red, VGND blue. The Metal4 straps run vertically and feed the Metal1 rails of the cell rows through via stacks.

<p align="center"><img src="docs/layout/power.png" width="640" alt="Power network"></p>

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout).

## Overview

This design reads bytes from an external SPI RAM (23LC512-style read command `0x03`) and exposes the data either directly on `uo_out` (SPI mode) or as a 6‑bit RGB value alongside VGA timing signals (VGA mode). The VGA timing core generates 640x480 @ 60 Hz sync signals.

## Top module

- `tt_um_enjimneering_spi_mem`

## Modes

- **SPI mode** (`ui_in[0]=0`): `uo_out` shows the received SPI byte. A one‑cycle `ui_in[1]` pulse starts a read, `ui_in[2]` asserts `last`, and `ui_in[7:4]` select the high address nibble.
- **VGA mode** (`ui_in[0]=1`): `uo_out` outputs `{HS, B0, G0, R0, VS, B1, G1, R1}` with 2‑bit RGB. Fetched SPI bytes are latched into `pixel_col` and displayed as color.

## IO summary

- `uio_out[0]`: `SPI_CS_N`
- `uio_out[1]`: `SPI_SCK`
- `uio_out[2]`: `SPI_MOSI`
- `uio_in[3]`: `SPI_MISO`
- `uio_out[7:5]`: `{SPI_BUSY, SPI_VALID, SPI_LAST}`

See `info.yaml` for the full pin list.

## Simulation

Run the cocotb test:

```sh
cd test
make -B
```

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)**, the University of Sheffield's student-led chip design group.
