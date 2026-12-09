# autoresearch-rs on crates.io

Status: published on 2026-12-09, after `autoresearch-rs` 0.1.1 was live on
crates.io.

- [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7536453852640972804/)
- [X thread](https://x.com/ddonprogramming/status/2130688418174927277) (five posts)

Neither platform renders Markdown: the LinkedIn post shows its backticks
literally, and the X thread drops some of them. LinkedIn showed no preview card
for the repository link; the last X post has one.

Audience: Rust developers and technical founders who found Karpathy's
autoresearch and want the loop outside model training. Voice: personal founder
account, the real case first, limits stated.

Structure: problem, consequence, fix (PAS), ending on a question for the reader.

## LinkedIn

From 2026-10-08 until today, the README of my Rust autoresearch fork told people
to run `cargo install autoresearch`.

That command installs someone else's tool.

The `autoresearch` name on crates.io belongs to an unrelated CLI for installing
skills and tracking experiments across coding agents. Mine was never published.
Anyone who followed my install line got a different project, with nothing to
tell them so.

So autoresearch-rs is now on crates.io under its own name:

cargo install autoresearch-rs

What it does: you freeze a contract before the baseline (the evaluator, the hard
gates, the objective, the files a candidate may touch). Each candidate runs in its
own Git worktree. Gates are read first, and no score rescues a failed gate. The
objective is compared exactly, and ties go to the smaller diff. Every keep or
discard is journaled with a reason code, and `verify` re-runs the selected commit
to catch drift.

Karpathy's original does this for one training script on one GPU. This version
does it for any repository with any number you can produce from a program.

Limits: it runs no sandbox, a noisy evaluator loses ties, and a kept candidate is
evidence about your evaluator, not about your customers.

If you have the other `autoresearch` installed, `cargo uninstall autoresearch`
first. Both ship a binary with the same name.

What would you freeze as a hard gate before letting an agent optimise your code?

https://github.com/wolven-tech/autoresearch-rs

## X thread

### 1/5

For two months the README of my Rust autoresearch fork said
`cargo install autoresearch`.

That installs a different, unrelated project. Mine was never on crates.io.

Fixed: `cargo install autoresearch-rs`

### 2/5

Three projects share the name:

- karpathy/autoresearch: Python, one training script, one GPU
- the `autoresearch` crate: a skills and experiment-tracking CLI by another author
- autoresearch-rs: the keep-or-discard loop for any repo and any metric

### 3/5

The loop: freeze the contract before the baseline. One candidate per Git
worktree. Hard gates first, so no score rescues a broken requirement. An exact
compare on the objective. Ties go to the smaller diff.

### 4/5

Every decision is journaled with a reason code. `verify` re-runs the kept commit
and reports drift. `resume` recovers an interrupted run without guessing.

No sandbox, and a keep proves your evaluator, not your market.

### 5/5

Code, docs and six recorded loops:
https://github.com/wolven-tech/autoresearch-rs

What gate is missing from your agent's loop?

## Claim checks

- The wrong install line: `git log -S "cargo install autoresearch" -- README.md`
  gives `f4d03b6`, 2026-10-08.
- The other crate: crates.io `autoresearch`, owner `longevityboris`, created
  2026-03-23, binary `autoresearch`. Describe it in its own words only.
- Decision order and tie-breaks: [decision policy](../../reference/decision-policy.md).
- Manifest frozen at baseline: [manifest](../../reference/manifest.md#frozen-at-baseline).
- `verify`, `resume`: [CLI reference](../../reference/cli.md).
- Six recorded loops: [case studies](../../explanation/case-studies.md).
- Limits: [what a keep does not prove](../../explanation/limits.md) and
  [install](../../how-to/install.md#limitations).

The 2026-09-14 [launch post](2026-09-14-autoresearch-rs-launch.md) covered the
product-web and Candle lanes; this one is about installation and the name, and
does not repeat them.
