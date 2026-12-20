# SWYNEX-Write-Verilog
# SWYNEX-Write-Verilog

VLSI Design Internship — **Task 02: Write Verilog** (Digital Controller — simulated/synthetic project)  
**Intern ID:** SWX-2026-008990

## 1. Project Overview
This project implements a small, synthesizable combinational Verilog module (`digital_controller`) derived from the 16-row synthetic truth table in `inputs/practice-data.csv`.

- **Boolean Function:** `out = (~reset) & enable & input_a & input_b`
- **Behavior:** Output `out` is `1` only when `reset = 0`, `enable = 1`, `input_a = 1`, and `input_b = 1` (Case `T08`). Active-high `reset` has the highest priority and forces `out = 0` regardless of other inputs (Cases `T09`–`T16`).

## 2. Repository Structure
SWYNEX-Write-Verilog/
├── digital_controller.v        # Synthesizable Verilog RTL module
├── tb_digital_controller.v     # Self-checking Verilog testbench (16 vectors + X check)
├── validation_results.csv      # Completed validation log
├── README.md                   # Documentation
└── inputs/
    ├── practice-data.csv       # Original 16-row synthetic input dataset
    ├── data-dictionary.csv     # Field definitions
    └── validation-template.csv # Original validation template

## 3. Tools & Environment
- **Simulation:** Icarus Verilog (`iverilog` + `vvp`), EDA Playground, or ModelSim
- **Verification:** Python (`pandas`) for truth-table verification across all 16 rows
- **Inputs:** Fictional/synthetic data only (no credentials, PII, or production systems)

## 4. How to Reproduce
1. Compile and simulate:
   iverilog -o sim.out digital_controller.v tb_digital_controller.v
   vvp sim.out
2. Verify output:
   - All 16 truth-table rows (`T01`–`T16`) report `PASS`.
   - Case `T_X` (`input_a = X`) propagates `X` without silent replacement.
   - Final line prints: `SUMMARY: ALL 16 SYNTHETIC VECTORS PASSED`.

## 5. Validation Summary
| Test ID | Test Case | Expected | Observed | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Normal input (`T08`: `reset=0, enable=1, input_a=1, input_b=1`) | `1` | `1` | PASS | Truth-table match + `tb_digital_controller.v` vector `4'b0111` |
| **T02** | Missing/empty input (`T_X`: `input_a=X`) | `X` (unknown) | `X` (propagated) | PASS (flagged) | 4-state Verilog simulation; no silent replacement |
| **T03** | Constraint violation (non-binary input / `T16` reset override) | `0` / rejected | `0` / gated | PASS | Reset overrides active inputs; non-`{0,1}` values rejected |

## 6. Assumptions
- All inputs (`reset`, `enable`, `input_a`, `input_b`) are single-bit binary signals (`0` or `1`).
- `reset` is active-high and takes priority over `enable`, `input_a`, and `input_b`.
- All sample records in `inputs/practice-data.csv` are synthetic and labeled as such.

## 7. Limitations
- Purely combinational logic (no clock edge, flip-flops, or sequential state in Task 02).
- Gate-level synthesis, waveform screenshots, and timing/STA analysis will be addressed in subsequent tasks.
