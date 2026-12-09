# Curated-list submissions

Status on 2026-12-09, all from the maintainer's account:

| List | Submission | State |
|---|---|---|
| webfuse-com/awesome-autoresearch | [PR #74](https://github.com/webfuse-com/awesome-autoresearch/pull/74) | Open |
| yibie/awesome-autoresearch | [PR #23](https://github.com/yibie/awesome-autoresearch/pull/23) | Open |
| WecoAI/awesome-autoresearch | [PR #23](https://github.com/WecoAI/awesome-autoresearch/pull/23) | Open |
| hesreallyhim/awesome-claude-code | Not sent; the maintainer files the web form | Pending |
| rust-unofficial/awesome-rust | Not eligible | — |

Before these, autoresearch-rs appeared in none of the lists below.

## Eligibility

| List | Stars | Bar | Eligible now |
|---|---|---|---|
| [webfuse-com/awesome-autoresearch](https://github.com/webfuse-com/awesome-autoresearch) | 2,616 | Directly inspired by karpathy/autoresearch | Yes |
| [yibie/awesome-autoresearch](https://github.com/yibie/awesome-autoresearch) | 797 | Implements the loop, has a runnable check, discloses AI generation | Yes |
| [WecoAI/awesome-autoresearch](https://github.com/WecoAI/awesome-autoresearch) | 1,081 | Open a PR or issue; the progress-chart minimum applies to use cases, not to Implementations & Forks | Yes, as an implementation |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 59,715 | Web issue form only, filed by a human; selective, favours adopted projects | Yes, low odds before adoption |
| [rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust) | — | More than 50 stars or 2,000 crates.io downloads | No: 1 star, 0 downloads |

## webfuse-com/awesome-autoresearch

Section: General-purpose descendants. One PR, edit `README.md`.

```md
- [wolven-tech/autoresearch-rs](https://github.com/wolven-tech/autoresearch-rs) - Rust fork that freezes the evaluator, gates and editable paths before the baseline, evaluates one candidate per Git worktree, and journals every keep or discard with a reason code. ![GitHub stars](https://img.shields.io/github/stars/wolven-tech/autoresearch-rs?style=social)
```

## yibie/awesome-autoresearch

File: `categories/infra-skills-forks.md`. One entry per PR. The list asks for
AI generation to be disclosed in the PR body. Disclosure sent: the code and docs
were substantially written by AI coding agents (Claude Code) under the
maintainer's direction, with the maintainer designing the contract and reviewing
and merging each change.

```md
- [autoresearch-rs](https://github.com/wolven-tech/autoresearch-rs) - Experiment harness: a Rust port that freezes the evaluation contract before the baseline, runs each candidate in its own Git worktree, rejects any candidate that fails a hard gate before comparing scores, and journals each keep or discard for `verify` to re-run.
```

Evidence the list asks for: the CLI integration tests in
`apps/autoresearch-cli/tests/cli.rs`, and the recorded ledgers in
[case studies](../../explanation/case-studies.md).

## WecoAI/awesome-autoresearch

A row in "Implementations & Forks", whose entries carry no progress chart. A
use-case row would need one, exported from a recorded loop in the case studies.

```md
| **autoresearch-rs** | Rust port for any repository and any metric. Frozen contract, hard gates before the objective, one candidate per Git worktree, journaled and re-verifiable decisions | [GitHub](https://github.com/wolven-tech/autoresearch-rs) · [crates.io](https://crates.io/crates/autoresearch-rs) |
```

## hesreallyhim/awesome-claude-code

Submit through the
[recommendation form](https://github.com/hesreallyhim/awesome-claude-code/issues/new?template=recommend-resource.yml)
in the browser. The list refuses submissions made with `gh` and asks that a
person, not an agent, files the recommendation. Resource: the skill in
`skills/autoresearch`.

Description:

```text
A Claude Code skill and Rust CLI for measured improvement loops: it freezes an autoresearch.toml contract before the baseline, evaluates one candidate per Git worktree, discards any candidate that fails a hard gate regardless of score, and journals every decision for later re-verification.
```

## rust-unofficial/awesome-rust

Not eligible. Revisit at 50 stars or 2,000 downloads, using the list's template:

```md
* [wolven-tech/autoresearch-rs](https://github.com/wolven-tech/autoresearch-rs) [[autoresearch-rs](https://crates.io/crates/autoresearch-rs)] - Measured improvement loops: frozen gates, one candidate per Git worktree, journaled keep or discard
```
