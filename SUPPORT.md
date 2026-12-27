# Support

EVOL is a proof of concept state transition language with a parser, interpreter, typechecker and metrics. This page explains how to get help and how to report problems so they can be reproduced.

## Before opening an issue

1. Read the README and check the samples folder for a program close to yours.
2. Search open and closed issues for the same error message.
3. Reduce the problem to the smallest EVOL program that still shows it.
4. Note whether the problem is in parsing, typechecking, interpretation or metrics.

## Troubleshooting

### A program does not parse

Check brackets, state names and transition syntax against a working sample. Reduce the file one transition at a time and include the exact parser error in your report.

### The typechecker rejects a program

Copy the full type error and the smallest program that triggers it. Say which type you expected and why, especially for state values and transition results.

### The interpreter behaves unexpectedly

Record the starting state, inputs, expected transitions and actual transitions. A short trace is more useful than a long program with no expected result.

### Metrics look wrong

State which metric you ran, the input program, the value produced and the value you expected. Mention the commit tested, as metrics may change while the language is experimental.

### Tests fail locally

Run the single failing test file first, then the wider suite. Include your Python version, operating system and the first failure output rather than only the final summary.

## Reporting a problem

Open an issue with the EVOL commit, Python version, operating system, command used, minimal program, expected behaviour and actual behaviour. For security concerns, follow SECURITY.md instead of posting details in a public issue.
