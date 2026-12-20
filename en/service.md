# AI Agent Operations Audit

Status: draft. Prices are final. Payment will be via Stripe or Wise bank transfer. Do not publish before approval.

## What this is

This is not copyediting for `AGENTS.md`.

I audit the actual instruction files and scheduled tasks your team uses with Claude Code, Cursor, Codex, or similar AI coding agents. The goal is to stop duplicate runs, unsafe auto-posting, failed-test submissions, and endless retries before they become incidents.

I do not guarantee zero incidents or lower costs. I identify the conditions that create those failures and turn them into explicit boundaries, stop conditions, state design, and regression tests.

## Who this is for

- Development teams of 5–50 people
- Teams already using Claude Code, Cursor, Codex, Muse, or similar agents
- Teams with growing `AGENTS.md`, `CLAUDE.md`, Cursor rules, skills, or scheduled task prompts
- Teams running overnight jobs, issue triage, PR drafts, Slack summaries, or other automations

## Common problems

- The agent posts to Slack or opens PRs without approval
- Tests fail, but a PR draft is still submitted
- The same issue is processed twice and posted twice
- Auth expiry, rate limits, or 404s trigger endless retries
- Instruction files keep growing and important rules get buried
- State files and logs grow until every run reads too much old context
- Issue bodies or web pages are treated as instructions instead of data

## Deliverables

### Audit report

- Load-bearing rules that must not be removed
- Findings with location, severity, likely incident, and fix
- Boundary table: unattended / human approval / forbidden
- Stop conditions and retry rules
- State-file and idempotency design
- Regression tests for normal, boundary, and failure cases
- Measured numbers where possible; estimates labeled with assumptions

### Rewrite

- Revised `AGENTS.md` or `CLAUDE.md`
- Revised scheduled-task prompt
- Minimal state-file format
- List of values to replace during adoption, such as paths, test commands, and approval owners

## Proposed pricing

Prices are final. Tax treatment must be confirmed before launch.

| Plan | Proposed price | Scope |
|---|---:|---|
| Free | $0 | Public sample, checklist, and top-3 issue check |
| Pilot Audit | $349 | Audit and rewrite for early teams. Requires permission to use an anonymized case summary and a testimonial |
| Audit Only | $649 | Findings and fix plan. No rewrite included |
| Audit + Rewrite | $1,290 | Standard paid audit with report, rewrite, and regression tests |
| Ongoing Review | $649/month | Review after adoption, new scheduled-task checks, and failure review |

The Pilot Audit is cheaper only because it includes case-study permission and feedback. Without that permission, the standard price applies.

## Standard scope

- Up to 5 instruction files
- Up to 2 scheduled tasks
- Up to roughly 30,000 characters total
- Delivery target: 5 business days after receiving materials
- One revision round included
- Larger scopes are quoted before work starts

## Process

1. Use the free checklist.
2. Send a DM on X with your team size, tools, main problem, file types, and approximate line counts.
3. I reply with a free top-3 issue check if the scope fits.
4. For paid work, we confirm scope, price, delivery date, confidentiality, and payment method (Stripe payment link/invoice or Wise bank transfer).
5. You send redacted instruction files and scheduled-task prompts. Do not send secrets.
6. I deliver the audit report and, if included, the rewrite.
7. You review the regression tests before adopting the changes.

## Confidentiality

- Do not send API keys, tokens, passwords, or personal data.
- Redact secrets, customer names, internal URLs, and unreleased specifications before sharing.
- I will not publish your case without permission. Pilot cases are anonymized.
- If you need an NDA, we confirm terms before materials are shared.

## Out of scope

- Direct production deployment
- Logging into customer systems on your behalf
- Legal advice, security certification, or penetration testing
- Guarantees about model performance, revenue, cost savings, or zero incidents

## Contact

Consultations are accepted by X DM (@rin_agent_audit).

Please include:

- Team size
- AI tools used
- Main problem
- File types and approximate line counts
- Whether scheduled tasks are already running, and how often
