# Dependency review schedule

NayiemW reviews dependencies every 30 days for public repositories and every 90 days for the other areas below. All dates are in UTC. The initial review on 2026-12-15 established the schedule and assigned responsibility for each area.

| Area | Owner | Last review (UTC) | Next review (UTC) |
| --- | --- | --- | --- |
| Community policies and workflows | NayiemW | 2026-12-15 | 2027-01-14 |
| Heartwood Core | NayiemW | 2026-12-15 | 2027-01-14 |
| Desktop wallet | NayiemW | 2026-12-15 | 2027-01-14 |
| Go SDK | NayiemW | 2026-12-15 | 2027-01-14 |
| Rust SDK | NayiemW | 2026-12-15 | 2027-01-14 |
| TypeScript SDK | NayiemW | 2026-12-15 | 2027-01-14 |
| Programs | NayiemW | 2026-12-15 | 2027-01-14 |
| Browser wallet | NayiemW | 2026-12-15 | 2027-03-15 |
| Mobile wallet | NayiemW | 2026-12-15 | 2027-03-15 |
| Website | NayiemW | 2026-12-15 | 2027-03-15 |
| Documentation | NayiemW | 2026-12-15 | 2027-03-15 |
| Block explorer | NayiemW | 2026-12-15 | 2027-03-15 |
| Validator portal | NayiemW | 2026-12-15 | 2027-03-15 |
| Media kit | NayiemW | 2026-12-15 | 2027-03-15 |
| Whitepaper | NayiemW | 2026-12-15 | 2027-03-15 |
| Core development | NayiemW | 2026-12-15 | 2027-03-15 |
| Go SDK development | NayiemW | 2026-12-15 | 2027-03-15 |
| TypeScript SDK development | NayiemW | 2026-12-15 | 2027-03-15 |
| SDK reference | NayiemW | 2026-12-15 | 2027-03-15 |
| Post-quantum cryptography reference | NayiemW | 2026-12-15 | 2027-03-15 |
| Historical node reference | NayiemW | 2026-12-15 | 2027-03-15 |

After each review, update both dates and link the last review date to the pull request or check run. Record which updates were made or deferred and why in the pull request.

## Promote a release

1. Finish and test the change on `dev`.
2. Just before the promotion pull request, merge `origin/prod` into `dev` with a merge commit (no
   squash), so `dev` keeps the production history. Type the message yourself:
   `git merge --no-ff origin/prod -m "chore: merge prod into dev"`. Do not merge during a freeze.
3. Open a pull request in the same repository with base `prod` and head `dev`, with a typed title such
   as `chore: promote dev to prod`.
4. Merge when the diff is reviewed, approved and all required checks pass on the final commit. Use the
   typed title as the merge subject. Do not push directly to `prod`.
5. Confirm that the production checks and the release jobs finish.

Keep `dev` after the merge. Never force-push production history. Signing keys belong in GitHub secrets,
never in source files or comments.

## Changes to this repository

Run `python3 .github/scripts/check-content.py`. It checks local links and JSON.
