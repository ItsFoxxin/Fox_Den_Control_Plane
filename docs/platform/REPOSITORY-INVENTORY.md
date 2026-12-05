# Public GitHub Actions Baseline — December 5, 2026

**Status:** Partial, dated, read-only observation of **publicly accessible** Fox Den repositories. Not a completed CI security audit. Private repository names, runs, and findings are intentionally **omitted** from this public repository. An authorized auditor must enumerate *all* accessible repositories afresh and keep private output in an approved private channel.

| Public repository | `dev` workflows observed | `main` workflows observed | Snapshot observation | Follow-up |
| --- | ---: | ---: | --- | --- |
| `Fox_Den_Media` | 10 | 3 | Monorepo validation active; CodeQL, Dependency Review and Trivy recent successes | Inspect gate enforcement, publish/deploy separation and cost |
| `Fox_Forge` | 1 | 1 | Release-branch checks succeeded | Verify source promotion and required checks |
| `Arch_Linux_Riced` | 1 | None observed | Layered CI succeeded on animated-lock branch | Verify intended main-branch policy and local acceptance |
| `Gumiho` | 2 | 2 | Development/stable checks succeeded in October | Verify current requirements and supported targets |
| `Media_Downloader` | 1 | None observed | Validation succeeded in October | Determine whether legacy maintenance remains active |
| `Fox_Den_Control_Plane` | None observed | None observed | No Actions runs found | Assess proportionate docs and link validation |

**Public evidence examples:** [Media monorepo](https://github.com/ItsFoxxin/Fox_Den_Media/actions/runs/47502201203), [Media CodeQL](https://github.com/ItsFoxxin/Fox_Den_Media/actions/runs/47502200938), [Arch](https://github.com/ItsFoxxin/Arch_Linux_Riced/actions/runs/47161374590), [FoxForge](https://github.com/ItsFoxxin/Fox_Forge/actions/runs/47501754799), [Gumiho](https://github.com/ItsFoxxin/Gumiho/actions/runs/38792284286), [Media Downloader](https://github.com/ItsFoxxin/Media_Downloader/actions/runs/41194087959).

A workflow file's presence does **not** prove it is required by a ruleset. Recent failure doesn't prove an unresolved issue; no observed runs doesn't prove missing CI. Branch rules, exact job contexts, artifact storage and retention were **not independently verified** in this snapshot.
