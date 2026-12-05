# Changelog — Fox Den Control Plane

## 1.4.0 candidate — 2026-12-05 (branch review; not automatically adopted)

- Reorganized governance decisions, setup checklist and manifest into purpose-based folders; integrated Platform CI/CD files into shared roles, project-instructions, launch and templates directories.
- Standardized new Command Center repository intake through read-only Repository Managers, while retaining direct authorized Architect → Coordinator and Coordinator ↔ Worker task continuation.
- Changed development ChatGPT Project naming from `OPS` to `DEV` (migration guidance; no automatic Project changes).
- Removed hardcoded old release-status assertions from global governance and aligned role/bootstraps/handoff examples.
- Removed private-repository identifiers and workflow-run references from the current public audit prompt and dated inventory. Previously pushed public history is **not** erased by this edit.
- Expanded manual routing and independence regression tests. No new GitHub Actions runs, PR merges, deployments or production changes are authorized by this branch.


## 1.3.0 — 2026-11-08

- Generalized all five roles and their first-message bootstraps for any GitHub repository.
- Removed Fox Den Media release 1.0.0, `dev`/`main`, NAS/Test51/Test57 and GHCR as universal assumptions; repo-specific restrictions remain under `examples/fox-den-media/` and apply only if actual repo policy requires them.
- Added a reusable repository profile file, bootstrap procedure and generic `AGENTS.md` template.
- Preserved event-driven anti-loop routing, copy-ready Worker Dispatch Packs, and owner approval boundaries.
- Generalized Project instructions, setup documentation, tracking references and manual acceptance tests.
- Earlier kit revision described Media-specific examples; this public repository does not currently include that example folder.
- This is a file kit revision, not a GitHub deployment or a validated live multi-chat system.

## 1.2.0

- Introduced event-driven routing and anti-loop governance; first operational kit with Media-specific bootstrap defaults.
