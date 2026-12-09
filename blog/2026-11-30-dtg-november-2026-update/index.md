---
slug: devtoolsguild-november-2026-update
title: Dev Tools Guild November 2026 update
authors: [abcoathup]
tags: [update]
---

# Dev Tools Guild November 2026 update

_**TL;DR**: Glamsterdam upgrade on Hoodi testnet December 15, no changes to gas repricing. Foundry v1.10 replaces revm with evm2. Solidity 0.9.0 pre-release, first breaking release since 0.8.0._

<!-- truncate -->

## Dev Tools Guild members

### Smart Contract Languages
#### [Solidity](https://soliditylang.org/)
* Solidity [0.8.39](https://www.soliditylang.org/blog/2026/11/19/solidity-0.8.39-release-announcement/): fixes medium severity [overlapping recursive storage struct copy corruption bug](https://www.soliditylang.org/blog/2026/11/19/overlapping-recursive-storage-struct-copy-corruption-bug/) (legacy pipeline 0.4.9 - 0.8.38, IR pipeline 0.8.13 - 0.8.38) and a nested tuple assignment miscompilation.  Warns at the increased contract code size (64 KiB) and initcode size (128 KiB) limits for the Amsterdam EVM version ([EIP-7954](https://forkcast.org/eips/7954)).  Likely the last release of the 0.8 series.
* Solidity [0.9.0-pre.1](https://github.com/argotorg/solidity/releases/tag/v0.9.0-pre.1) (prerelease): [first breaking release since 0.8.0](https://x.com/solidity_lang/status/2125964278998126636), mostly removes features deprecated in 0.8 releases.  Removes ABI coder v1, virtual modifiers, comparison of internal function pointers, the SMTChecker BMC engine and EVM versions Homestead to Byzantium.  Breaking releases planned to be smaller and more frequent.
* Jacob Czepluch: [your first Core Solidity smart contract](https://www.youtube.com/watch?v=qNAbVE4APf8) Devcon 8 workshop.

#### [Vyper](https://vyperlang.org/)
* Vyper [v0.5.0b2](https://github.com/vyperlang/vyper/releases/tag/v0.5.0b2) (beta prerelease): stateless modules are no longer initialized (breaking), amortized appends for unbounded `DynArray`, `raw_call` supports `max_outsize=INF`, custom errors reject positional arguments, plus Venom codegen fixes.

### Client Libraries
#### [alloy](https://alloy.rs/) (Rust)
* alloy [v2.6.0](https://github.com/alloy-rs/alloy/releases/tag/v2.6.0) - [v2.6.1](https://github.com/alloy-rs/alloy/releases/tag/v2.6.1): adds Azure Key Vault signer, EIP-712 typed data signing for Trezor, `fill_and_sign_transaction` on the `Provider` trait, HTTP transport max response size and [EIP-8250](https://forkcast.org/eips/8250) keyed frame nonces.

#### [Nethereum](https://nethereum.com/) (.NET)
* Nethereum [7.1.0](https://github.com/Nethereum/Nethereum/releases/tag/7.1.0): DevP2P & snap sync move from preview to stable, EVM performance improvements, x402 v2 payments, onchain verification of Zisk block proofs and security hardening of peer networking, JSON-RPC & key handling.  Includes breaking changes from 7.0.

#### [viem](https://viem.sh/) (TypeScript)
* viem [v2.57.14](https://github.com/wevm/viem/releases/tag/viem%402.57.14) - [v2.58.8](https://github.com/wevm/viem/releases/tag/viem%402.58.8): v2.57.18 adds `iterateLogs` and a `blockRange` parameter on `getLogs` to read logs across a block range in pages; v2.58.0 has [performance improvements](https://x.com/_jxom/status/2122487770618974661) across ABI encoding & decoding, event logs, RLP, request batching and transaction preparation.
* viem reached [10M weekly downloads](https://x.com/_jxom/status/2123188131981885808).
* Ox [v1.8.13](https://github.com/wevm/ox/releases/tag/ox%401.8.13) - [v1.9.1](https://github.com/wevm/ox/releases/tag/ox%401.9.1): v1.9.0 has faster ABI encoding & decoding, improved tree-shaking and type-checking performance; v1.9.1 adds `blockAccessListHash` ([EIP-7928](https://forkcast.org/eips/7928)) and `slotNumber` ([EIP-7843](https://forkcast.org/eips/7843)) to blocks.
* wagmi [v3.7.10](https://github.com/wevm/wagmi/releases/tag/wagmi%403.7.10) - [v3.7.12](https://github.com/wevm/wagmi/releases/tag/wagmi%403.7.12).

### Frameworks and Dev Environments
#### [Ape Framework](https://docs.apeworx.io/ape)
* Ape [v0.8.54](https://github.com/ApeWorX/ape/releases/tag/v0.8.54) - [v0.8.55](https://github.com/ApeWorX/ape/releases/tag/v0.8.55): decodes custom errors raised in nested calls and by `eth_call`, adds `interval` option for `chain.mine()` and recompiles sources that import a changed source.

#### [Foundry](https://getfoundry.sh/)
* Foundry [v1.9.0](https://github.com/foundry-rs/foundry/releases/tag/v1.9.0): new SolDB debugger, fork reuse, faster invariant shrinking, Anvil mines each transaction as it arrives, `forge properties` & `forge exploit`.  Bundles [Solar v0.3](https://www.paradigm.xyz/writing/solar-100-faster-solidity) (Rust Solidity compiler, now generating EVM bytecode), use with `--use solar`.
* Foundry [v1.10.0](https://github.com/foundry-rs/foundry/releases/tag/v1.10.0): replaces revm with [evm2](https://github.com/alloy-rs/evm2) across Forge, Anvil, Cast & Chisel, pinned Solar releases.  Breaking changes to remappings, test discovery (only `src`, `test` & `script`) and gas snapshots.
* Foundry [v1.10.1](https://github.com/foundry-rs/foundry/releases/tag/v1.10.1): fixes regressions from v1.10.0 (including the linux/arm64 Docker image), adds typed `forge script --args-json` & `vm.getStorageSlot`.  Reverses the v1.10.0 gas change for halting calls under `vm.expectRevert`, regenerate gas snapshots updated for v1.10.0.

#### [Scaffold-ETH](https://scaffoldeth.io/)
* create-eth [v2.0.24](https://github.com/scaffold-eth/create-eth/releases/tag/v2.0.24) - [v2.1.0](https://github.com/scaffold-eth/create-eth/releases/tag/v2.1.0): better feedback for coding agents & CLI workflows (`yarn deploy`, `yarn fork`, `yarn verify` & `yarn ipfs` fail loudly), updated agent rules & skills.  Requires Node.js >= 22.13.0.
* BuidlGuidl [Human + AI Solidity CTF](https://x.com/buidlguidl/status/2120560937770094834) at Devcon 8: 47 teams captured 365 flags, 15 teams cleared all 12 challenges, fastest full clear in 27 minutes.
* Devcon 8 presentations: Austin Griffith [teaching an agent all it needs to know about Ethereum](https://www.youtube.com/watch?v=0rIdqdWI3fo), Pablo Alayeto [learning in the AI era](https://www.youtube.com/watch?v=jcEZ6cUzJac), Shiv Bhonde [building on Ethereum with agents](https://www.youtube.com/watch?v=eX-0g8OcsBY) & Rinat Akhunianov [ETH Evals: testing agents on Ethereum](https://www.youtube.com/watch?v=jCqZD4tS72Y).

### Standardisation Tooling
#### [Sourcify](https://sourcify.dev/)
* Sourcify server [v4.3.0](https://github.com/argotorg/sourcify/releases/tag/sourcify-server%404.3.0) - [v4.4.1](https://github.com/argotorg/sourcify/releases/tag/sourcify-server%404.4.1): [verifies contracts compiled with Solar](https://x.com/SourcifyEth/status/2117528700606664887) (including the Solar bundled in Foundry), security hardening of source fetching and checks the deployed code of factory creation transactions.
* [60M verified contracts](https://x.com/SourcifyEth/status/2125966593318600983) milestone.
* [Who verifies the verifier?](https://docs.sourcify.dev/blog/solc-in-a-zkvm/) (experiment): unmodified solc 0.8.38 run in the SP1 zkVM to produce a proof that source code compiles to a bytecode, without having to trust a verifier like Sourcify.  Exact matches only, proof checked onchain for ~262K gas.
* Kaan Uzdogan: [goodbye YOLO signing](https://www.youtube.com/watch?v=llzYJfeb34Y) Devcon 8 presentation.
* Manuel Wedler: [what does it take to trust a transaction end to end?](https://www.youtube.com/watch?v=NVTVXLAaC6A) Devcon 8 presentation.

## Ethereum Layer 1

### [Glamsterdam upgrade](https://forkcast.org/upgrade/glamsterdam)

* Headliners:
  * Consensus layer: [EIP-7732 ePBS](https://forkcast.org/eips/7732).
  * Execution layer: [EIP-7928 Block-level Access Lists](https://forkcast.org/eips/7928).
* [Glamsterdam activates on Hoodi testnet](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule) December 15 (19:12:24 UTC), with a 200M gas limit.  Mainnet date to be decided, [mid January at the earliest](https://forkcast.org/calls/acde/249/).
* Gas repricing ([EIP-8037](https://forkcast.org/eips/8037) & [EIP-8038](https://forkcast.org/eips/8038)) [ships without protocol changes](https://forkcast.org/calls/acdc/192/).  Spec variants were explored, none fixed all broken invariants without introducing new ones.
  * [EIP-8037/8038 update](https://blog.ethereum.org/2026/11/06/glamsterdam-8037-8038): check whether contracts or offchain code rely on any of the [eight invariants](https://github.com/ethereum/glamsterdam-gas-invariants) broken by the repricing, such as hardcoded gas budgets.  Contact glamsterdam@ethereum.org if affected.
  * ChainSecurity, Dedaub & EF [presented findings](https://forkcast.org/calls/acdt/103/): ~10-15K mainnet contracts affected, mostly hardcoded gas budgets that are insufficient after the upgrade.
  * 50+ affected teams contacted, fixes for high and most medium severity findings [on track for mid January](https://forkcast.org/calls/acdt/104/).
  * Rahul Kothari (EF): [Glamsterdam for app developers](https://www.youtube.com/watch?v=S6dYL7KMvz8) Devcon 8 presentation.
* Test contracts and gas estimation on Sepolia & Hoodi, especially fixed gas stipends, hardcoded gas limits or assumptions about remaining gas.

### [Hegotá upgrade](https://forkcast.org/upgrade/hegota) (target 2027)

* Headliners:
  * Consensus layer: [EIP-7805 FOCIL](https://forkcast.org/eips/7805) (Fork-choice enforced Inclusion Lists).
  * Execution layer: [EIP-8141 Frame transaction](https://forkcast.org/eips/8141).
* FOCIL headliner status [under review](https://forkcast.org/calls/acdc/192/) as post-quantum work is prioritised, decision expected in December.
* [EIP-8198](https://forkcast.org/eips/8198) quick slots [declined for inclusion](https://forkcast.org/calls/acdc/191/), withdrawn by Ethlabs to prioritise post-quantum.  [EIP-8483](https://forkcast.org/eips/8483) post-quantum material registration for validators & builders proposed for inclusion.
* [bogota-devnet-3](https://forkcast.org/networks/bogota-devnet-3/) scope: `PROOF` frames (forward compatibility with post-quantum signature aggregation) and updated [EIP-8298](https://forkcast.org/eips/8298) SETCODEFROM.
* Signalling polls for the names of the upgrades after Hegotá: [I-star](https://ethereum-magicians.org/t/i-star-name-for-consensus-layer-upgrade-after-heze/26717) (consensus layer) & [Devcon city](https://ethereum-magicians.org/t/devcon-city-name-for-execution-layer-upgrade-after-bogota/30195) (execution layer).

### Ethereum Foundation

* [Devcon 8 recap](https://blog.ethereum.org/2026/11/25/devcon-mumbai-wrap) (Mumbai, India): 6,821 attendees, 71% attending their first Devcon.  Talks available on the [Devcon archive](https://archive.devcon.org/watch/?event=devcon8&sort=eventId&order=desc).
* [Devtooling builders session](https://www.youtube.com/watch?v=O_ubnUKwXxU) at Devcon 8: panel hosted by EF Builder Enablement and facilitated by Austin Griffith, devtool builders share how they fund their projects, use AI in their work and adapt their tools for people building with agents.
* Justin Drake & Kev: [post-quantum transition](https://www.youtube.com/watch?v=rqJ5ir-8hAQ) Devcon 8 presentation, target for completing the post-quantum and post-AI transition brought forward a year to late 2028.  Updated [strawmap](https://strawmap.org).
* Post-quantum, post-AI (PQAI) series: [preparing Ethereum for a post-quantum, post-AI world](https://blog.ethereum.org/2026/11/23/pqai-0) & [Keccak-256 as the single hash function](https://blog.ethereum.org/2026/11/24/pqai-1) for post-quantum cryptography.
* Devcon 9: Lisbon, Portugal, October 12-14, 2027.

---

Support Dev Tools Guild members by donating to **[donate.devtoolsguild.eth](https://devtoolsguild.xyz/donate)** on mainnet, Arbitrum, Base and Optimism.  Donations of all sizes are greatly appreciated.
