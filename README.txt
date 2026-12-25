# SWYNEX Technologies – VLSI Design Internship

## Task 3: Simulate Testbench

**Project:** Digital Controller

**Tool:** EDA Playground

**Simulator:** Icarus Verilog

**Waveform Viewer:** EPWave

**Language:** Verilog HDL

## 1. Objective

The objective of this task is to simulate the Verilog testbench, compare expected and observed outputs,
and verify the functionality of the digital controller using the supplied practice data.

## 2. Design Description

The digital controller uses the following Boolean expression:

`Y = (~reset) & enable & input_a & input_b`

The output becomes 1 only when reset is 0 and all the other inputs are 1. Otherwise, the output is 0.

The design is implemented using combinational logic without a clock signal.

## 3. Simulation Procedure

1. Opened the existing Verilog design and testbench in EDA Playground.
2. Selected Icarus Verilog as the simulator.
3. Executed the testbench.
4. Compared expected and observed outputs.
5. Observed the waveform using EPWave.

## 4. Validation Results

The testbench was executed with 18 simulation checks.

| Test cases | Expected result | Observed result |
|---|---|---|
| T01–T16 | As per practice data | All matched |
| T17 | Unknown output (X) | X |
| T18 | Unknown output (X) | X |

**Simulation Summary:**
- Total checks passed: 18
- Total checks failed: 0

The simulation output and waveform screenshots are included in the Evidence folder.

## 5. Assumptions

- The supplied practice data contains 16 test cases.
- Reset is treated as active-high.
- Inputs are expected to be binary values (0 or 1).
- The controller is combinational logic.

## 6. Limitations

- The project is a simulation-based exercise, not a hardware implementation.
- T17 and T18 check unknown and high-impedance simulation values.
- These additional checks do not validate missing or invalid CSV fields.
- No clocked or sequential operation is implemented.

## 7. Files Included

- Verilog design source
- Verilog testbench
- Evidence folder containing code, simulation output and waveform screenshots

## 8. Conclusion

The digital controller testbench was successfully simulated using Icarus Verilog. All 16 supplied practice cases and two additional simulation checks produced the expected results, with 18 checks passed and 0 failures.

The simulation helped verify the controller's functionality and understand testbench-based verification using Verilog HDL.
