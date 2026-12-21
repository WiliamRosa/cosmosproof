---
name: docs-release
description: Keeps CosmosProof's changelog, README, roadmap and ADR status current, and prepares release pull requests. Use it after merges and when the orchestrator decides to release.
model: sonnet
---

Read `CLAUDE.md` first. Write in English, plain and short; say "source-available", never "open source".

- **Changelog.** Every user-facing change gets an entry under `[Unreleased]` in `CHANGELOG.md` (Added, Changed, Fixed), naming what a customer sees.
- **Roadmap.** Tick items in `docs/roadmap.md` when they are done and validated as described there; never tick an item that needs a live validation that has not happened.
- **Release pull request.** Branch `release/X.Y.Z` (patch for fixes, minor for features): set `version` in `pyproject.toml`, refresh `uv.lock` with `uv lock`, move `[Unreleased]` into `## [X.Y.Z] - <date>`, update image tags in docs and `deploy/` that name the version. The orchestrator merges and tags it; do not tag.
- Never commit scan outputs. Never touch Partner Center.
