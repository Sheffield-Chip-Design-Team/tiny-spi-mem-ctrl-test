# Tests

[cocotb](https://docs.cocotb.org/en/stable/) tests, run with Icarus Verilog.

`test_spi_read_top` reads bytes from a model memory through the SPI pins and checks them on `uo`. VGA mode is not covered.

```sh
pip install -r requirements.txt
make -B
```

The waveform is written to `tb.vcd`. Open it with `gtkwave tb.vcd`, or with [Surfer](https://surfer-project.org).

To test the finished layout instead of the RTL, harden the project, copy its gate-level netlist here as `gate_level_netlist.v`, and run `make -B GATES=yes`. The `gds` workflow does this automatically.
