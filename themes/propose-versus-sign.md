---
theme: Who may propose, and who may sign?
status: active
first_seen: 2026-09-28
last_seen: 2026-12-07
weeks: 4
---
**Thesis so far:** Team custody products are pulling apart three layers that used to blur together (logging in, proposing a transaction, signing it), and the products that say plainly which layer grants custody give users fewer ways to mistake access for authority.

## Evidence
- 2026-09-28 · 🟠 · Safe{Wallet} web-v1.101.0 adds proposer-role education before delegation. https://github.com/safe-global/safe-wallet-monorepo/releases/tag/web-v1.101.0
- 2026-11-23 · 🔴 · Safe Pro Workspace: "No Workspace role grants signing or execution authority over a Safe." https://safe.global/blog/authentication-is-not-authorization-how-safe-pro-separates-access-from-signing
- 2026-11-23 · 🔴 · Safe's new queue service rejects unsigned proposals and drops a removed owner's pending signatures and delegations. https://safe.global/blog/new-queue-service-multichain-by-default
- 2026-11-30 · 🔴 · Safe agent skills register an AI agent as a delegate that "can propose transactions and nothing more", expiring after seven days by default, with its proposals labelled in the queue. https://safe.global/blog/your-AI-agent-can-now-work-with-your-safe
- 2026-12-07 · 🔴 · Safe Pro's Workspace Transactions tab lists every pending transaction across a team's Safes with threshold progress, "Blocked by" and "Conflicting" labels, and Sign/Execute buttons; "Permissions are the same as in the Safe's own queue." https://safe.global/blog/pending-multisig-transactions

## Counter-evidence
- Safe says wallet sign-in to the Workspace "doesn't have 2FA yet", so the access layer is still weaker than the signing layer it sits on.
- All evidence so far comes from one product family.

- The new list starts signing from a summary row, outside the one Safe's context where the signer previously reviewed the transaction.

## Open question
Does another multisig or team-custody product adopt the same separation, and does any of them show it in the signing interface rather than in a blog post?
