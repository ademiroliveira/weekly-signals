---
theme: Can the user tell what, and to whom, they are approving?
status: emerging
first_seen: 2026-10-07
last_seen: 2026-12-14
weeks: 6
---
**Thesis so far:** Wallets are closing the gap between what is signed and what is shown one flow at a time (permits, nested calls, multi-instruction transactions, new recipients), and the better ones refuse to show a partial readable view, falling back to an explicit warning instead.

## Evidence
- 2026-10-07 · 🟠 · Ethereum transaction assertions let the user sign a guaranteed outcome instead of raw calldata. (`2026-10-07-ethereum-transaction-assertions`)
- 2026-11-16 · 🟡 · Draft ERC-7730 update makes the display order of array fields in clear signing explicit (ERCs PR #2165). (`2026-11-16-erc-7730-array-iteration`)
- 2026-11-30 · 🔴 · Catch-up: Ledger Solana clear signing describes the whole transaction or "falls back to blind signing with a warning". https://www.ledger.com/blog-solana-clear-signing
- 2026-11-30 · 🔴 · Catch-up: MetaMask Mobile v8.21.0 shows Permit2 approval token, spender, amount and expiration; MetaMask extension v13.56.0 restores missing warnings for malicious nested transactions. https://github.com/MetaMask/metamask-mobile/releases/tag/v8.21.0
- 2026-11-30 · 🔴 · Catch-up: Trezor Suite v26.11.2 warns before sending to a never-used address; Safe web-v1.105.0 warns about look-alike addresses. https://github.com/trezor/trezor-suite/releases/tag/v26.11.2
- 2026-11-30 · 🔴 · Safe Pro address book makes recipient names a shared, admin-gated list. https://safe.global/blog/organize-your-team-s-contacts-with-the-safe-pro-address-book
- 2026-11-23 · 🟡 · Two preprints from one team find that what a wallet signs for an AI agent's stablecoin payment can allow transfers the buyer's mandate does not. https://arxiv.org/abs/2611.24989
- 2026-12-07 · 🟡 · Update: the same team's SoK finds only 4 of 29 fact classifications bound across six agent-commerce/wallet combinations, with the payee address unbound in all four that carry it. https://arxiv.org/abs/2612.03456
- 2026-12-14 · 🔴 · Passport Core firmware 2.4.0 shows each spending path of a registered miniscript wallet policy in plain language for review (Optech #435; on the radar because the only datable source is shared). https://bitcoinops.org/en/newsletters/2026/12/11/

## Counter-evidence
- Ledger's post itself says "Clear signing shows what the transaction asks for. It doesn't tell you what will happen when it runs."
- Several of the November fixes restore warnings that were missing, which shows how easily coverage regresses.

## Open question
Will a wallet show the user which parts of a request it could not describe, rather than choosing between a full readable view and a blanket blind-signing warning?
