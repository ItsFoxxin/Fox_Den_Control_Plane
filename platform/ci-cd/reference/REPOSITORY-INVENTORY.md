# Initial GitHub Actions Inventory — December 5, 2026

**Evidence status:** live **read-only snapshot**, not a complete audit. Workflow files were listed via `.github/workflows/` on `dev` and `main` where those paths exist, and the four most recent available Actions runs were inspected. `UNKNOWN` denotes an unverified condition. Rerun the audit for up-to-date conclusions.

| Repo | `dev` workflow files | `main` workflow files | Most recent observed run | Notes to inspect |
| --- | --- | --- | --- | --- |
| `Fox_Den_Media` | 10 | 3 | Dec 5, active monorepo validation; contemporaneous CodeQL/Dependency Review/Trivy successes on a dependency-update branch | Check per-PR required gates, source-to-publish-to-deploy separation, security workflows and cost |
| `Fox_Forge` | 1 | 1 | Dec 5, release-branch checks succeeded | Check 0.4.0 promotion gates, artifacts, branch policy, test evidence |
| `Foxxinthetechguy_Website` | 1 | 1 | Dec 5, website checks succeeded on `dev` | Verify production package/browser tests and promotion rules |
| `Arch_Linux_Riced` | 1 | none observed | Dec 3, Layered CI succeeded on lock-screen branch | Verify intended `main` gate, local security acceptance and why CI source is dev-only |
| `Dead_Circuit` | 5 | 5 | Dec 5, latest run in progress after two failed runs on same feature branch | Review failing checks, release/export gates and engine/toolchain matrix |
| `Gumiho` | 2 | 2 | Oct 15, dev and stable CI succeeded | Verify both supported client/relay builds and absence of recent changes |
| `Media_Downloader` | 1 | none observed | Oct 31, validation succeeded | Legacy status: confirm whether active CI is still required or repo is effectively archival |
| `Fox_Den_Control_Plane` | none observed | none observed | No Actions runs recorded | Governance/docs-only: assess Markdown lint/prompt regression tests proportionately, not full application CI |

## Verified example run URLs

- Website: https://github.com/ItsFoxxin/Foxxinthetechguy_Website/actions/runs/47453244410
- Fox Den Media CodeQL: https://github.com/ItsFoxxin/Fox_Den_Media/actions/runs/47502200938
- Fox Den Media monorepo (in progress at snapshot): https://github.com/ItsFoxxin/Fox_Den_Media/actions/runs/47502201203
- Arch Linux Riced: https://github.com/ItsFoxxin/Arch_Linux_Riced/actions/runs/47161374590
- Dead Circuit recent failure: https://github.com/ItsFoxxin/Dead_Circuit/actions/runs/47502529599
- Dead Circuit subsequent in-progress run: https://github.com/ItsFoxxin/Dead_Circuit/actions/runs/47502760390
- FoxForge: https://github.com/ItsFoxxin/Fox_Forge/actions/runs/47501754799
- Gumiho: https://github.com/ItsFoxxin/Gumiho/actions/runs/38792284286
- Media Downloader: https://github.com/ItsFoxxin/Media_Downloader/actions/runs/41194087959

## Important distinctions

- A workflow file's presence does not prove its jobs are **required** by active branch protections or rulesets.
- No CI runs found does not establish that CI is required or lacking; docs-only and dormant repositories may need fewer gates.
- Recent failures do not establish a current unresolved defect when a later run is still in progress.
- Private repository security details belong in private reports; this inventory intentionally contains only generic CI status.
- Branch settings, exact job checks, package usage and storage retention **were not verified** in this initial inventory.