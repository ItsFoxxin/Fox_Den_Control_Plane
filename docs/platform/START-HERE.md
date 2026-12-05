# PLAT | CI/CD & Release Engineering — Start Here

**Version:** 0.1 proposal | **Snapshot date:** December 5, 2026 | **Scope:** repositories enumerated using authorized GitHub access | **GitHub changes:** none

This kit fills a gap in the existing Fox Den Control Plane: the Control Plane has generic role and governance files, but has not had a dedicated **Platform** role/instruction set. These files are staged in a review branch of the Control Plane repository. They are proposed instructions for your ChatGPT Project and do not automatically change any ChatGPT Project settings.

## Setup (one-time)

1. Rename your existing empty CI/CD ChatGPT Project to **`PLAT | CI/CD & Release Engineering`**, if not already named that way.
2. Paste the full content of [`project-instructions/PLATFORM-PROJECT.md`](../../project-instructions/PLATFORM-PROJECT.md) into the Project **instructions** (not as a new chat).
3. Upload the three existing authoritative shared governance documents as Project files: `OPERATING-POLICY.md`, `COMMUNICATION-AND-ROUTING.md`, `HANDOFF-PROTOCOL.md`. Use the current copies from the Control Plane, rather than conflicting copies from old zip archives.
4. Upload the **dated public-safe** [`docs/platform/REPOSITORY-INVENTORY.md`](REPOSITORY-INVENTORY.md) and **[`templates/CI-CD-AUDIT-RUBRIC.md`](../../templates/CI-CD-AUDIT-RUBRIC.md)** as Project reference files. Inventory is a dated starting point; it is **not** authoritative live state.
5. Create permanent chat **`PLAT — Pipeline Architect & Auditor`**. Paste [`roles/PIPELINE-ARCHITECT-AND-AUDITOR.md`](../../roles/PIPELINE-ARCHITECT-AND-AUDITOR.md) into its initial message.
6. Create permanent chat **`PLAT — Coordinator`**. Paste [`roles/PLATFORM-COORDINATOR.md`](../../roles/PLATFORM-COORDINATOR.md) into its initial message.
7. Start your actual all-repository audit by pasting **all** of [`launch/FIRST-PORTFOLIO-CI-CD-AUDIT.md`](../../launch/FIRST-PORTFOLIO-CI-CD-AUDIT.md) into the **Pipeline Architect & Auditor** chat. You need not forward anything to the Coordinator until there are concrete, authorized remediation tasks or meaningful cross-repo decisions.

## Optional (not a permanent chat yet)

If one pipeline or artifact needs a separate independent check, start a new focused chat using [`roles/BUILD-AND-RELEASE-VALIDATOR.md`](../../roles/BUILD-AND-RELEASE-VALIDATOR.md) and a task-specific prompt from the Platform Coordinator. Avoid routing independent review to the agent that authored the change.

## Routing: managers are the repository intake gate

For a repository-specific change: **Platform Architect/Auditor → Repository Manager → (Repository Architect if design required / Repository Coordinator if implementation-ready and authorized) → focused Worker**. Once work is assigned, it stays with the Repository Coordinator until a real blocker/decision. This follows the owner's newer **Manager-first intake preference**. It is a proposed update relative to older Control Plane v1.3 prompt files, which may still say Command Center routes directly to Coordinators; those older files have **not** been changed by this kit.

The Platform Coordinator is useful for shared standards, sequencing and cross-repository dependencies. It must not become a second Coordinator for every repository's normal PRs.

## What the first audit should deliver

- An evidence-linked matrix for **all currently accessible** repositories. Keep any private-repo rows and evidence in a private channel.
- Baseline workflow inventory: development, release, static analysis, dependency scanning, image/artifact and documentation checks.
- Separate verification of actual required status checks and branch rulesets; don't assume workflow existence means enforcement.
- A short risk-ranked backlog, with **no changes yet**.
- **ONE** recommendation per repo or cross-repo topic; no redundant Worker prompts or acknowledgment loops.

## Boundaries

- **READ ONLY until explicitly authorized.** No creation/edit of repo files, branch protection, GitHub settings, secrets, runners, workflow reruns, releases, tags, deployments or PRs.
- Don't enforce identical CI on unlike repositories. The docs-only Control Plane and legacy Media Downloader have different needs than a production-releasing media monorepo or another game repository.
- No production deployment or release decisions are delegated by a green CI run.
- Treat private repository identifiers, CI run URLs and sensitive findings as confidential; do not publish them back into this public Control Plane repo.
