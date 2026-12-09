<div align="center">

# autoresearch-rs

**Measured improvement loops in Rust: frozen gates, one candidate per Git worktree, a journaled keep or discard.**<br>
Freeze what must not break, then let one change at a time compete on a number you chose before the run started.

[![crates.io](https://img.shields.io/crates/v/autoresearch-rs?logo=rust&logoColor=white&color=e43716)](https://crates.io/crates/autoresearch-rs)
[![CI](https://img.shields.io/github/actions/workflow/status/wolven-tech/autoresearch-rs/ci.yml?branch=main&logo=githubactions&logoColor=white&label=CI)](https://github.com/wolven-tech/autoresearch-rs/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT%20%2B%20upstream-blue)](LICENSE)
[![Upstream: karpathy/autoresearch](https://img.shields.io/badge/Upstream-karpathy%2Fautoresearch-181717?logo=github&logoColor=white)](https://github.com/karpathy/autoresearch)
[![Rust 1.97+](https://img.shields.io/badge/Rust-1.97+-e74c3c?logo=rust&logoColor=white)](#install)

[Install](#install) · [First loop](docs/tutorials/first-loop.md) · [Docs](docs/README.md) · [Case studies](docs/explanation/case-studies.md) · [Upstream](https://github.com/karpathy/autoresearch)

</div>

---

**A Rust fork of Andrej Karpathy's [autoresearch](https://github.com/karpathy/autoresearch), maintained by Wolven Tech.** The crate is `autoresearch-rs`; the command it installs is `autoresearch`.

Real case: a candidate added a paragraph that raised a product page's score and broke a link that was a hard requirement. The gate rejected it before any score was compared, because the link check was frozen before the run started.

## Which autoresearch is this?

Three projects share the name. They do different jobs.

| Project | What it is |
|---|---|
| [karpathy/autoresearch](https://github.com/karpathy/autoresearch) | The original, in Python. An agent edits `train.py`, trains a small nanochat model for a fixed 5 minutes on one GPU, and keeps the change if `val_bpb` improved. |
| **autoresearch-rs** (this repo, crate `autoresearch-rs`) | The same keep-or-discard loop, generalised to any repository and any metric. The contract is frozen before the baseline, each candidate runs in its own Git worktree, and every decision is journaled and re-verifiable. |
| [`autoresearch` on crates.io](https://crates.io/crates/autoresearch) | A separate, unrelated CLI by another author for installing skills and tracking experiments across coding agents. It is not this project. |

The upstream Python files are kept unmodified in [`reference/python`](reference/python/README.md).

## Install

```sh
cargo install autoresearch-rs
```

Both this crate and the unrelated `autoresearch` crate install a binary called `autoresearch`, so Cargo refuses to install one while the other is present. Run `cargo uninstall autoresearch` first if you have the other one.

Or build from source:

```sh
git clone https://github.com/wolven-tech/autoresearch-rs
cd autoresearch-rs
cargo install --path apps/autoresearch-cli
```

Rust 1.97 or newer and `git` with an author identity are required. See [Install the CLI](docs/how-to/install.md).

## What it does

| Capability | Details |
|---|---|
| **Frozen contract** | `autoresearch.toml` names the evaluator, the gates, the objective and the editable paths. It is frozen at baseline; a candidate that changes it is rejected. |
| **Hard gates** | Evaluated first. A failed gate discards the candidate whatever its score. |
| **Exact comparison** | The objective is compared exactly in the declared direction. Ties go to fewer changed lines, then to faster evaluation. |
| **Worktree isolation** | Each candidate is committed and evaluated in its own Git worktree, so your working tree is never touched. |
| **Journal and recovery** | Every keep, discard and gate failure is written with its reason code; `resume` and `stop` recover an interrupted run without guessing. |
| **Verify and report** | `verify` re-runs the selected commit and reports drift; `report` and `export` produce an evidence bundle. |
| **Evaluator protocol** | Any program that speaks the JSONL [evaluator protocol](docs/reference/evaluator-protocol.md) can produce the number. |

One CLI call is one bounded step. An agent (Claude Code, Codex, or a script) makes the edits; [Hand a loop to an agent](docs/how-to/hand-a-loop-to-an-agent.md) covers the skill in [`skills/autoresearch`](skills/autoresearch/SKILL.md).

## First steps

```sh
autoresearch init
autoresearch baseline
autoresearch run --run-id RUN_ID --hypothesis "one paragraph is enough"
autoresearch verify --run-id RUN_ID
autoresearch report --run-id RUN_ID
```

[Your first loop](docs/tutorials/first-loop.md) walks through this on an example that is already set up. The [docs](docs/README.md) are split into tutorials, how-to guides, reference and explanation.

## Case studies

[Six earlier loops](docs/explanation/case-studies.md) record what autoresearch-rs measured on bundle bytes, accessibility, an integration contract, SEO, UI defects and answer-engine readiness.

## Limits

- Gates and objectives must be deterministic. A noisy evaluator loses ties and `verify` reports drift.
- The tool runs no sandbox. Untrusted candidate code needs one provided by the operator.
- The browser evaluators and the Candle training fixture live in this repository and are not part of the published crate.
- A kept candidate is evidence about the evaluator, not about customers. See [what a keep does not prove](docs/explanation/limits.md).

## License

MIT for the Rust implementation. The Python files in [`reference/python/`](reference/python/README.md) come from [karpathy/autoresearch](https://github.com/karpathy/autoresearch) and carry their own license. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
