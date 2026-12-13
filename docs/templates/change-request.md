# Change request CR-<number>: <what is changing>

Submit to the Change Advisory Board (Luis Ortega) at least 2 business days before the deploy window (OPS-1).

## Summary

- **Requested by:** <!-- role / person -->
- **Release:** <!-- e.g. v1.0.0, git tag and commit SHA -->
- **Tickets and PRs:** <!-- TIDE-x (PR link), ... -->
- **What changes:** <!-- plain-language description a non-engineer understands -->
- **Why now:** <!-- business reason -->

## Risk

- **Level:** <!-- Low / Medium / High -->
- **What could go wrong:**
- **Who would notice, and how fast:**

## Evidence it is ready

- [ ] End-to-end test passed on staging (link to the CI run)
- [ ] Evaluation report meets PRD targets (AI-1)
- [ ] Security review signed off by InfoSec (SEC-8)
- [ ] Audit evidence pack signed off by Internal Audit (AUD-6)
- [ ] UAT signed off by the business owner

## Deployment plan

- **Window:** <!-- date and time; not a Friday, not after 3 pm Pacific, not in month-end close (OPS-2) -->
- **Steps:**
  1.
  2.
- **Smoke test after deploy:**

## Rollback plan

- **Trigger:** <!-- what result makes us roll back -->
- **Steps:** <!-- e.g. redeploy previous tag vX.Y.Z; database migration downgrade if needed -->
- **Time to roll back:**
- **Who decides:**

## Communication

<!-- Who is told before, during and after: AP team, Controller, IT support. -->

## Approvals

| Approver | Role | Decision | Date |
| --- | --- | --- | --- |
| Luis Ortega | CAB chair |  |  |
| Dana Reyes | Business owner |  |  |
| Aisha Bello | Information Security |  |  |
| Greg Moss | Internal Audit |  |  |
