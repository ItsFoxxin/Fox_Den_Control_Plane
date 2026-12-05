# Public Data Policy

**This Control Plane repository is public.** It may contain reusable governance, role prompts, generic handoff templates, public-source examples and synthetic fixtures.

**Never publish:** credentials, secrets or keys; **private repository names or URLs, non-public Issue/PR references or private Actions run links/results**; internal IPs, hostnames or infrastructure topology; private vulnerability findings; unredacted logs; real user data; private Worker transcripts; operational backups; completed sensitive profiles.

- Public repository names and public source links are acceptable only where those resources are already publicly accessible.
- Portfolio-audit prompts should **discover the authorized inventory at runtime** rather than storing private repository identities or findings in this repository.
- Keep private inventories and findings in a genuinely restricted location; do not paste them into public PR comments or governance templates.
- If sensitive content was previously committed, a later edit does **not** remove it from Git history. Follow the owner's approved handling and history-remediation procedure where necessary.
- No GitHub Action, release, publication, deployment, branch-rule or production change is authorized merely by adding these documents.
