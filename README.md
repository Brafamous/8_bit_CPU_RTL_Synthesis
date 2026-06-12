# 8_bit_CPU_RTL_Synthesis

![Verilog](https://img.shields.io/badge/Language-Verilog-blue)
![SKY130](https://img.shields.io/badge/PDK-SKY130-green)
![Yosys](https://img.shields.io/badge/Synthesis-Yosys-orange)
![OpenSTA](https://img.shields.io/badge/Timing-OpenSTA-red)

> Version 2 of a multi-stage ASIC CPU implementation project
>
> Version 1: RTL Design & Functional Verification
>
> Version 2: RTL Synthesis, Technology Mapping & Static Timing Analysis
>
> Version 3 (Planned): Physical Design using OpenLane

## 1. Overview

This repository documents the second phase of a custom 8-bit CPU development project.

The CPU was originally designed and functionally verified in Verilog HDL (Version 1). In this phase, the design is taken through RTL synthesis, SKY130 technology mapping, and static timing analysis to evaluate its readiness for ASIC implementation.

The project demonstrates the transition from simulation-focused RTL development to synthesis-focused ASIC design methodology using open-source tools.

The purpose of this version is to evaluate whether the RTL can be prepared for synthesis, mapped into standard cells, and checked against a defined timing target. The work focuses on synthesis methodology, RTL cleanup, technology mapping, cell statistics, and static timing analysis.

The synthesized design meets timing at 100 MHz with 5.0963 ns of positive setup slack. Based on the reported critical path delay, the theoretical maximum operating frequency is approximately 220 MHz under the analyzed timing corner.

## Key Results

| Metric | Value |
|---------|---------|
| Technology | SKY130 HD |
| Total Cells | 761 |
| Flip-Flops | 176 |
| Area | 8301.712 µm² |
| Clock Period | 10 ns |
| Target Frequency | 100 MHz |
| Slack | +5.0963 ns |
| WNS | 0.00 ns |
| TNS | 0.00 ns |
| Estimated Fmax | ~220 MHz |

## 2. Relationship to Version 1

This project is Version 2 of the original CPU design project:

[Version 1: 8_bit-CPU_Design](https://github.com/Brafamous/8_bit-CPU_Design)

Version 1 focused on RTL design and functional verification. It implemented the CPU modules in Verilog HDL and verified the datapath using directed testbenches, waveform inspection, and simulation results.

Version 2 keeps the same processor architecture but shifts the focus from simulation correctness to ASIC synthesis readiness. The main changes in scope are:

- Checking the RTL for synthesis compatibility.
- Separating simulation-oriented RTL from synthesis-oriented RTL where needed.
- Running generic synthesis before technology mapping.
- Mapping the design to the SKY130 HD standard-cell library.
- Reviewing area, cell count, flip-flop count, and timing reports.
- Interpreting setup slack, critical path delay, WNS, and TNS.

This version does not include physical design. Placement, clock tree synthesis, routing, parasitic extraction, and post-route timing analysis are left for Version 3.

## Project Highlights

- Synthesized a custom 8-bit CPU from RTL to SKY130 gate-level netlist.
- Performed generic synthesis and technology mapping using Yosys.
- Generated a flattened SKY130 standard-cell netlist.
- Performed static timing analysis using OpenSTA.
- Achieved timing closure at 100 MHz.
- Obtained +5.0963 ns positive setup slack.
- Estimated maximum operating frequency of approximately 220 MHz.
- Prepared the design for future physical implementation using OpenLane.

## 3. CPU Architecture

![CPU architecture](images/cpu_architecture.png)

The CPU is an 8-bit single-cycle processor built from modular Verilog RTL blocks. The architecture follows the same structure as Version 1.

Main blocks:

- Program counter
- Instruction memory
- Instruction decoder
- Control unit
- Register file
- Arithmetic logic unit
- Data memory
- Writeback path

The datapath fetches a 16-bit instruction, decodes opcode and register fields, generates control signals, reads source operands from the register file, executes ALU or memory operations, and writes the selected result back to the register file.

## 4. ASIC Design Flow

The project follows an RTL-to-synthesis flow rather than a complete backend physical design flow.

![RTL to ASIC flow](images/rtl_to_asic_flow.png)

### Tools Used

| Tool | Purpose |
|--------|--------|
| Yosys | RTL synthesis and logic optimization |
| SKY130 HD | Standard-cell technology library |
| OpenSTA | Static timing analysis |
| OpenLane | ASIC flow environment and configuration |
| Verilog HDL | RTL design language |

The flow used in this version is:

1. Start from the verified RTL design from Version 1.
2. Review the RTL for simulation-only constructs and synthesis issues.
3. Prepare synthesis-oriented RTL where needed.
4. Run generic synthesis to convert behavioral RTL into a technology-independent gate-level representation.
5. Map the design to SKY130 HD standard cells.
6. Review mapped cell statistics and area.
7. Run static timing analysis using a 10 ns clock period.
8. Interpret timing slack and critical path behavior.

This flow connects functional RTL design to synthesis-level implementation analysis. It verifies that the CPU can be represented as a standard-cell netlist and evaluated against a timing constraint.

## 5. RTL Pre-Synthesis Checks

Before synthesis, the RTL was checked for constructs that can cause synthesis issues or require special handling in an ASIC flow.

![RTL precheck](images/rtl_precheck.png)

The pre-synthesis review checked for:

- Top-level module consistency.
- Simulation-only system tasks.
- Delay statements.
- Initial blocks.
- Module hierarchy.
- Memory initialization behavior.

The main documented warning is related to instruction memory initialization. The instruction memory uses an `initial` block to preload a small sample program. This is acceptable for this learning-oriented synthesis phase, but in a production ASIC flow it would typically be replaced by a ROM macro, SRAM macro, or explicitly defined combinational ROM logic.

The precheck result is documented in [docs/SYNTHESIS-PRECHECK.md](docs/SYNTHESIS-PRECHECK.md).

## 6. Generic Synthesis

Generic synthesis was used to translate the RTL into a technology-independent gate-level representation. This step confirms that the design hierarchy can be elaborated and synthesized before binding the logic to a specific standard-cell library.

The generic synthesis flow reads the RTL modules, elaborates the CPU top-level hierarchy, optimizes the logic, and writes a generic synthesized netlist.

Relevant files:

```text
openlane/cpu_top/generic_synth.ys
openlane/cpu_top/generic_synth_optimized.ys
reports/generic_synth.log
reports/generic_synth_optimized.log
netlist/generic/cpu_top_generic_synth.v
netlist/generic/cpu_top_optimized_generic_synth.v
```

The optimized synthesis path uses the synthesis-oriented RTL located in `rtl_synth/`.

## 7. SKY130 Technology Mapping

After generic synthesis, the design was mapped to the SKY130 HD standard-cell library.

![SKY130 mapping](images/sky130_mapping.png)

Technology mapping replaces generic logic elements with cells from the target library. This makes it possible to estimate the implementation area, count sequential elements, and run timing analysis using timing models associated with the selected standard cells.

For this project, the selected target library is:

| Item | Value |
|---|---|
| Process design kit | SKY130 |
| Standard-cell library | SKY130 HD |
| Design type | Standard-cell ASIC synthesis |

This stage is important because the behavior of the design is no longer only described as RTL. It is now represented using implementation cells that have area and timing characteristics.

## 8. Synthesis Results

The mapped synthesis results are summarized below.

![Cell statistics](images/cell_statistics.png)

| Metric | Result |
|---|---:|
| Technology | SKY130 HD |
| Total Cells | 761 |
| Flip-Flops | 176 |
| Area | 8301.712 µm² |

The cell count shows the size of the mapped standard-cell implementation. The flip-flop count represents the sequential state used by the CPU, including registers and other clocked storage inferred during synthesis.

The area result is the synthesized cell area reported for the mapped SKY130 HD implementation. This is a synthesis-level area number and does not include placement, routing, clock tree, filler cells, tap cells, decaps, or other physical design overhead.

### Sequential Cell Breakdown

| Cell Type | Count |
|------------|-------:|
| sky130_fd_sc_hd__edfxtp_1 | 160 |
| sky130_fd_sc_hd__dfxtp_1 | 16 |
| Total Flip-Flops | 176 |

The majority of sequential elements were mapped into SKY130 enable flip-flops (`edfxtp`), while a smaller number remained as standard D flip-flops (`dfxtp`). This reflects synthesis optimizations performed during technology mapping.

## 9. Static Timing Analysis

Static timing analysis was performed using a 10 ns clock period, corresponding to a 100 MHz target frequency.

![Critical path report](images/critical_path_report.png)

![STA summary](images/sta_summary.png)

Timing summary:

| Metric | Result |
|---|---:|
| Clock Period | 10 ns |
| Target Frequency | 100 MHz |
| Slack | +5.0963 ns |
| WNS | 0.00 ns |
| TNS | 0.00 ns |

### Critical Timing Path

```text
Program Counter
-> Instruction Decode Logic
-> Register File Read
-> ALU Datapath
-> Writeback Logic
-> Register File
```

This path determines the maximum achievable operating frequency of the synthesized CPU and represents the longest setup timing path reported by OpenSTA.

The positive setup slack indicates that the synthesized design meets the 100 MHz timing target under the analyzed timing corner. WNS and TNS are both reported as 0.00 ns, indicating that there are no setup timing violations in the reported analysis.

The critical path report gives the timing path that limits the operating frequency for the analyzed netlist and corner. From that reported delay, the theoretical maximum operating frequency is approximately 220 MHz. This value should be interpreted as an analysis result for the synthesized netlist, not as a final silicon signoff frequency.

## 10. Project Structure

```text
8_bit_CPU_RTL_Synthesis/
|
|-- docs/
|-- images/
|-- netlist/
|-- openlane/
|-- reports/
|-- rtl/
|-- rtl_synth/
|-- sta/
|-- Task/
`-- README.md
```

## 11. Key Learnings

This version demonstrates the transition from simulation-focused RTL to synthesis-focused ASIC implementation analysis.

Key learning outcomes:

- A functionally correct RTL design still needs synthesis checks before it can be treated as ASIC-ready.
- Simulation constructs such as `initial` blocks may need replacement or special handling in an ASIC implementation flow.
- Generic synthesis is useful for validating hierarchy, inferred logic, and optimization before technology mapping.
- Technology mapping connects RTL behavior to real standard-cell implementations with area and timing properties.
- Cell count and flip-flop count provide a first estimate of hardware cost, but they are not a replacement for physical design results.
- Static timing analysis determines whether the synthesized design satisfies the target clock period.
- Positive slack shows margin against the requested clock period, while WNS and TNS summarize whether timing violations exist.
- A theoretical maximum frequency estimated from critical path delay must be interpreted within the analyzed timing corner and synthesis context.

This project provided practical exposure to concepts commonly encountered in front-end ASIC design roles, including synthesis constraints, technology mapping, timing analysis, critical-path investigation, and design optimization tradeoffs.

## Conclusion

The custom 8-bit CPU was successfully synthesized, mapped to the SKY130 HD standard-cell library, and verified through static timing analysis. The design achieved timing closure at 100 MHz with 5.0963 ns of positive setup slack, demonstrating readiness for the next phase of physical implementation.

## 12. Future Work (Version 3)

This repository completes the RTL synthesis and timing analysis stage of the CPU development flow.

Version 3 will extend the project through the OpenLane physical design flow, including:

- Floorplanning
- Standard-cell placement
- Clock Tree Synthesis (CTS)
- Routing
- Post-route STA
- Layout generation
- GDSII export

The goal is to take the CPU from RTL through a complete open-source ASIC implementation flow.
