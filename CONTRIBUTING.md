# Contributing to IceRoot

Choose a project from the [documentation](https://docs.iceroot.com). Its README describes the prerequisites, local build, and checks.

## Issues and security reports

Issues are welcome. Please open one for a bug, a question or an idea. Private
security reports are welcome too. Send them as [SECURITY.md](SECURITY.md)
describes. Do not put exploit details in a public issue.

Everything in this repository is licensed as the [README](README.md) says.

## Branches

- **`prod` is the default production branch.** Changes enter it only through a pull request from this repository's `dev` branch.
- **`dev` is the development branch.** Make changes and run builds and tests locally here. Open pull requests from forks against `dev`.
- Production CI runs after a `dev → prod` pull request is merged. Development pushes and open pull requests do not trigger build or signing jobs.

```sh
git fetch origin
git switch dev
git pull --ff-only origin dev
```

Keep a change focused. Include the reason for the change, how to exercise it, and the checks you ran. For interface changes, include screenshots at the affected screen sizes and follow the shared IceRoot design system tokens committed in each application repository.

## Promote a release

1. Finish and test the change on `dev`.
2. Just before each promotion pull request, fetch and merge `origin/prod` into `dev` with a merge commit (no squash) so `dev` retains the production history. Do not merge during a freeze.
3. Open a pull request with base `prod` and head `dev` in the same repository.
4. The maintainer reviews the diff and merges the pull request once all required checks pass on the final commit. Do not push directly to `prod`.
5. Confirm the production checks and deployment or release jobs complete.

“Reviewed” means the maintainer has checked the diff. The maintainer's merge and the passing required checks on the final commit are the decision record. No separate approval is required until an independent reviewer is named.

Keep `dev` after merging; it is a permanent branch. Never force-push production history. Signing credentials belong in GitHub secrets, never in source files or pull request comments.

## Dependency reviews

See the [maintenance schedule](MAINTENANCE.md) for review dates and responsibilities.

## Documentation and assets

Use **validator** for a network validator. Write product documentation in clear, concrete language. Preserve license notices and compatibility identifiers when using third-party code.

Use the current logo and shared design tokens published across [iceroot.com](https://iceroot.com) and the application repositories. Keep visual token changes consistent across applications.

For vulnerabilities, follow the [security policy](SECURITY.md).

## Contributor License Agreement

Before a pull request from outside the Mono Labs team can be merged, its author signs the [Contributor License Agreement](https://github.com/iceroot-network/.github/blob/prod/CLA.md) once. The CLA check on the pull request tells you how: you comment with one sentence, and your GitHub account name, the time and the pull request are recorded in the repository.

If you only report faults and have no pull request, post the same sentence on [this page](https://github.com/iceroot-network/programs/issues/51). It has the same effect.

You keep the copyright in your work. The agreement lets Mono Labs R&D LLC use your contribution under the licence the repository has today and, as IceRoot grows, under other terms, including commercial terms, and lets it change the licence of future releases. If you contribute for an employer, a client or a school, read section 8 of the agreement and write to legal@mono-labs.org before you open the pull request: a comment cannot sign for an organisation. A security patch that you send privately under the [security policy](SECURITY.md) is covered by the agreement too. A contribution earns no bounty until the agreement is signed.

The check stores your signature in `signatures/cla.json` on the `cla-signatures` branch of the repository where you sign. The public record includes your GitHub login and numeric ID, your comment and its link, the time, the pull request if there is one and the SHA-256 hash of the agreement. The check recognises the same signature across participating IceRoot repositories.

## Bounties

Bug reports and security reports can earn ROOT from the Security and bug bounties pool. Merged code, documentation and tests in iceroot-network repositories can earn ROOT from the Developer ecosystem pool. Maintainers review and rate the work. The [programs repository](https://github.com/iceroot-network/programs) holds the public bounty records, monthly statements and account bindings. Its `Bounty records` workflow is currently disabled.

| Contribution | Provisional reward (ROOT) |
| --- | ---: |
| Tier 1: major feature, subsystem, tool or test suite, or a large refactor that keeps every test passing | 2,500 |
| Tier 2: bug fix with a test, measured performance improvement, or new guide or reference page | 1,000 |
| Tier 3: small fix with a test, added tests for existing code, or substantive documentation correction | 250 |
| Posted bounty: a task whose amount a maintainer states before work starts | Up to 12,500 |

Typos, link fixes, formatting, dependency bumps and generated files receive credit only. The final table is not published yet.

Maintainers review the rates quarterly. The table in force when your report or pull request first arrives sets the rate. We use the earliest verified submission time in UTC, including the original private submission for a security report. Issue closure, merge, advisory publication, claims and claim edits cannot change that rate. Posted tasks use the amount offered before work starts. A review never reduces an earned reward.

The Developer ecosystem pool has a provisional yearly cap of 375,000 ROOT. One cap covers the entire pre-mainnet period. Yearly periods start at mainnet genesis. For new rewards collected together, the earliest verified acceptance gets priority within each pool. The item URL breaks ties. Rewards that exceed the remaining cap queue in full for the next period, oldest first, ahead of new rewards.

### Who can earn

You need a GitHub account and a signed [CLA](#contributor-license-agreement) to earn a bounty. IceRoot team members are ineligible. The same applies to people paid for IceRoot work, holders of pool or fund keys and people who rate bounties. Validators and other related parties follow the same rules and rates. If you are a related party, disclose the relationship in your claim for the public record.

### How rewards are awarded

Outside pull requests are welcome. Target the repository's `dev` branch and sign the CLA once before your first merge. A maintainer rates the merged work and explains the rating. You may ask for one second review. A contribution split across several pull requests is rated as one.

For a bug with no security effect, open an issue with steps to reproduce it. The provisional rate for a confirmed bug is 250 ROOT. Report anything with a possible security effect privately first under the [security policy](SECURITY.md). Wait for advisory publication before making a public claim.

One root cause earns one reward. Symptoms of one underlying fault count as one report, whether they are filed together or split across issues, advisories or severities. Lists of small documentation corrections count as one contribution per document pass, not per line. A later report of the same root cause, including one by the same reporter at a different severity, is recorded as a duplicate.

State which row of the reward table your report meets and why, including what an attacker needs and what the effect is in a default deployment. Maintainers rate by demonstrated impact, not by the proposed severity or CVSS score.

A confirmed-bug reward needs steps that show the fault on a released build, a local devnet or a test against the current `dev` branch. Reports based on reading code alone are welcome, but they earn a reward only once the fault is reproduced, by you or by the maintainers.

After acceptance, post a [claim comment](https://github.com/iceroot-network/programs/blob/prod/BOT.md#claim-comments) on the closed issue, merged pull request or public tracking issue. A listed maintainer must confirm the claim after its last edit. The reward record uses your numeric GitHub account ID, which stays the same if you rename the account.

### Before mainnet

1. From the same GitHub account, post a [signed link to your testnet account](https://github.com/iceroot-network/programs/blob/prod/bindings/README.md) in a separate, unedited comment. New and changed links take effect seven days after posting.
2. Wait for the mainnet binding instructions and deadline. You will bind your mainnet address from the linked testnet account using the same memo transaction as the testnet participation pool.
3. Eligible bound rewards become usable at mainnet genesis. If a security advisory is still private at the cutoff, payment moves to a monthly run after publication.

### After mainnet

Once a month the team pays approved rewards manually from each pool's 2-of-3 multisig account. Each payment must match a listed entry. Listing adds no waiting period. Each payout carries the memo `iceroot:pay:v1 <entry id> <fingerprint>`, where the fingerprint is the 64-character fingerprint of the entry's payment details. Find payments in the [monthly statements](https://github.com/iceroot-network/programs/tree/prod/statements). When notifications are enabled, the bot adds the `bounty: paid` label and a link to the record on the source issue or pull request.
