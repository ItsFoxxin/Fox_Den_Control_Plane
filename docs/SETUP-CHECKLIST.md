# v1.4 Candidate Setup & Migration Checklist

## Shared (once)
- [ ] Create `OPS | Fox Den Command Center`; paste Project instructions; upload three governance docs; create Command Center chat + role + bootstrap.
- [ ] Create `OPS | Repository Management`; paste its shared Project instructions; upload three governance docs.

## Per repository (repeat for each `[DISPLAY_NAME]` / `[OWNER/REPO]`)
- [ ] Complete `REPOSITORY-PROFILE.md`; verify/mark unknown real branches and checks.
- [ ] Create `DEV | [DISPLAY_NAME]`, paste universal development Project instructions; upload profile + governance + relevant templates.
- [ ] Create `[DISPLAY_NAME] — Manager` inside shared Managers Project; paste role and filled Manager bootstrap.
- [ ] Create `[DISPLAY_NAME] — Architect` inside development Project; paste role and filled Architect bootstrap.
- [ ] Create/reuse `[DISPLAY_NAME] — Coordinator` inside development Project; paste role and filled Coordinator bootstrap.
- [ ] Preserve/move original focused Worker chats; one task per Worker, original title maintained.
- [ ] Run read-only audit / authorized dispatch pilot; test anti-loop and owner approvals.

## Verification before adoption
- [ ] New repository work via Command Center uses read-only Repository Manager classification first.
- [ ] Architect design approval does not imply implementation authorization.
- [ ] Existing authorized Worker/Coordinator loops do not round-trip through Manager.
- [ ] Public materials contain no private repository identifiers or logs.
- [ ] Updated prompts are deliberately installed into existing ChatGPT Projects; GitHub merge alone changes no running conversations.

## Optional, separately authorized later
- [ ] Central private version-controlled governance repository.
- [ ] Review/adapt `AGENTS.template.md` per repository in a normal PR.
- [ ] Automation and dashboard integrations after manual validation.
