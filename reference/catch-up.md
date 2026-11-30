# Catch-up queue

Candidates that earlier runs missed because of a pipeline fault. `/weekly-report` reads this file in step 1, verifies each candidate like any other item, puts the ones that pass in the report's **Catch-up** section (at most 8, never the Top 3), and removes every candidate it processed. Rules are in `CLAUDE.md` rule 1.

A candidate is a lead, not a citation. The run must fetch every URL itself, date it by the usual rules (GitHub releases: `published_at` from the releases API) and write the summary from the page. Anything published before the run's `catchup_window` is dropped unprocessed.

Format: `- <date> · <title> · <url> · missed_because: <fault> · lead: <what to check>`

## Queued 2026-11-30

Carried over from 2026-11-23 (verified 2026-11-30 but cut by the cap of 8; re-fetch and re-date next run):
- 2026-11-19 · Rainbow v2.0.49 · https://github.com/rainbow-me/rainbow/releases/tag/v2.0.49 · missed_because: skipped as "minor" (2026-11-23) · lead: "Show Simulation Unavailable when the backend simulation fails in dapp request" (#7955). Also v2.0.47 (2026-11-03, https://github.com/rainbow-me/rainbow/releases/tag/v2.0.47): "Add Recover Lost Passkey to the sign-in gate" (#7869), #7870; a different flow, so possibly its own item (recovery)
- 2026-11-20 · MetaMask extension v13.58.0 · https://github.com/MetaMask/metamask-extension/releases/tag/v13.58.0 · missed_because: skipped as "minor" (2026-11-23) and v13.57.0 as "marginal" (2026-11-16) · lead: addresses in confirmations and Send keep their endings visible (#47726); v13.57.0 (2026-11-13) shows more of recipient addresses in Send (#47533)
- 2026-11-16 · Trezor: Data breach at shipping partner Skladon · https://trezor.io/blog/news/data-breach-at-trezor-shipping-partner-skladon · missed_because: Trezor blog loads without post listings (reference/sources.md, status partial), so the 2026-11-16 run (last window day) and the 2026-11-23 run (recheck day) missed it · lead: about 27,000 orders placed 9 Aug to 7 Nov 2026 exported; no backups, PINs or passphrases; physical-security warning; anonymous pickup in 18 European countries; retention reduction from 90 to 45 days is planned ("working to reduce"). Relevance borderline (threat); a related 2026-11-13 Trezor post "How to order a Trezor without sharing your personal information" describes anonymous pickup (find its URL)

New (in the 2026-11-24..30 window, could not be dated: api.github.com returned 403 for the whole 2026-11-30 run):
- 2026-11-26 (HTML page "26 Nov", no year) · MetaMask extension 13.59.0 · https://github.com/MetaMask/metamask-extension/releases · missed_because: GitHub releases API returned 403 on 2026-11-30, so published_at was unavailable · lead: Permit2 approval screens show token, amount, spender and expiration before confirmation; added protection no longer offered when simulation fails. Take the per-tag html_url
- 2026-11-27 (HTML page "27 Nov", no year) · Safe{Wallet} web-v1.107.0 · https://github.com/safe-global/safe-wallet-monorepo/releases · missed_because: GitHub releases API returned 403 on 2026-11-30 · lead: Workspace queue sign/execute/reject/replace actions, signer names in a tooltip, warning when the fee can't be covered. Also re-sweep the other watched repos for 2026-11-24..30 releases (Rainbow, Ledger Live, Trezor Suite, Coinbase Wallet SDK, MetaMask Mobile v8.21.1 to v8.21.3) since that sweep could not run

Processed 2026-11-30: Trezor Suite v26.11.2, Ledger Live Mobile 4.29.0 (+4.28.0), Safe web-v1.105.0, MetaMask Mobile v8.21.0, Ledger Solana Clear Signing, Trezor CryptoBilis update, Safe web-v1.106.0, MetaMask extension v13.56.0 (+v13.55.0) included; Trezor Suite v26.10.2@mobile dropped (verified, cut by the cap, and 2026-10-28 falls outside the next catch-up window).

Excluded on purpose: Rabby v0.94.13 to v0.94.17 (the releases API body is empty, so there are no notes to cite).
