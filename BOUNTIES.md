# Bounties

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

You need a GitHub account and a signed [CLA](CONTRIBUTING.md#contributor-license-agreement) to earn a bounty. IceRoot team members are ineligible. The same applies to people paid for IceRoot work, holders of pool or fund keys and people who rate bounties. Validators and other related parties follow the same rules and rates. If you are a related party, disclose the relationship in your claim for the public record.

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
