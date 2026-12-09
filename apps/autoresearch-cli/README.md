# autoresearch-rs

Measured improvement loops in Rust: frozen gates, one candidate per Git worktree, a journaled keep or discard.

A Rust fork of Andrej Karpathy's [autoresearch](https://github.com/karpathy/autoresearch), maintained by Wolven Tech. The crate is `autoresearch-rs`; the command it installs is `autoresearch`.

```sh
cargo install autoresearch-rs
```

The unrelated [`autoresearch`](https://crates.io/crates/autoresearch) crate installs a binary with the same name, so Cargo refuses to install one while the other is present. Run `cargo uninstall autoresearch` first if you have it.

## What it does

You freeze a contract in `autoresearch.toml` before the baseline: the evaluator, the hard gates, the objective and the paths a candidate may edit. Each candidate is committed and evaluated in its own Git worktree. A failed gate discards the candidate whatever its score; the objective is compared exactly, and ties go to fewer changed lines, then to faster evaluation. Every decision is journaled with a reason code, and `verify` re-runs the selected commit to report drift.

```sh
autoresearch init
autoresearch baseline
autoresearch run --run-id RUN_ID --hypothesis "one paragraph is enough"
autoresearch verify --run-id RUN_ID
autoresearch report --run-id RUN_ID
```

## Documentation

- [Your first loop](https://github.com/wolven-tech/autoresearch-rs/blob/main/docs/tutorials/first-loop.md)
- [Documentation index](https://github.com/wolven-tech/autoresearch-rs/blob/main/docs/README.md)
- [Decision policy](https://github.com/wolven-tech/autoresearch-rs/blob/main/docs/reference/decision-policy.md)
- [What a keep does not prove](https://github.com/wolven-tech/autoresearch-rs/blob/main/docs/explanation/limits.md)

The browser evaluators and the Candle training fixture live in the [repository](https://github.com/wolven-tech/autoresearch-rs) and are not part of this crate. The tool runs no sandbox; untrusted candidate code needs one provided by the operator.

## License

MIT for the Rust implementation. The Python reference files from karpathy/autoresearch carry their own license; see [LICENSE](https://github.com/wolven-tech/autoresearch-rs/blob/main/LICENSE) and [NOTICE](https://github.com/wolven-tech/autoresearch-rs/blob/main/NOTICE).
