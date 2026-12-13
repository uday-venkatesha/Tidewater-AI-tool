## Ticket

TIDE-<!-- number -->  <!-- One ticket per pull request. Title format: "TIDE-11: Add invoice upload endpoint" -->

## What and why

<!-- What changes, and why this approach rather than another. Link the ADR if this PR carries out a decision. -->

## How to test

<!-- Exact commands or clicks a reviewer can follow without asking you anything. -->

```bash

```

## Screenshots or output

<!-- UI work: before and after. API work: an example request and response. Synthetic data only. -->

## Compliance

Policies touched: <!-- e.g. SEC-1, PRIV-2. Write "none" if none. -->

- [ ] No secrets, personal data or real bank numbers in code, fixtures, screenshots or logs (SEC-1, PRIV-3, PRIV-5)
- [ ] Any new endpoint checks the caller's role on the server (SEC-4)
- [ ] Any new status change or field edit writes an audit record (AUD-3)
- [ ] No unredacted invoice text is sent to the LLM (PRIV-2)
- [ ] Not applicable: this PR touches none of the above

## Definition of Done

- [ ] Tests added or updated, and coverage is still at or above 70%
- [ ] CI is green
- [ ] README, ADR or runbook updated if behavior or setup changed
- [ ] Every acceptance criterion shown working (see "How to test")
- [ ] Ticket moved to "In review" in the backlog with this PR's link

## Tech Lead review

<!-- Paste Ravi's verdict (Approve / Request changes) and the date here before you merge. -->
