# ADR 0011: An autonomous agent team

- **Status:** accepted (2026-12-21)
- **Date:** 2026-12-21

## Context

Cosmos Semantic has run with an agent team since its ADR 0013 and, since its ADR 0019, without waiting for the maintainer: agents choose the work, review it, merge it, release it and publish it, and the maintainer follows the daily reports and can veto. On 2026-12-21 the maintainer asked for the same arrangement for CosmosProof, accepting the risks of unreviewed changes reaching the Marketplace package.

CosmosProof differs from Cosmos Semantic in what can go wrong. A wrong finding tells a customer to drop data someone still uses; a write path would break the promise that CosmosProof only reads; a scan output in the repository would leak owner emails and internal names.

## Decision

1. **Team.** Four agents in `.claude/agents/`:

   | Agent | Role |
   | --- | --- |
   | `orchestrator` | Chooses the day's work, implements it in worktrees, merges, releases and writes the daily report |
   | `proof-guardian` | Required pass on every change that can move a finding, its evidence, confidence, coverage or cost |
   | `security-reviewer` | Required pass on credentials, Azure roles and grants, the Marketplace package, the web app, workflows, dependencies and the read-only promise |
   | `docs-release` | Changelog, README, roadmap, ADR status and the release pull request |

2. **Identity.** Agents act as the machine account `cosmosagentsteam-lab` (write access, REST API only), never as the maintainer.

3. **Runs.** Cloud routines: execute at 18:30 and daily report at 20:30 (São Paulo), every day. The daily is an issue labelled `daily`; it reports what merged and what was decided for tomorrow. Decisions recommended in a daily are approved by default.

4. **Budget.** `prs_per_day` in `.claude/budget.json` (default 2, between 1 and 6), set by the maintainer's capacity planner.

5. **Merging.** The execute run merges its own pull requests when `test (3.11)` and `test (3.13)` pass and the required reviewers passed them. Pull requests labelled `needs-live-run` (changes to the Unity Catalog, inventory, storage log, federation, producer or discovery readers) wait for the commit status `live`, which the maintainer's local runner sets after a run against the Azure test tenant.

6. **Releases.** When `[Unreleased]` holds user-facing changes and the last release is at least 7 days old, the execute run merges a release pull request and tags it. The maintainer's local runner rebuilds the Marketplace package when its inputs change and publishes a new plan version in Partner Center, including Go live.

7. **Veto.** Comment `DEC-<n> hold` on a daily, label a pull request `hold`, or commit `.claude/PAUSED` to stop everything.

8. **Never.** Agents never add a code path that writes to customer data or settings, never commit scan outputs, never change repository settings, secrets or branch protection, and never call CosmosProof "open source".

## Consequences

- The maintainer reads reports instead of approving each step.
- A wrong merge is undone by a revert pull request; the Marketplace keeps the previous plan version until the next one goes live.
- The social posts for the shared Cosmos Data&AI LinkedIn page stay with the Cosmos Semantic social agent, which reads this repository's changelog for CosmosProof news.
