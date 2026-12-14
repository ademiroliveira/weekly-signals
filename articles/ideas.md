# Article ideas

Maintained by `/angle`. Newest first.

## 2026-12-14 — weekly

### When the signer's randomness fails, the patch is a migration the user has to run
- **Theme:** `themes/verifiable-signing-device.md`
- **Thesis:** A firmware fix to a signing device's randomness protects only what comes after it, so the real product of a randomness incident is a migration flow (check, move, re-seed), and wallets should design that flow before they need it rather than publish it as a support article.
- **Why now:** Ledger's Taproot notice tells affected users to update, then move funds, preferably to a new recovery phrase, and says the next address in the same account "is not enough", three reports after COLDCARD's seed-generation fix left already-generated seeds unrepaired.
- **Evidence:** 2026-11-23 · Keylabs review confirms COLDCARD's RNG fix; seeds already generated are not repaired · https://coldcard.com/security/status ; 2026-11-30 · Update: COLDCARD postmortem, users can check a seed with View TRNG Words and a public script · https://blog.coinkite.com/reports/coldcard-seed-generation-incident-postmortem-2026-11-23.pdf ; 2026-12-14 · Ledger Taproot notice: update the Bitcoin app to 2.6.0, then move funds · https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot ; 2026-11-30 · Ledger Live Mobile 4.29.0 stops device checks and the OS update from being skipped by closing a sheet (UX) · https://github.com/LedgerHQ/ledger-live/releases/tag/live-mobile%404.29.0
- **The design move:** treat "am I affected, and what do I move where" as an in-app, device-verified flow with an explicit order of steps (update first, then move), not as a support page the user has to find.
- **Counterpoint:** incident flows are rare and vendor-specific; building them in advance may signal fragility, and Ledger's notice already gives a clear step order.
- **Format:** essay · ~1,000 words
- **Fit:** Refined · LinkedIn
- **Readiness:** needs 2–3 more weeks of signal (the UX evidence is about setup checks, not post-incident migration)

## 2026-12-07 — weekly

### The old seed is about to become the most important thing in the post-quantum migration (updated 2026-12-14)
- **Theme:** `themes/pq-migration-existing-backup.md`
- **Thesis:** Post-quantum migration will be experienced by self-custody users as a one-time ceremony anchored on the backup they already hold, so wallets should design that ceremony now instead of treating it as a future protocol upgrade.
- **Why now:** Bitcoin developers set a January 2027 target for draft proposals including a new output type, a draft ERC lets accounts commit a recovery key before a break, and Ledger says the new algorithms will arrive by OS update.
- **Evidence:** 2026-11-16 · Draft ERC-8499 derives hash-based keys from an existing BIP-39 phrase · https://github.com/ethereum/ERCs/pull/2172 ; 2026-11-30 · Ethereum Foundation PQAI #0 expects wallets to give users a straightforward way to move to hash-based signatures · https://blog.ethereum.org/2026/11/23/pqai-0 ; 2026-12-07 · Nine Bitcoin developers plan post-quantum proposals by end of January 2027 · https://bitcoinops.org/en/newsletters/2026/12/04/ ; 2026-12-07 · Draft ERC Post-Quantum Recovery Registry · https://github.com/ethereum/ERCs/pull/2313 ; 2026-12-14 · Update: ten Bitcoin developers' output-type design; Optech reports doubt that stateful SHRINCS signing survives a restore from backup · https://bitcoinops.org/en/newsletters/2026/12/11/ ; 2026-12-14 · Draft ERC-8553: a restored signer must fail closed when it cannot establish its key index is unused · https://github.com/ethereum/ERCs/pull/2347
- **The design move:** treat "move to post-quantum keys" as a guided, verifiable ceremony tied to the existing backup, and tell the user plainly what links the new keys to the old phrase.
- **Counterpoint:** the Bitcoin signers say they know of no concrete attack and Ledger says users need not move funds today; designing the ceremony early may create alarm before any protocol path is fixed.
- **Format:** essay · ~1,200 words
- **Fit:** Refined · talk
- **Readiness:** needs 2–3 more weeks of signal (no UX/interaction signal yet; the 2026-12-14 evidence complicates the thesis, since stateful keys may make the old backup insufficient on its own)

## 2026-09-28 — seeded from the first archived week

### Comprehension before configuration: how delegation should feel
- **Thesis:** Delegating custody (to a co-signer, a proposer or an agent) should always be explained before it's configured. Otherwise the form itself becomes the explanation, and users learn scope by filling in fields.
- **Why now:** Safe shipped two separate comprehension gates at delegation points in a single release.
- **Evidence:** 2026-09-28 · Safe{Wallet} web-v1.101.0 · https://github.com/safe-global/safe-wallet-monorepo/releases/tag/web-v1.101.0 (needs 2+ more signals)
- **The design move:** explanation-first, configuration-second, at every point where trust is delegated.
- **Counterpoint:** added friction; expert users skip the explanation anyway.
- **Fit:** Refined (craft) · LinkedIn
- **Readiness:** needs 2–3 more weeks of signal

### Your spending limit is a UX promise the cryptography doesn't keep (updated 2026-12-14)
- **Theme:** `themes/what-the-signer-shows.md`
- **Thesis:** When an agent wallet shows a spending limit, the interface is promising something that app-layer policy can't guarantee. Designers need to know which layer enforces what they display.
- **Why now:** BTS (IACR 2026/2176) formally proves app-layer budget checks can be bypassed; agent payments are growing fast.
- **Evidence:** 2026-09-28 · Budgeted Threshold Signatures · https://eprint.iacr.org/2026/2176 ; 2026-09-28 · Safe spending limits pre-flow (UX side) · https://github.com/safe-global/safe-wallet-monorepo/releases/tag/web-v1.101.0 ; 2026-11-23 · Two preprints find what a wallet signs for an agent's payment can allow transfers the buyer's mandate does not · https://arxiv.org/abs/2611.24989 ; 2026-12-07 · Update: SoK finds 4 of 29 fact classifications bound, payee address unbound in all four combinations that carry it · https://arxiv.org/abs/2612.03456 ; 2026-12-14 · x402 payment checks can pass while refunds and unused balances fail to reach the buyer ("its guarantees end at settlement") · https://arxiv.org/abs/2612.17937
- **The design move:** show enforcement level honestly in the UI ("enforced by your keys" vs "enforced by the app").
- **Counterpoint:** users don't care about layers; they care whether it works. Too much detail creates anxiety.
- **Fit:** Refined · talk
- **Readiness:** ready (5 signals from 4 reports, including the Safe spending-limits UX signal); all academic evidence is 🟡 early research
