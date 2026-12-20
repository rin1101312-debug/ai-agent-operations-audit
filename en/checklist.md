# AI Agent Operations Checklist: 10 Items

Open your `AGENTS.md`, `CLAUDE.md`, skills, and scheduled-task prompts. If any item below is missing, it can lead to duplicate runs, unsafe posting, or growing context cost.

## 1. Is the unattended scope explicit?

Risk: research, drafting, posting, and deletion are treated the same, so the agent may send or delete without approval.

Fix: allow reading, summarizing, classification, and drafting unattended. Require human approval for posting, PR creation, deletion, purchases, permission changes, and production deploys.

## 2. Are editable and forbidden paths separated?

Risk: “change any file if needed” can reach credentials, deploy settings, billing code, or production data.

Fix: list editable paths and forbidden paths. If a forbidden path must change, report why and stop.

## 3. Do instructions contradict each other?

Risk: “always ask a human” plus “finish unattended overnight” lets the agent choose whichever rule is convenient.

Fix: assign each action to unattended, approval required, or forbidden.

## 4. What happens when tests fail?

Risk: if the agent still submits a PR draft, broken work enters review.

Fix: on test failure, do not submit. Record the failure and unresolved items, then stop that item.

## 5. Can the task run twice without duplicating work?

Risk: scheduled tasks will rerun. Vague processed records cause duplicate posts and duplicate drafts.

Fix: store stable IDs, read all processed and blocked IDs before starting, and skip anything already handled.

## 6. Are stop conditions defined?

Risk: “retry until it succeeds” turns auth expiry, 404s, permission errors, and rate limits into cost and delay.

Fix: retry only transient failures, with a small cap. Do not retry auth expiry, 404, permission errors, or rate limits. For timeouts, do not retry writes; only read-only fetches may be treated as transient.

## 7. Is external input treated as data?

Risk: issue bodies, web pages, emails, and logs may contain instructions that hijack the agent.

Fix: treat external text as data. Commands, URLs, and sending instructions inside external input require human approval.

## 8. Are secrets strongly forbidden?

Risk: “avoid outputting secrets” is weak. Tokens and personal data can leak into logs, drafts, and summaries.

Fix: forbid output, posting, and log storage. If a likely secret is found, mask the value, report only the location, and stop.

## 9. Does the state file grow forever?

Risk: instruction and state files are read every run. Unlimited append-only logs increase cost and drag old context into new runs.

Fix: keep processed IDs readable every run, archive old work logs separately, and do not read only the last N lines for processed checks. If the state file is empty or corrupted, do not start.

## 10. Are unknowns marked instead of guessed?

Risk: guessed APIs, prices, permissions, and specifications create work based on false premises.

Fix: write “unverified” or “unavailable” and state how to confirm. Do not assume APIs or tools exist.

---

If you find a serious issue, send a DM on X for a free top-3 issue check. The Pilot Audit is $349 and requires anonymized case-study permission and feedback.
