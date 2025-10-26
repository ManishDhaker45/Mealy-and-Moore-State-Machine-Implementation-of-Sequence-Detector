# Mealy and Moore State Machine Implementation of Sequence Detector

This repository contains two Verilog implementations of a simple sequence detector (and small testbenches):

- `mealy.v`  - labeled "Mealy" implementation and a simple testbench `state_machine_mealy_tb`.
- `moore.v`  - labeled "Moore" implementation and a simple testbench `state_machine_moore_tb`.

## What the designs do

Both files implement a 2-bit state machine intended to detect the sequence "11" (two consecutive 1s) on the input `in`.
- Ports (for both designs): `clk` (input), `reset` (input, active high), `in` (input), `out` (output).
- State names (parameters): `zero`, `one1`, `two1s`.
- Behavior (as implemented): the machine moves through states as it sees inputs; `out` is asserted in the `two1s` state.

Important note about implementation: both `mealy.v` and `moore.v` in this repository assign the output solely based on the current state (the `always @(state)` block). That means both currently behave like Moore machines (outputs depend only on state). The file named `mealy.v` does not implement Mealy-style outputs in the conventional sense (i.e., outputs driven by state and current input). See "Notes & suggestions" below if you need a true Mealy implementation.

## Files overview

- `mealy.v`:
  - `module state_machine_mealy(clk, reset, in, out);` — state machine.
  - `module state_machine_mealy_tb();` — basic testbench that toggles `clk`, applies random `in` values and prints a message if `out` becomes 1.

- `moore.v`:
  - `module state_machine_moore(clk, reset, in, out);` — state machine (same behavior as the file above in this repo).
  - `module state_machine_moore_tb();` — basic testbench for the Moore module (very similar to the Mealy testbench).

## How to simulate

These directions use Icarus Verilog (iverilog + vvp) on Windows PowerShell. If you use ModelSim/Questa or Vivado, adapt the commands to those tools.

1. Install Icarus Verilog (if not already installed). On Windows you can use a prebuilt installer.

2. Simulate the Mealy file (example):

```powershell
# compile
iverilog -o sim_mealy.exe mealy.v
# run
vvp .\sim_mealy.exe
```

3. Simulate the Moore file (example):

```powershell
iverilog -o sim_moore.exe moore.v
vvp .\sim_moore.exe
```

The provided testbenches print a message to the console whenever `out` is `1` (they use `$display("PASS: Sequence 11 detected i = %d\n", i);`). The testbenches use `$random` to generate input stimulus.

## Viewing waveforms (recommended)

To make waveform viewing (GTKWave) convenient, add simple `$dumpfile`/`$dumpvars` calls to the testbench initial block. Example additions to a testbench's `initial begin` block:

```verilog
$dumpfile("mealy.vcd");
$dumpvars(0, state_machine_mealy_tb);
```

Then after compiling and running with Icarus Verilog you can open the generated `mealy.vcd` (or `moore.vcd`) in GTKWave.

Example:

```powershell
iverilog -o sim_mealy.exe mealy.v
vvp .\sim_mealy.exe
gtkwave mealy.vcd
```

## Example deterministic test sequence

Currently the testbench uses `$random`. For repeatable verification, replace the stimulus loop with a fixed sequence. For example, to test the detector for `00111101` you could apply the bits in order at each clock edge:

```verilog
reg [7:0] pattern = 8'b00111101;
integer idx;

initial begin
  // initialize
  reset = 1; clk = 0; in = 0; #6; reset = 0;
  for (idx = 7; idx >= 0; idx = idx - 1) begin
    @(negedge clk); #1;
    in = pattern[idx];
  end
  #50; $finish;
end
```

Expected behavior for `11` detection: when the machine observes two consecutive `1` bits, `out` becomes `1` (in the current implementation that corresponds to being in the `two1s` state).

## Notes & suggestions

- Mealy vs Moore: If you want a true Mealy implementation, change the output logic so `out` can depend on both `state` and `in` (for example, generate `out` as a combinational function of state and input inside an `always @(state or in)` block). That typically yields an output that can go high earlier (in the same cycle as the input that completes the sequence) compared to Moore.

  Minimal Mealy-style example (conceptual):

  ```verilog
  // inside always @(*) or always @(state or in)
  case (state)
    one1: out = in ? 1 : 0; // if we are in state one1 and see in==1, output 1 immediately (Mealy)
    default: out = 0;
  endcase
  ```

  Note: adjust next-state logic accordingly when converting.

- Deterministic testbenches are easier to debug than `$random` when verifying edge cases.
- Add `$dumpfile` and `$dumpvars` to each testbench for waveform debugging.

## Suggested next steps (small improvements)

- Add `$dumpfile`/`$dumpvars` to both testbenches so you can view waveforms.
- Provide an example deterministic testbench pattern that covers overlapping and non-overlapping occurrences of `11`.
- If desired, modify `mealy.v` to be a true Mealy machine and add a short note in the README demonstrating the difference.


