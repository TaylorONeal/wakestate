# Privacy Notes for wakestate

Generic documentation. This file does not describe any real person, device, account, or health record.

## Data minimization

- Collect only the fields needed for the stated conversion or display purpose.
- Prefer local processing when the task can be completed on the device or computer.
- Use opaque identifiers in logs and examples. Do not log names, emails, or free-text notes.
- Provide a clear delete path for imported files and derived outputs.

## Synthetic data only in public materials

Public issues, tests, screenshots, and examples must use synthetic records such as `examples/synthetic-night.json`. Never attach a real export to a public report. If a bug needs a sample, create a small invented file that reproduces the format problem without personal details.

## Sharing guidance

- Remove file names that contain personal details before sharing diagnostics.
- Check timestamps, device names, and location fields before sharing any file.
- Share the smallest excerpt that shows the format issue.

## Not medical advice

wakestate is a data tool. Output is a format conversion or summary of input values. It is not a diagnosis, treatment recommendation, or substitute for advice from a qualified clinician.
