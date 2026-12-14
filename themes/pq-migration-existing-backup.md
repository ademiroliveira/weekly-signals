---
theme: What happens to the backup a user already holds when keys move to post-quantum signatures?
status: active
first_seen: 2026-09-28
last_seen: 2026-12-14
weeks: 7
---
**Thesis so far:** Post-quantum migration proposals keep treating the seed a user already holds as the thing that carries over, but stateful hash-based signatures now make a restored backup potentially insufficient on its own, while custodians are already moving client coins without waiting for users.

## Evidence
- 2026-09-28 · 🟠 · Draft EIP PR #12383: Quantum Freeze and Account Recovery — proposes freezing and recovering quantum-exposed accounts. https://github.com/ethereum/EIPs/pull/12383
- 2026-11-09 · 🟡 · QSAVE: five draft BIPs for post-quantum migration that do not burn coins (Optech #430). https://bitcoinops.org/en/newsletters/2026/11/06/
- 2026-11-16 · 🟡 · Draft ERC-8499 derives hash-based SLH-DSA keys from an existing BIP-39 phrase. https://github.com/ethereum/ERCs/pull/2172
- 2026-11-23 · 🟡 · arXiv preprint makes a zero-knowledge proof of the BIP-39 seed the credential that corrects an enrollment or recovers a frozen Ethereum account after ECDSA retires. https://arxiv.org/abs/2611.25663
- 2026-11-23 · 🟡 · Blockstream proposes switch commitments for Liquid: "Users have nothing to do today, and no coins get burned." https://blog.blockstream.com/switch-commitments-a-quantum-remedy-for-ct
- 2026-11-30 · 🟡 · Ethereum Foundation PQAI #0 advocates hash-based signatures to replace elliptic curves and expects "Wallets give users a straightforward way to move to hash-based signatures". https://blog.ethereum.org/2026/11/23/pqai-0
- 2026-11-30 · 🟡 · Benchmark models 79–229% larger ledgers with Falcon-512 and flags Bitcoin and Solana size limits, a cost that shapes which post-quantum keys wallets can offer. https://arxiv.org/abs/2611.34229
- 2026-12-07 · 🟡 · Nine Bitcoin developers make post-quantum signatures their "top priority" and intend to draft proposals, including "at least one new output type", by the end of January 2027 (Optech #434). https://bitcoinops.org/en/newsletters/2026/12/04/
- 2026-12-07 · 🟡 · Draft ERC Post-Quantum Recovery Registry lets an account commit a post-quantum key ahead of time that "a later break of the key cannot replace, append to or revoke", after EIP-8425 removed pre-freeze recovery commitments. https://github.com/ethereum/ERCs/pull/2313
- 2026-12-07 · 🟡 · Ledger says post-quantum algorithms will reach its devices by OS update, with current secure elements lacking a post-quantum accelerator. https://www.ledger.com/blog-preparing-post-quantum-cryptography
- 2026-12-07 · 🟡 · Preprint argues custodians can migrate all client assets together, while public blockchains depend on millions of individual users. https://arxiv.org/abs/2612.02245
- 2026-12-14 · 🔴 · Galaxy: five entities moved at least 604,431 BTC out of reused addresses after the December 2 NSA alert; Chainalysis counts more than $30 billion moved. Custodial users' keys move on the custodian's schedule. https://www.galaxy.com/insights/research/bitcoin-post-quantum-address-migration
- 2026-12-14 · 🟡 · Update: ten Bitcoin developers' output-type design says wallets "must provide a SHRINCS spending path"; Optech reports Ava Chow's doubt that a wallet restored from backup could safely use SHRINCS's stateful signatures (Optech #435). https://bitcoinops.org/en/newsletters/2026/12/11/
- 2026-12-14 · 🟡 · Draft ERC-8553 chained one-time keys: a restored signer must fail closed when it cannot establish its key index is unused. https://github.com/ethereum/ERCs/pull/2347
- 2026-12-14 · 🟡 · Update: EF PQAI #2 favours a Hegotá mainnet release in Q1 2027 and freezes leanSPHINCS and leanXMSS parameters so wallets can start building. https://blog.ethereum.org/2026/12/08/pqai-2

## Counter-evidence
- A commit in the ERC-8499 PR notes that "a shared phrase is only as safe as the weakest wallet that held it", so reusing the phrase also carries over any past exposure of it.
- Side-channel papers on post-quantum schemes (2026-10-19 SQIsign and VOLE-in-the-Head; 2026-11-16 HIT on ML-KEM/ML-DSA) show the new keys bring their own device-level risks. https://eprint.iacr.org/2026/2865

- Ledger tells users they need not move funds or replace devices today, and the Bitcoin statement says its signers know of no concrete attack, so the pressure on the existing backup is still prospective.
- Custodians moved coins on their own schedules this week, so for custodial users the existing backup question does not arise; it is a self-custody problem.

## Open question
Will a wallet ship post-quantum keys derived from the existing phrase, and what will it tell the user about that link?
Will a wallet design say what happens when a stateful post-quantum key is restored from a seed (block, warn, or reconstruct the index)?
