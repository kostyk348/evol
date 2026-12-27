# Frequently asked questions

## What is EVOL?

EVOL is a proof-of-concept state-transition language: a domain-specific language for stateful processes, not a general-purpose language. It includes a parser, interpreter, typechecker, property prover and metrics.

## Is it ready for production use?

No. It is an experimental proof of concept. The formal operational semantics are documented in [docs/semantics.md](docs/semantics.md), including honest notes about limitations.

## How do I build and run it?

The language core is written in Rust with zero dependencies. Build with Cargo, then run a sample, for example `evol run samples/demo_counter.evol boot`. See the [README](README.md) for the current commands, including `evol check` and `evol compile`.

## What happened to the Python prototype?

The core was ported to Rust and golden-verified against the Python prototype: deterministic samples must produce bit-identical results through both interpreters. Some parts are not ported yet, including the REPL with hot reload, the actor runtime and the metrics tooling.

## Are type annotations required?

No. Annotations are optional and gradual: unannotated code is typed as the top type and passes checking. Annotations drive the static typechecker, and runtime enforcement is available with `evol run --enforce-types`.

## What does `evol check` prove?

It prints properties that can be proved automatically from a single program definition, labelled P1 to P8, such as emit-tag coverage by handlers and determinism of rule selection. It is a prover for those properties, not a guarantee that a program is correct.

## How should I read the metric results?

Read the caveats in the README first. In particular, look at M1_fair against the idiomatic Python baseline rather than the naive unrolled baseline, and note which corpora were held out.

## How do I contribute or report a security issue?

See [CONTRIBUTING.md](CONTRIBUTING.md) for contributions, [CHANGELOG.md](CHANGELOG.md) for release history, and [SECURITY.md](SECURITY.md) for security reporting.
