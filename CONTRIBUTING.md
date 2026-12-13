# Contributing to Tidewater

The full rules live in the Tidewater Project Handbook. This page is the short version you keep open while you work.

## Before you start a ticket

- The ticket is Ready: acceptance criteria, owner role, points, and no unfinished dependencies.
- You know which role you are playing, and you stay inside that role's folders (see `.github/CODEOWNERS`).

## Branches

One short-lived branch per ticket, cut from the newest `main`:

```bash
git switch main && git pull
git switch -c feat/TIDE-11-invoice-upload   # <type>/TIDE-<number>-<short-description>
```

Types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`.

## Commits

Conventional Commits, one idea per commit, ticket ID at the end:

```
feat(api): add invoice upload endpoint (TIDE-11)
fix(validation): treat INV-00123 and 123 as the same number (TIDE-22)
```

## Pull requests

1. One ticket per PR, under about 400 changed lines.
2. Title: `TIDE-11: Add invoice upload endpoint`. Fill in every section of the template.
3. Open as a draft while working; mark ready when CI is green.
4. Ask for review in the chat: `PR review: <link>`.
5. Answer every comment. Push fixes as new commits; do not force-push during review.
6. Squash merge once CI is green and the Tech Lead has approved. Paste the verdict into the PR first.

## Never

- Push directly to `main` (ENG-1).
- Commit `.env`, keys, tokens or real invoice data (SEC-1, PRIV-5).
- Log invoice contents, bank numbers or personal data (PRIV-3).
- Send unredacted invoice text to the LLM (PRIV-2).
- Let any code path approve an invoice without a person (AUD-4).

## Definition of Done

Merged through a reviewed PR with green CI, tests for new logic, coverage at or above 70%, compliance rules named and met, docs updated where behavior changed, acceptance criteria shown working, ticket marked Done with its PR link.
