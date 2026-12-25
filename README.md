# Task 01 — Digital Controller Logic Specification

## Overview

This project covers Task 01 of the VLSI Design Internship at Swynex Technologies. The objective is to specify the logic of a simulated digital controller, document its truth table and clock/reset behavior, and verify the implementation using Verilog HDL in Vivado.

## Logic specification

The output becomes HIGH only when reset is inactive, enable is active, and both digital inputs are HIGH.

**Boolean expression:**

`Y = ~reset & enable & input_a & input_b`

The expression describes the value sampled at the rising clock edge. The output is registered, so it does not change immediately when an input changes.

## Truth table

| reset | enable | input_a | input_b | output_y after rising edge |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 |

## Clock and reset assumptions

- Clock: rising-edge triggered.
- Reset: active HIGH, synchronous, with highest priority.
- Enable: active HIGH. When disabled, the output is cleared rather than held.
- Inputs and output: one bit each.
- The clock and registered output are implementation assumptions added for the Vivado design.
- Inputs should be stable before the rising edge used for sampling.

## Original-to-output workflow

1. Review the supplied practice data and data dictionary.
2. Document the input fields and assumptions without silently replacing missing values.
3. Specify the truth table and derive the Boolean expression.
4. Implement the registered controller in Verilog.
5. Create a testbench and compare expected and observed outputs after the rising clock edge.
6. Save the validation results and waveform evidence.

## Running the simulation

1. Create an RTL project in Vivado.
2. Add `digital_controller.v` as a design source.
3. Add `digital_controller_tb.v` as a simulation source.
4. Select **Run Simulation → Run Behavioral Simulation**.
5. Inspect `clk`, `reset`, `enable`, `input_a`, `input_b`, and `output_y`.
6. Record results after each relevant rising edge and save a waveform screenshot.

## Validation plan

| Case | Input condition | Expected result | Observed result | Evidence |
|---|---|---|---|---|
| Normal | reset=0, enable=1, A=1, B=1 | 1 | Pending | Pending |
| Reset | reset=1, enable=1, A=1, B=1 | 0 | Pending | Pending |
| Disabled | reset=0, enable=0, A=1, B=1 | 0 | Pending | Pending |
| Missing input (synthetic) | reset=0, enable=1, A=X, B=1 | X in RTL simulation | Pending | Pending
