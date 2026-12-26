# Sample review checklist

Use this checklist when reviewing a new or changed EVOL sample. It keeps the purpose of the sample clear and makes the expected behaviour easy to verify.

## Before review

- State the state transition or language feature the sample demonstrates.
- Confirm that the sample is small enough to understand without unrelated setup.
- Note any input values that affect the result.

## During review

- Check that state names describe their role in the workflow.
- Confirm that each transition has a clear starting state and destination.
- Look for guards or conditions that are not explained by the surrounding code.
- Verify that comments describe intent rather than repeating the syntax.

## Verification

- Run the sample with the documented command.
- Compare the observed state changes with the expected sequence.
- Record any parser, typechecker, or interpreter warning that appears.
- Add or update a test when the sample covers behaviour that is not already tested.

## Final check

- Remove temporary output and local file paths.
- Confirm that file names and links still match the repository layout.
- Explain any remaining limitation in the pull request description.
