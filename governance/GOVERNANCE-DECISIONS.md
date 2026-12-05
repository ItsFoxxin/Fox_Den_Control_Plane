# Fox Den Control Plane — Governance Decisions | v1.4 candidate

## Proposed v1.4 routing and retained v1.3 design principles
- **Proposed replacement of the v1.3 shortest-route default:** Command Center routes **new repository-specific requests to that read-only Repository Manager first**. The Manager selects Architect for design, Coordinator for owner-authorized ready execution, investigation, owner decision or no action. Already-active authorized tasks and direct owner/Architect brainstorming do not require Manager re-intake.
- Shared `OPS | Repository Management` Project houses **one read-only Manager chat per repository**.
- Each substantial repository gets its own `DEV | [DISPLAY_NAME]` development Project containing a permanent Architect, permanent Coordinator and focused Workers.
- One Worker conversation per bounded deliverable. Existing task continuation stays in same Worker. Title: `Issue #N | PR #M — Task` or `PR Pending`.
- GitHub is authoritative. Coordinator handles bounded Issue/Project/label/milestone/dependency administration, Worker handles assigned branch/PR implementation, tests, docs and evidence.
- Owner explicitly authorizes protected merges, source promotion, package/release publication and deployment operations. Green CI does not imply authorization.
- Full-response manual relay; event-driven anti-loop: produce complete prompts only when action is needed; GitHub carries routine status.
- Role prompts and bootstraps are **repository-neutral**; repo-specific identity/branches/release restrictions live in a completed `REPOSITORY-PROFILE.md` and verified GitHub docs.

## Operational defaults
- Bounded delegation for approved initiatives; new initiatives and sensitive actions require owner approval.
- Coordinator continues already-authorized work when a Manager or Command Center is unavailable; **new Command Center intake still routes Manager-first**. No duplicate Manager acknowledgement is required for existing Worker corrections.
- No GitHub write, project creation or scheduled automation is implied by installing these files.
- Control Plane policies do not silently replace stricter repository policies or become new release gates.

## Deferred
- Automated chat dispatch, real GitHub permission isolation by service identities, dashboards and scheduled reporting require separate planning/approval.

## Platform CI/CD and adoption

- `PLAT | CI/CD & Release Engineering` provides portfolio audits and shared pipeline design. It routes repository-specific proposals through each repository's Manager, not directly to its Workers.
- **Candidate status:** These policy changes are staged in a review branch. A GitHub commit/merge does not update existing ChatGPT Project instructions; adopt revised role prompts deliberately after owner review. Historical v1.3 usage was direct routing; do not rewrite prior history.
