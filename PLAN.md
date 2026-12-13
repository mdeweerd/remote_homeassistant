# Plan

Phasing. Phase 0 is environment and scaffolding; later phases group
work by value and dependency. When an item is delivered, a short Done
paragraph is appended under it: what exists now, what is deliberately
left, in which commit. Completed work lives in the git history and in
the action log; TODO.md holds the steps in progress only.

## Phase 0: environment, scaffolding, CI baseline

Delivered on the setup branch; the harness, the launcher and the
workflow set are the baseline every later phase stands on.

1. Specification. Write `docs/SPECIFICATION.md` as built (FR, NFR,
   scope) before any new feature work.
   Done. Captured as built, 4.7 line, on the setup branch; every later
   feature updates it in the same commit as its code.
2. PLAN.md and TODO.md discipline. This file, one Done paragraph per
   delivered item; TODO holds steps in progress only.
   Done. Same commit as the scaffolding.
3. Project skill. `.agents/skills/remote_homeassistant/SKILL.md`, so
   any agent or contributor loads the working conventions first.
   Done. Same commit as the scaffolding.
4. File manifest and structural harness. `MANIFEST.md` at the root,
   one row per file; `tools/remote_homeassistant_check/harness.py`
   checks the manifest coverage and the integration structure,
   stdlib-only, with a selftest; a harness job in CI runs the selftest
   then the real check.
   Done. Manifest, harness and the CI job on the setup branch; the
   manifest rule is a specification NFR (NFR-6).
5. Local launcher. `scripts/run-tests.sh`, staged mirror of the CI run
   (harness, ruff at the CI pin, pytest with coverage), with the
   requirements file selectable for the oldest matrix leg.
   Done. Same commit as the scaffolding; `--struct-only` runs the
   host-independent stage alone.
6. Tracker. Pull request template carrying the reporting contract; the
   contract as the header of both issue forms (their domain-specific
   fields stay).
   Done. Template and headers on the setup branch; no analysis
   workflow: this repository is a fork of custom-components/
   remote_homeassistant, and the analysis of reports belongs to the
   upstream tracker, so it is not installed on forks.
7. Action log. The session journal lives in the maintainer's private
   wiki, outside this repository, append-only.
   Done. First entry written with the session that delivered this phase.
8. Pre-commit, on demand. `.pre-commit-config.yaml`, check-only hooks:
   bandit at medium severity and above, ruff at the CI pin, JSON/YAML
   sanity, merge-conflict markers, private keys; a CI job runs
   `pre-commit run --all-files`.
   Done. Delivered on demand after the security scan of the
   integration code; auto-fixing hooks are deliberately absent,
   nothing rewrites the tree. Same commit as the NFR-3 and manifest
   updates.

Acceptance line, phase 0: the harness selftest and real run pass
locally; the unchanged CI jobs (ruff, hassfest, HACS, pytest matrix)
stay green on the delivered tree; security pass: no secret in any
pushed file, permissions minimal per workflow.

## Phase 1: on demand

- Coverage gaps above the 90 floor, lifting xfail tests one by one;
  each lift raises or keeps the floor.
- Translation drift: new user-facing strings land in en.json first,
  the other languages follow; the translation test guards the keys.
- Weekly-latest failures: each is classified (product fix, suite
  change, accepted signal) and tracked as an issue, never left red
  silently.

## Later / on demand

- Deliberate, reviewed sync from the upstream project this repository
  derives from; never automatic.
- Pinning the runner image, if a baseline ever depends on it.
