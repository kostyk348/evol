# First run checklist

Use this checklist when building and trying EVOL for the first time.

1. Clone the repository and move into the project directory.
2. Build the Rust workspace with `cargo build --release`.
3. Run the bundled sample with `./target/release/evol run samples/hello.evol`.
4. Try the transition checker with `./target/release/evol check samples/transition.evol`.
5. Run `cargo test` before changing the parser, interpreter, or typechecker.

If a sample fails, include the command, the full error message, your operating system, and your Rust version when opening an issue. Reduce the sample to the smallest program that still shows the problem.
