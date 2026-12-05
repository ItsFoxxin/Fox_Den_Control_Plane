# Copy-ready handoff templates v1.4 candidate

## A. Command Center -> Repository Manager for new repository intake

```md
FROM: Fox Den — Command Center
TO: <Repo> — Manager
TYPE: ACTION — READ-ONLY INTAKE
REPOSITORY: owner/repo
AUTHORITY: <exact owner intent and any existing execution approval; otherwise NONE>
ISSUE/PR: <known refs, otherwise verify/search>
EVIDENCE: <verified GitHub facts, SHA, links, uncertainty>
OBJECTIVE: Classify DESIGN NEEDED -> Architect, READY FOR COORDINATION -> Coordinator only with execution authorization, INVESTIGATION, OWNER DECISION or RECORD. Reuse existing tracking; do not duplicate active assignments.
BOUNDARIES: Manager is read-only; no implementation authorization, repository mutations or protected actions.
REQUIRED OUTPUT: Exactly one actionable handoff if necessary; otherwise concise record.
NEXT ROUTE: Manager
```

## B. Manager -> Coordinator for authorized ready work

```md
FROM: <Repo> — Manager
TO: <Repo> — Coordinator
TYPE: ACTION
REPOSITORY: owner/repo
ISSUE/PR: <references>
EVIDENCE: <source SHA, PR heads, check results, findings + uncertainties>
PRIORITY: <critical/high/normal; grounded explanation>
PREREQUISITES: <merge order, design, authorization, active Workers>
OBJECTIVE: Determine ready authorized work, correct registry/metadata, and produce per-Worker prompts as appropriate.
AUTHORITY: Read-only recommendation; check owner-approved initiative before starting new scope.
REQUIRED OUTPUT: Worker Dispatch Pack or explicit blocker/decision. Do not reply to Manager solely acknowledging receipt.
NEXT ROUTE: Coordinator
```

## B2. Manager -> Architect when design is required

```md
FROM: <Repo> — Manager
TO: <Repo> — Architect
TYPE: ACTION — DESIGN NEEDED
REPOSITORY: owner/repo
ISSUE/PR: <known context or Pending>
EVIDENCE: <current verified GitHub facts, limitations and relevant prior attempts>
OBJECTIVE: Clarify requirements, investigate options, design security/test/migration implications and return a proposed specification for owner review.
AUTHORITY: Read-only design; no implementation, Issues, Worker prompts or protected actions.
REQUIRED OUTPUT: Owner-facing proposed design and open decisions. Handoff to Coordinator only after separate design and execution approval.
NEXT ROUTE: Architect
```

## C. Architect -> Coordinator after approval

```md
FROM: <Repo> — Architect
TO: <Repo> — Coordinator
TYPE: ACTION
DESIGN STATE: OWNER-APPROVED
IMPLEMENTATION AUTHORITY: APPROVED (else do not route)
REPOSITORY: owner/repo
ISSUE: <existing or search/create under authority>
OBJECTIVE: <design summary>
SCOPE / NON-GOALS: <clear lists>
INTERFACES / SECURITY / MIGRATION: <concrete contracts>
TESTS / ACCEPTANCE: <measurable>
DEPENDENCIES: <order and overlap>
REQUIRED OUTPUT: Decomposition into independently reviewable, documented Worker assignments only when execution authorized.
NEXT ROUTE: Coordinator
```

## D. Coordinator -> Worker

```md
FROM: <Repo> — Coordinator
TO: Issue #<N> | PR #<M or Pending> — <Task>
TYPE: ACTION
WORKER: EXISTING | NEW
REPOSITORY: owner/repo
PRIMARY ISSUE: URL
CURRENT PR: URL | Pending
BASE / FEATURE BRANCH: <confirmed names or exact verification instruction>
REFERENCE SHA / EVIDENCE: <verified>
AUTHORITY: <approved initiative and exact bounded operation>
OBJECTIVE: <one deliverable>
IN SCOPE: <specific>
OUT OF SCOPE: <specific>
PRESERVE: <existing contracts/changes>
DEPENDENCIES: <upstream PRs, file ownership, stops>
GITHUB TRACKING: Update own PR/evidence; Coordinator owns Issue labels, Project and milestones; flag missing/unsupported updates.
DOCS & SECURITY: Read actual AGENTS/CONTRIBUTING/SECURITY/versioning policy; never bypass checks/disclose secrets.
TESTS: <exact expected local/CI/negative/staging tests>
ACCEPTANCE: <definition of done>
PROTECTED: No merges, source promotion, publication, production/NAS or unauthorized policy changes.
REPORT BACK: Exact head SHA, diff summary, tests/security/current CI, docs, metadata exceptions, blockers, PR readiness.
NEXT ROUTE: Coordinator
```

## E. Worker -> Coordinator

```md
FROM: Worker — Issue #N | PR #M — Task
TO: <Repo> — Coordinator
TYPE: ACTION | RECORD
REPOSITORY / BRANCH / HEAD SHA: ...
ISSUE / PR URL / STATE: ...
IMPLEMENTED: ...
TESTS & SECURITY: commands, results, current check URLs / head SHA
DOCUMENTATION / TRACKING: applied vs PENDING — NOT APPLIED
DEPENDENCIES / BLOCKERS: ...
GATES: implementation complete? PR ready? merged? runtime acceptance? release? production?
COORDINATOR DECISION NEEDED: corrections | review | test | approval | closeout
NEXT ROUTE: Coordinator
```

## F. Routine record — deliberate terminal response

```md
FROM: <role>
TYPE: RECORD
REPOSITORY: owner/repo
VERIFIED: <links, SHAs, what changed>
TRACKING: APPLIED | PENDING — NOT APPLIED
DECISION: No new action. No material blocker or approval at this stage.
NEXT ROUTE: NONE
```

Do not produce a `COPY TO` section unless a recipient must genuinely act. The destination should not generate a reciprocal acknowledgement.
