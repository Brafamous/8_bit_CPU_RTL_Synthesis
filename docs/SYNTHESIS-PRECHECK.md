# Synthesis Precheck

## Top Module

cpu_top

## Simulation-Only Construct Check

| Construct | Result |
|---|---|
| $display | PASS |
| $monitor | PASS |
| $finish | PASS |
| # delays | PASS |
| initial blocks | WARNING: found only in instruction_memory.v |

## Notes

The instruction memory uses an initial block to preload sample program instructions. This is acceptable for the current learning-oriented synthesis phase, but in a production ASIC flow this would need to be replaced with a proper ROM, SRAM macro, or hardcoded instruction logic.

## Status

Synthesis precheck passed with one documented warning.

## Instruction Memory Synthesis Note

The instruction memory uses an `initial` block to preload five sample instructions. This is acceptable for this learning-oriented OpenLane/Yosys synthesis phase. In a production ASIC flow, this would typically be replaced by a ROM macro, SRAM macro, or explicitly hardcoded combinational ROM.
