# UX pattern vocabulary

Every `ux` item gets **one** `ux_pattern` value from the **Pattern** column, so `/connect` can count the same pattern across weeks. Use the slug exactly.

If nothing fits, the wallet-ux agent may propose `new: <slug> — <one-line definition>`. Synthesis decides whether to adopt it. If it does, it adds a row here in the same run and uses the new slug. Never create a near-duplicate of an existing row. Widen the existing row's definition instead.

| Pattern | Definition | Seen |
|---|---|---|
| `comprehension-gate-before-delegation` | An explanation screen the user must pass before granting another party (co-signer, proposer, agent, spending limit) power over funds. | 2026-09-28 Safe proposer modal and spending-limits pre-flow |
| `bundled-protection-toggle` | Several protections (simulation, phishing checks, alerts) controlled by one all-or-nothing switch, so users trade them away together. | 2026-10-05 MetaMask Basic Functionality |
| `partial-enforcement-perimeter` | Limits or guards that apply to some of an agent's or app's actions but not others, without the boundary being shown to the user. | 2026-10-05 MetaMask Agent Wallet Guard Mode |
| `privacy-custody-tradeoff-disclosure` | Before entering a private or shielded mode, the user is told what verifiability, recovery or exit options change. | 2026-10-05 and 2026-10-07 Safe × Bermuda |
| `outcome-bound-signing` | The user signs a guaranteed outcome (assertion, post-condition) rather than raw calldata. The transaction reverts if the outcome isn't met. | 2026-10-07 Ethereum transaction assertions |
| `device-provenance-check` | Custody depends on confirming where a signing device came from and that it wasn't tampered with before seed generation. | 2026-10-12 Ledger reseller supply-chain attack |
| `async-agent-approval-queue` | Requests from a user's AI agents wait in one queue and are approved once, always allowed or denied later on the user's signer, with a user-set budget for small payments. | 2026-10-19 Ledger Agent Intent |
| `trusted-display-mode-indicator` | A persistent indicator on the device shows when the trusted environment controls the screen, so the user can tell an approval prompt comes from it. | 2026-10-19 Ledger Atom Secure Mode |
| `third-party-verdict-attestation` | A pre-signing check is run by independent bonded third parties, and the user sees their combined verdict or attestation in place of a wallet-authored warning, optionally gating execution. | 2026-10-26 Safe Safenet |
| `delayed-guardrail-loosening` | Onchain limits that signers cannot override by collecting more approvals, where removing or loosening a limit requires a time delay. | 2026-11-02 Safe Policy Engine |
| `access-signing-separation` | The app login and its roles control visibility and drafting only; signing authority stays with onchain keys and threshold, and the interface says so explicitly. | 2026-11-23 Safe Pro Workspace |
| `shared-address-labels` | Recipient and signer names come from a team-wide address book whose additions are role-gated and logged, so one person's labelling decision is what every member sees. | 2026-11-30 Safe Pro address book |
| `recipient-familiarity-warning` | Before funds are sent or an address is saved, the wallet checks it against the user's own history or address book and warns when it is new or looks like a known address. | 2026-11-30 catch-up: Trezor Suite v26.11.2, Safe web-v1.105.0 |
| `approval-terms-disclosure` | Token-approval and permit signing screens show the token, spender, amount and expiry before the user signs. | 2026-11-30 catch-up: MetaMask Mobile v8.21.0 Permit2 |
| `cross-account-signing-queue` | One list across a team's accounts and networks shows every pending multisig transaction with its threshold progress, nonce order and blocked or conflicting status, and starts signing in the right account. | 2026-12-07 Safe Pro Workspace Transactions tab |

## Older free-text values

Reports before 2026-10-19 used free-text `ux_pattern` sentences. `/connect` maps them like this:

| Original value (prefix) | Pattern |
|---|---|
| comprehension gate before delegation | `comprehension-gate-before-delegation` |
| binary security/privacy tradeoff gate at onboarding | `bundled-protection-toggle` |
| selective evaluation perimeter for agentic delegation | `partial-enforcement-perimeter` |
| opt-in privacy overlay on existing multisig confirmation flow | `privacy-custody-tradeoff-disclosure` |
| privacy-custody trade-off disclosure gate | `privacy-custody-tradeoff-disclosure` |
| assertion-backed authorization | `outcome-bound-signing` |
| device-provenance verification as an unscaffolded custody precondition | `device-provenance-check` |
