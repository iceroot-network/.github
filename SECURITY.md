# IceRoot security policy

Effective 12 December 2026

## Scope

This policy covers software maintained by IceRoot, including Heartwood Core, the SDKs, the desktop and mobile wallets, browser extensions and the hosted read-only wallet. It also covers IceRoot-operated services at `iceroot.com`, `docs.iceroot.com`, `scan.iceroot.com` and `validators.iceroot.com`. Get separate permission to test third-party nodes, wallets, exchanges or services.

### Supported versions

For Heartwood Core, the SDKs and the wallets, we support only the latest release on `prod`. We do not backport security fixes. Older testnet tags retire when a new testnet tag is published. Node operators must upgrade to the latest testnet tag.

## Report privately

Use the [IceRoot organization’s GitHub private reporting form](https://github.com/iceroot-network/.github/security/advisories/new) first. It accepts reports for any IceRoot repository. Email is the second channel. Send reports to [legal@mono-labs.org](mailto:legal@mono-labs.org). Mono Labs R&D LLC publishes this policy.

Identify the affected component, version or commit and describe the impact. Include the minimum evidence needed to reproduce it safely on a local copy or private devnet. Leave out private keys, recovery phrases, passwords and other people’s personal information. Keep vulnerability details out of public issues, pull requests and contribution records. If you are unsure whether a bug affects security, report it privately first.

## Research rules and safe harbor

Use local copies, private devnets and accounts you control. Keep testing off mainnet, live websites and nodes operated by others. Public testnet validators may test the public testnet under its published rules. Avoid disruption to shared services, social engineering and physical attacks. Leave other people’s accounts, data, keys and funds alone. If you encounter any of them, stop and report privately. Stop testing once you can reproduce the issue.

Mono Labs R&D LLC authorizes good-faith research within these rules and will neither pursue legal action nor request a law-enforcement investigation solely for such research. This commitment applies to actions within its control.

## Response and disclosure

| Step | Timing |
| --- | --- |
| Acknowledgment | Within 3 working days of receipt |
| Severity rating | Within 14 calendar days of receipt |
| Progress updates | At least every 14 calendar days through resolution |
| Target for a Critical or High fix | 30 calendar days |
| Target for a Medium or Low fix | 90 calendar days |

We explain the severity rating in writing. You may request one second review. Fix dates are targets.

Give us 90 calendar days from receipt to investigate and address the issue. Keep details private during that period and contact us near the end if the report remains open so we can coordinate disclosure or agree on more time. We publish a GitHub advisory for each fixed report once the fix is live, within 90 days unless a consensus fix is still awaiting activation.

We disclose consensus vulnerabilities after the fix passes its activation height. Until then, the security release states the activation height and withholds vulnerability details. If the height cannot be reached within 90 days, we may extend publication once by up to 30 calendar days and explain the reason publicly. The latest publication date under that extension is 120 calendar days after receipt.

After the advisory is published, you may publish your account of the finding. You can choose GitHub attribution or remain anonymous. Disclosure of live-network incidents is handled case by case.

## Bounties

A report carries no guarantee of payment. The [bounty program](https://docs.iceroot.com/programs/bounties/) defines eligibility and the provisional ROOT reward schedule. A private first report and a working reproduction are required for security rewards. Security rewards become payable after advisory publication and follow the program’s account-binding and payment rules. The [programs repository](https://github.com/iceroot-network/programs) holds the public reward record.
