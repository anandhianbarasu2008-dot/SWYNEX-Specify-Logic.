# SWYNEX Task 1 — Specify Logic

## Project
Simulated digital controller logic specification using the supplied synthetic practice data.

## Files
- `practice_data_original.csv`: unchanged supplied input.
- `data_dictionary_original.csv`: unchanged supplied field dictionary.
- `truth_table.csv`: truth table from the 16 supplied practice records.
- `practice_working_output.csv`: working copy with calculated `observed_output` and comparison to `expected_output`.
- `validation_results.csv`: three validation cases with expected/observed results and evidence.
- `completed_validation_template.csv`: supplied validation template completed.

## Logic
For valid binary inputs:

`Y = NOT(reset) AND enable AND input_a AND input_b`

Equivalent Boolean expression:

`Y = reset' · enable · A · B`

The output is 1 only when reset=0, enable=1, input_a=1 and input_b=1. Otherwise, for valid binary inputs, output is 0.

## Input fields
- `case_id`: synthetic case identifier; preserved as text.
- `reset`: fictional practice reset value; valid values 0 or 1.
- `enable`: fictional practice enable value; valid values 0 or 1.
- `input_a`: binary input A; valid values 0 or 1.
- `input_b`: binary input B; valid values 0 or 1.
- `expected_output`: supplied expected output; preserved unchanged.

## Clock and reset assumptions
The supplied files do not define clock-edge or reset timing. For this specification, inputs are assumed to be sampled on the rising edge of a clock. Reset is assumed active HIGH and synchronous: when reset=1, the output is forced to 0 at the sampling edge. When reset=0, the Boolean logic above is evaluated. These are documented design assumptions and should be confirmed if a later task provides a different interface specification.

## Validation and results
1. Normal input: reset=0, enable=1, A=1, B=1; expected 1; observed 1.
2. Missing input: B is blank; expected rejection; observed rejection. Missing values are not silently replaced.
3. Constraint violation: A=2; expected rejection because inputs must be binary; observed rejection.

All 16 supplied practice rows were evaluated against the Boolean expression and matched the supplied `expected_output`.

## Limitations
- This is a logic specification and data-level validation, not a hardware timing simulation.
- No clock waveform or reset pulse duration was supplied.
- Missing or non-binary inputs are rejected by the validation rule; no output is assigned for invalid records.
- The project uses only the supplied synthetic practice data.

## Reproduction
Open the CSV files in Excel, LibreOffice Calc, or another spreadsheet tool. Review the original input, truth table, working output and validation results together.
