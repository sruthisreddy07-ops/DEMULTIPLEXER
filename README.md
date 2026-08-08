# 1x4 Demultiplexer using Verilog

## Overview
A Demultiplexer (DEMUX) is a combinational logic circuit that routes one input to one of several outputs depending on the select lines.

This project implements a **1-to-4 Demultiplexer** using Verilog HDL.

## Truth Table

| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|----|----|----|----|----|----|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

## Files

- `src/demux_1x4.v` - Verilog source code
- `tb/demux_1x4_tb.v` - Testbench
- `simulation/` - Simulation waveform

## Tools Used

- Verilog HDL
- ModelSim / Vivado / Icarus Verilog
- GTKWave (optional)

## Simulation

Run the simulation using:

```bash
iverilog -o demux demux_1x4.v demux_1x4_tb.v
vvp demux
gtkwave dump.vcd
```

## Author

Your Name