# Fox Den Control Plane — File Manifest

This manifest lists the files on the **v1.4 candidate review branch** at the time of the structural cleanup. It is navigation, not an instruction to install every role in every Project. The authoritative contents remain the checked-in files.

## Root files

- [`.gitignore`](../.gitignore)
- [`CHANGELOG.md`](../CHANGELOG.md)
- [`README.md`](../README.md)
- [`START-HERE.md`](../START-HERE.md)

## `governance/` — Shared authority, communication, handoff and decision policies

- [`governance/COMMUNICATION-AND-ROUTING.md`](../governance/COMMUNICATION-AND-ROUTING.md)
- [`governance/GOVERNANCE-DECISIONS.md`](../governance/GOVERNANCE-DECISIONS.md)
- [`governance/HANDOFF-PROTOCOL.md`](../governance/HANDOFF-PROTOCOL.md)
- [`governance/OPERATING-POLICY.md`](../governance/OPERATING-POLICY.md)

## `project-instructions/` — Copy into ChatGPT Project settings

- [`project-instructions/COMMAND-CENTER-PROJECT.md`](../project-instructions/COMMAND-CENTER-PROJECT.md)
- [`project-instructions/PLATFORM-PROJECT.md`](../project-instructions/PLATFORM-PROJECT.md)
- [`project-instructions/REPOSITORY-DEVELOPMENT-PROJECT.md`](../project-instructions/REPOSITORY-DEVELOPMENT-PROJECT.md)
- [`project-instructions/REPOSITORY-MANAGEMENT-PROJECT.md`](../project-instructions/REPOSITORY-MANAGEMENT-PROJECT.md)

## `roles/` — Individual chat role prompts

- [`roles/ARCHITECT.md`](../roles/ARCHITECT.md)
- [`roles/BUILD-AND-RELEASE-VALIDATOR.md`](../roles/BUILD-AND-RELEASE-VALIDATOR.md)
- [`roles/COMMAND-CENTER.md`](../roles/COMMAND-CENTER.md)
- [`roles/COORDINATOR.md`](../roles/COORDINATOR.md)
- [`roles/PIPELINE-ARCHITECT-AND-AUDITOR.md`](../roles/PIPELINE-ARCHITECT-AND-AUDITOR.md)
- [`roles/PLATFORM-COORDINATOR.md`](../roles/PLATFORM-COORDINATOR.md)
- [`roles/REPOSITORY-MANAGER.md`](../roles/REPOSITORY-MANAGER.md)
- [`roles/WORKER.md`](../roles/WORKER.md)

## `launch/` — One-time bootstrap/assignment messages

- [`launch/BOOTSTRAP-ARCHITECT.md`](../launch/BOOTSTRAP-ARCHITECT.md)
- [`launch/BOOTSTRAP-COMMAND-CENTER.md`](../launch/BOOTSTRAP-COMMAND-CENTER.md)
- [`launch/BOOTSTRAP-COORDINATOR.md`](../launch/BOOTSTRAP-COORDINATOR.md)
- [`launch/BOOTSTRAP-EXISTING-WORKER.md`](../launch/BOOTSTRAP-EXISTING-WORKER.md)
- [`launch/BOOTSTRAP-NEW-WORKER.md`](../launch/BOOTSTRAP-NEW-WORKER.md)
- [`launch/BOOTSTRAP-REPOSITORY-MANAGER.md`](../launch/BOOTSTRAP-REPOSITORY-MANAGER.md)
- [`launch/BOOTSTRAP-REPOSITORY-PROFILE.md`](../launch/BOOTSTRAP-REPOSITORY-PROFILE.md)
- [`launch/FIRST-PORTFOLIO-CI-CD-AUDIT.md`](../launch/FIRST-PORTFOLIO-CI-CD-AUDIT.md)

## `templates/` — Handoffs, tracking, audit criteria

- [`templates/CI-CD-AUDIT-RUBRIC.md`](../templates/CI-CD-AUDIT-RUBRIC.md)
- [`templates/GITHUB-TRACKING.md`](../templates/GITHUB-TRACKING.md)
- [`templates/OPERATIONAL-HANDOFFS.md`](../templates/OPERATIONAL-HANDOFFS.md)
- [`templates/REPOSITORY-MANAGER-CI-CD-HANDOFF.md`](../templates/REPOSITORY-MANAGER-CI-CD-HANDOFF.md)

## `repository-profile/` — Repository-scoped configuration template

- [`repository-profile/REPOSITORY-PROFILE.template.md`](../repository-profile/REPOSITORY-PROFILE.template.md)

## `repository-baselines/` — Optional repository AGENTS guidance

- [`repository-baselines/AGENTS.template.md`](../repository-baselines/AGENTS.template.md)

## `docs/` — Setup guides, public data policy and dated Platform references

- [`docs/FILE-MANIFEST.md`](../docs/FILE-MANIFEST.md)
- [`docs/PUBLIC-DATA-POLICY.md`](../docs/PUBLIC-DATA-POLICY.md)
- [`docs/SETUP-CHECKLIST.md`](../docs/SETUP-CHECKLIST.md)
- [`docs/platform/README.md`](../docs/platform/README.md)
- [`docs/platform/REPOSITORY-INVENTORY.md`](../docs/platform/REPOSITORY-INVENTORY.md)
- [`docs/platform/START-HERE.md`](../docs/platform/START-HERE.md)

## `tests/` — Read-only behavioral regression tests

- [`tests/ACCEPTANCE-TESTS.md`](../tests/ACCEPTANCE-TESTS.md)

## Placement rules

- Project instructions → **Project settings**, not a shared Project file.
- Shared governance and applicable templates → **Project files**.
- Roles and bootstraps → the **specific role chat**; a Coordinator assignment is required to start a Worker.
- Completed repository profiles and private operational findings stay in restricted locations, never this public repository.
- Review the [main setup guide](../START-HERE.md) and the [Platform setup guide](platform/START-HERE.md) before installation.
