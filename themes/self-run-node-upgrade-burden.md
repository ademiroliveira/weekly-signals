---
theme: Who carries the burden of keeping self-run custody safe?
status: active
first_seen: 2026-10-05
last_seen: 2026-12-14
weeks: 10
---
**Thesis so far:** Running your own node means the operator, not a vendor, has to notice and apply each security fix, and ten reports across the archive carried a node or server release the operator had to apply; the burden now extends to privacy, since the node a user runs can itself reveal which addresses it tracks.

## Evidence
- 2026-10-05 · 🟠 · Eclair Lightning Node Dual DoS Disclosure (fixed in v0.14.0) — two denial-of-service bugs reported in Optech #425. https://bitcoinops.org/en/newsletters/2026/10/02/
- 2026-10-12 · 🟠 · Core Lightning 26.06.9 and LDK security releases (Optech #426). https://bitcoinops.org/en/newsletters/2026/10/09/
- 2026-10-19 · 🟠 · Eclair Fixes Two Memory-Exhaustion DoS Bugs in v0.14.1 (Optech #427) — the newsletter says users on older versions should upgrade. https://bitcoinops.org/en/newsletters/2026/10/16/
- 2026-10-26 · 🔴 · Eclair 0.14.4 and 0.14.5 Are Security Releases (Optech #428) — fund-theft flaws fixed, project strongly recommends upgrading. https://bitcoinops.org/en/newsletters/2026/10/23/
- 2026-11-02 · 🔴 · Eclair 0.14.6 security release and Bitcoin Core backport policy (Optech #429). https://bitcoinops.org/en/newsletters/2026/10/30/
- 2026-11-09 · 🟠 · Core Lightning 26.06.10 security release; LND MPTCP mitigation that leaves the fix to the host kernel; BTCPay Server 2.4.7 (Optech #430). https://bitcoinops.org/en/newsletters/2026/11/06/
- 2026-11-16 · 🔴 · LDK v0.2.8 and v0.1.14 security releases fix several funds-loss vulnerabilities for nodes with untrusted counterparties (also in Optech #431). https://github.com/lightningdevkit/rust-lightning/releases/tag/v0.2.8
- 2026-11-30 · 🟠 · Core Lightning discloses a peer-triggered crash (on every restart in 25.05 and later) fixed in 26.06.8; LDK and LND merge penalty-transaction fixes (Optech #433). https://bitcoinops.org/en/newsletters/2026/11/27/
- 2026-12-07 · 🔴 · Eclair 0.14.7 and 0.14.8 security releases fix splicing bugs a malicious peer could exploit; LDK #5741 merges a fund-loss fix for restarts with a stale ChannelManager (Optech #434). https://bitcoinops.org/en/newsletters/2026/12/04/
- 2026-12-07 · 🟡 · A Bitcoin Core wallet-rebroadcast attack links a tracked address to the node's IP; the fixes are open PRs and the only switch, `-walletbroadcast=0`, also disables initial broadcast (Optech #434). https://bitcoinops.org/en/newsletters/2026/12/04/
- 2026-12-14 · 🔴 · Update: LDK v0.2.9 and Eclair v0.14.9 security releases fix bugs that could let a malicious channel peer steal funds (Optech #435). https://bitcoinops.org/en/newsletters/2026/12/11/

## Counter-evidence
- Optech #427 says mobile wallets using an Eclair LSP, such as Phoenix, are unaffected, so the burden falls only on people who run the node themselves.

## Open question
Does any wallet or node product show the operator that a security release exists and what it protects? No UX signal in the archive covers this yet.
