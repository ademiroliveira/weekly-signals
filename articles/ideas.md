# Article ideas

Maintained by `/angle`. Newest first.

## 2026-12-07 — weekly

### The old seed is about to become the most important thing in the post-quantum migration
- **Theme:** `themes/pq-migration-existing-backup.md`
- **Thesis:** Post-quantum migration will be experienced by self-custody users as a one-time ceremony anchored on the backup they already hold, so wallets should design that ceremony now instead of treating it as a future protocol upgrade.
- **Why now:** Bitcoin developers set a January 2027 target for draft proposals including a new output type, a draft ERC lets accounts commit a recovery key before a break, and Ledger says the new algorithms will arrive by OS update.
- **Evidence:** 2026-11-16 · Draft ERC-8499 derives hash-based keys from an existing BIP-39 phrase · https://github.com/ethereum/ERCs/pull/2172 ; 2026-11-30 · Ethereum Foundation PQAI #0 expects wallets to give users a straightforward way to move to hash-based signatures · https://blog.ethereum.org/2026/11/23/pqai-0 ; 2026-12-07 · Nine Bitcoin developers plan post-quantum proposals by end of January 2027 · https://bitcoinops.org/en/newsletters/2026/12/04/ ; 2026-12-07 · Draft ERC Post-Quantum Recovery Registry · https://github.com/ethereum/ERCs/pull/2313
- **The design move:** treat "move to post-quantum keys" as a guided, verifiable ceremony tied to the existing backup, and tell the user plainly what links the new keys to the old phrase.
- **Counterpoint:** the Bitcoin signers say they know of no concrete attack and Ledger says users need not move funds today; designing the ceremony early may create alarm before any protocol path is fixed.
- **Format:** essay · ~1,200 words
- **Fit:** Refined · talk
- **Readiness:** needs 2–3 more weeks of signal (no UX/interaction signal yet)

## 2026-09-28 — seeded from the first archived week

### Comprehension before configuration: how delegation should feel
- **Thesis:** Delegating custody (to a co-signer, a proposer or an agent) should always be explained before it's configured. Otherwise the form itself becomes the explanation, and users learn scope by filling in fields.
- **Why now:** Safe shipped two separate comprehension gates at delegation points in a single release.
- **Evidence:** 2026-09-28 · Safe{Wallet} web-v1.101.0 · https://github.com/safe-global/safe-wallet-monorepo/releases/tag/web-v1.101.0 (needs 2+ more signals)
- **The design move:** explanation-first, configuration-second, at every point where trust is delegated.
- **Counterpoint:** added friction; expert users skip the explanation anyway.
- **Fit:** Refined (craft) · LinkedIn
- **Readiness:** needs 2–3 more weeks of signal

### Your spending limit is a UX promise the cryptography doesn't keep (updated 2026-12-07)
- **Theme:** `themes/what-the-signer-shows.md`
- **Thesis:** When an agent wallet shows a spending limit, the interface is promising something that app-layer policy can't guarantee. Designers need to know which layer enforces what they display.
- **Why now:** BTS (IACR 2026/2176) formally proves app-layer budget checks can be bypassed; agent payments are growing fast.
- **Evidence:** 2026-09-28 · Budgeted Threshold Signatures · https://eprint.iacr.org/2026/2176 ; 2026-09-28 · Safe spending limits pre-flow (UX side) · https://github.com/safe-global/safe-wallet-monorepo/releases/tag/web-v1.101.0 ; 2026-11-23 · Two preprints find what a wallet signs for an agent's payment can allow transfers the buyer's mandate does not · https://arxiv.org/abs/2611.24989 ; 2026-12-07 · Update: SoK finds 4 of 29 fact classifications bound, payee address unbound in all four combinations that carry it · https://arxiv.org/abs/2612.03456
- **The design move:** show enforcement level honestly in the UI ("enforced by your keys" vs "enforced by the app").
- **Counterpoint:** users don't care about layers; they care whether it works. Too much detail creates anxiety.
- **Fit:** Refined · talk
- **Readiness:** ready (4 signals from 3 reports, including the Safe spending-limits UX signal); all academic evidence is 🟡 early research
