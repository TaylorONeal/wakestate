# Synthetic Data Guide for wakestate

All examples for wakestate are invented. They are not copied from any real person or device.

## Rules for examples

- Use round, clearly invented timestamps and durations.
- Use placeholder identifiers such as `example-night-001`.
- Do not include names, emails, device serial numbers, locations, or notes.
- Label every example file as synthetic in the file itself where the format allows it.
- Keep values plausible for format testing without presenting them as health guidance.

## Creating a test file

1. Start from `examples/synthetic-night.json`.
2. Change one field at a time when testing parser behavior.
3. Add malformed variants in tests to check error messages.
4. Confirm no real export was copied into the repository before committing.

## Review checklist

- [ ] Example values are invented and labeled synthetic.
- [ ] No personal identifiers appear in names, notes, or file paths.
- [ ] Screenshots use synthetic records.
- [ ] Error messages do not echo full input files.
