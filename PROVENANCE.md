# Provenance

This repository is a **hard copy**, not a GitHub fork, of:

https://github.com/aws-samples/aws-mainframe-modernization-carddemo

taken at upstream commit `59cc6c2fd7ebd7ef7925cad552a01a4b8b6e4d5e` (2025-10-16) and
committed here as a single clean snapshot with no inherited commit history.

## Why a hard copy instead of a fork

This repo exists as a **test/eval corpus** — real-world COBOL used to benchmark
code-intelligence tooling (originally for `plot`/CoreStory, but not tied to it;
any tool needing a labeled COBOL corpus can use this). A GitHub fork carries the
full upstream commit history and stays linked in GitHub's fork network, which
isn't wanted here: this repo's own history should stay small and self-contained,
independent of how much upstream's history grows over time.

## License

Unchanged from upstream: Apache License 2.0 (see `LICENSE`), copyright Amazon.com,
Inc. or its affiliates (see `NOTICE`). Both files are carried over verbatim.

## Updating

There's no tracking relationship back to upstream. To refresh this corpus with a
newer upstream snapshot, repeat the hard-copy process against upstream's current
`main` and replace this repo's contents wholesale (new snapshot, new provenance
commit SHA above) rather than attempting a merge.
