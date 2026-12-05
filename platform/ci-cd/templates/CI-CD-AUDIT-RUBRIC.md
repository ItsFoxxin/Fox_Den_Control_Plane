# CI/CD Portfolio Audit — Repeatable Rubric

**Read-only review.** Evaluate each item as `VERIFIED`, `PARTIAL`, `MISSING`, `NOT APPLICABLE` or `UNKNOWN (not inspected / inaccessible)`. A visible workflow file is *not* evidence of an effective branch requirement.

| Category | Questions and evidence to collect |
| --- | --- |
| Branch policy | Default and integration branches? Which refs are protected? Which **exact** check contexts are enforced? Are settings accessible to auditor? |
| Trigger coverage | Push/PR/merge_group/manual/release triggers relevant to repo? Path filters silently omit critical checks? |
| Determinism | Version locks, runtime/toolchain pinning, lockfiles, cache safety, reproducible builds? |
| Test signal | Unit/integration/e2e/negative tests proportionate to repo? Artifacts and logs support diagnosis? |
| GitHub Actions security | `GITHUB_TOKEN` least privilege, external actions pinned appropriately, secret isolation, fork PR threat model, dangerous `pull_request_target` and artifact downloads, runner isolation? |
| Supply chain | Dependency review, CodeQL/SAST where applicable, container scanning, SBOM, provenance/attestations and digest integrity if publishing? |
| Release separation | Does `dev` integrate code without silently publishing or deploying? Is `main`/release gate stricter? Are promotion, publishing and deployment separate protected actions? |
| Reliability | Recent failures, flakes, noisy warnings, cancelled runs, stale required checks and duplicate work? |
| Cost and capacity | Excessive matrix jobs, duplicate builds, retention settings, artifact storage, runner usage (only when evidence accessible)? |
| Maintainability | Clear workflow naming, documentation, reuse justified, no excessive cross-repo coupling, ownership and rollback? |

## Priority

- **P0:** Credible immediate high-impact vulnerability or active unsafe publication/production path, supported by evidence; escalate privately and cautiously.
- **P1:** Broken required gate, material security exposure, or active release blocker; prompt review.
- **P2:** Quality/maintenance/cost deficiency not actively blocking approved delivery.
- **INFO:** Acceptable differing designs or future improvements.
- **UNKNOWN:** Missing evidence; request narrower access/checks instead of claiming pass/fail.

## Per-repo row format

`Repo | branches | workflows | latest relevant refs/runs | required checks verified? | coverage | top findings | risk | next owner | sources`

Each finding should identify the evidence, impact, minimum safe change, verification, and whether this is only a suggestion or an approved assignment.

## Reference docs (recheck current guidance)

- GitHub required status checks: https://docs.github.com/en/pull-requests/reference/status-checks
- Troubleshooting required checks: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
- Reusable workflows: https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows
- GitHub Actions workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Artifact attestations: https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations