![IceRoot — Build on ice](../banner.png)

## Build on ice.

IceRoot is a post-quantum Layer 1 asset-continuity blockchain for creating, holding, transferring, and migrating native digital assets.

Its architecture combines **ML-DSA-65 (FIPS 204)** post-quantum signatures, **hybrid X25519 + ML-KEM-768** peer-to-peer transport encryption, **QDPoS** (post-quantum delegated proof of stake) consensus, and **Seedbed** fixed-supply native assets without smart contracts.

[Website](https://iceroot.com) · [Documentation](https://docs.iceroot.com) · [Explorer](https://scan.iceroot.com) · [Validators](https://validators.iceroot.com) · [Downloads](https://iceroot.com/downloads) · [X](https://x.com/IceRootNetwork) · [Telegram](https://t.me/monolabs_org)

### One builder, two networks

Mono Labs R&D LLC builds IceRoot and [Monolythium](https://monolythium.com). IceRoot focuses on asset continuity; Monolythium focuses on programmable applications and execution.

LYTH is planned to launch as a native asset on IceRoot, then migrate to Monolythium when its network is ready. It follows the ordinary asset and migration rules available to other projects. ROOT remains IceRoot's distinct token for fees and voting.

On mainnet, development and ecosystem funding come from 10% of newly generated block rewards: 5% for the Development Fund and 5% for the Ecosystem Fund. No ICO, no presale, no founder allocation. Read [how IceRoot is funded](https://iceroot.com/funding) and [what both funds pay for](https://docs.iceroot.com/network/funding/).

Read [About IceRoot](https://docs.iceroot.com/getting-started/about/), [Post-Quantum Cryptography](https://docs.iceroot.com/core/cryptography/), and [why Mono Labs is building both networks](https://nayiem.com/why-iceroot-and-monolythium/).

### Engineering approach

Heartwood, IceRoot's node software, starts from ARK and Solar protocol designs. Development proceeds through a new Rust implementation checked against a pinned Solar reference, followed by IceRoot-specific protocol changes.

### Public repositories

| Repository | Description | Documentation |
| --- | --- | --- |
| [Heartwood Core](https://github.com/iceroot-network/heartwood-core) | Rust node implementation: signed testnet releases and the public devnet | [Run a node](https://docs.iceroot.com/core/installation/) |
| [Desktop wallet](https://github.com/iceroot-network/desktop-wallet) | Non-custodial post-quantum desktop wallet with native Rust ML-DSA-65 signing | [Desktop guide](https://docs.iceroot.com/wallets/desktop/) |
| [Rust SDK](https://github.com/iceroot-network/sdk-rust) | Core Rust SDK: keys, addresses, transactions, signing, and node API client | [SDK reference](https://docs.iceroot.com/developers/sdk/) |
| [TypeScript SDK](https://github.com/iceroot-network/sdk-typescript) | TypeScript and JavaScript SDK compiled from the Rust core via WebAssembly | [SDK reference](https://docs.iceroot.com/developers/sdk/) |
| [Go SDK](https://github.com/iceroot-network/sdk-go) | Pure-Go SDK with embedded WebAssembly core | [SDK reference](https://docs.iceroot.com/developers/sdk/) |
| [Programs](https://github.com/iceroot-network/programs) | Public community programs, bounty records, monthly statements, and payout bindings | [Community programs](https://iceroot.com/community-programs) |

Live web interfaces: [IceRoot Explorer](https://scan.iceroot.com) ([guide](https://docs.iceroot.com/network/explorer/)) · [Validator Portal](https://validators.iceroot.com) ([proposal guide](https://docs.iceroot.com/validators/proposal/)) · [Mobile Wallet Guide](https://docs.iceroot.com/wallets/mobile/)

### Make something with IceRoot

Start with the [developer guides](https://docs.iceroot.com/developers/overview/), explore the [API reference](https://docs.iceroot.com/developers/rest-api/), or read the [whitepaper](https://docs.iceroot.com/reference/whitepaper/).

[Website llms.txt](https://iceroot.com/llms.txt) · [Documentation index — llms.txt](https://docs.iceroot.com/llms.txt)

### Licences

| Material | Licence |
| --- | --- |
| Heartwood Core: consensus, validator software, peer-to-peer networking | AGPL-3.0-only |
| Standalone cryptographic libraries | Apache-2.0 |
| Rust, TypeScript, Go and Python SDKs | Apache-2.0 |
| Wallets, block explorer, validators portal | Apache-2.0 |
| Whitepaper, technical documentation, research publications | CC-BY-4.0 |
| Logos and branding | All rights reserved |

Each repository states its own licence in its README and in REUSE.toml. See the [trademark policy](https://github.com/iceroot-network/.github/blob/prod/TRADEMARK.md).

Security reports and bug reports can earn provisional ROOT rewards. Merged contributions can earn rewards after you sign the [Contributor License Agreement](https://github.com/iceroot-network/.github/blob/prod/CLA.md). Read the [bounty rules](https://github.com/iceroot-network/.github/blob/prod/CONTRIBUTING.md#bounties), and [report vulnerabilities privately](https://github.com/iceroot-network/.github/security/advisories/new).

[X](https://x.com/IceRootNetwork) · [Telegram](https://t.me/monolabs_org) · [Contributing](https://github.com/iceroot-network/.github/blob/prod/CONTRIBUTING.md) · [Security](https://github.com/iceroot-network/.github/blob/prod/SECURITY.md)
