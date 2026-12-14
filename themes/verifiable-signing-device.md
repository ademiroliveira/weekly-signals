---
theme: What can a user verify about the device that signs for them?
status: active
first_seen: 2026-10-12
last_seen: 2026-12-14
weeks: 6
---
**Thesis so far:** Trust in a signing device has rested on the vendor's supply chain and firmware; two vendors' randomness failures (COLDCARD seeds, Ledger Taproot nonces) now show that when that trust breaks, the fix protects only what comes after and the user must migrate, which makes host-checkable signing behaviour (anti-exfil) more than a nice-to-have.

## Evidence
- 2026-10-12 · 🟠 · Ledger reseller supply-chain attack surfaces device provenance as a custody precondition. https://unchainedcrypto.com/ledger-users-reportedly-drained-of-over-86-million-across-several-blockchains/
- 2026-10-19 · 🟠 · Update: Ledger responds to a hardware implant attack on devices returned through resellers. https://www.ledger.com/blog-response-hardware-implant-attack
- 2026-11-16 · 🟡 · Draft anti-exfil signing BIPs would have the host contribute to the nonce so a compromised device cannot leak its seed (Optech #431). https://bitcoinops.org/en/newsletters/2026/11/13/
- 2026-11-16 · 🟡 · arXiv paper questions the assumption behind RFC 6979 deterministic nonces; 28 of 31 audited secp256k1 implementations sign without added entropy. https://arxiv.org/abs/2611.18449
- 2026-11-23 · 🟠 · Independent Keylabs review confirms COLDCARD's fix for seed generation that used MicroPython's Yasmarang software generator instead of the hardware RNG; seeds already generated on affected firmware are not repaired. https://coldcard.com/security/status
- 2026-11-30 · 🟠 · Update: COLDCARD postmortem: seeds came from a software generator for five years, 242 accounts behind loss tickets, compensation "Open; no decision"; users can check a seed with View TRNG Words and a public script. https://blog.coinkite.com/reports/coldcard-seed-generation-incident-postmortem-2026-11-23.pdf
- 2026-11-30 · 🟠 · Catch-up: Trezor confirms implants in three Safe 5s bought from CryptoBilis, working "the same way as the implants found in Ledger devices"; firmware can't protect a backup captured before the update. https://trezor.io/blog/news/our-cryptobilis-investigation-what-we-found-and-what-weve-changed/
- 2026-11-30 · 🔴 · Catch-up: Trezor Suite v26.11.2 adds packaging tamper checks at setup, and Ledger Live Mobile 4.29.0 stops device checks and the OS update from being skipped by closing a sheet. https://github.com/trezor/trezor-suite/releases/tag/v26.11.2
- 2026-12-14 · 🟠 · Ledger tells users who sent from a Taproot account with a Bitcoin app older than 2.6.0 that the whole account may be at risk, and to update and then move funds, preferably to a new recovery phrase; Coinkite reports 2.6.0 replaced a hardware-RNG Taproot nonce with BIP340's synthetic construction. https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot
- 2026-12-14 · 🟡 · Ten-billion-signature study recovers 410,566 private keys from weak nonces, 678 Bitcoin Taproot keys holding about 98% of the funds; the paper names no wallet maker. https://arxiv.org/abs/2612.18307
- 2026-12-14 · 🟡 · LLM agents driving fault-injection hardware recover the master key of eight cipher implementations for a few dollars each (generic implementations, not wallets). https://arxiv.org/abs/2612.16737

## Counter-evidence
- The anti-exfil cryptography "had not received any audit", per Optech #431.
- The Keylabs report lists Coinkite as its client and is hosted only by Coinkite, so the review that restores trust is itself commissioned by the vendor.
- Ledger says the 24-word phrase and non-Taproot accounts are not affected, and the weak-nonce study ties none of its keys to a device maker, so the scope of signer-randomness failures in the archive is still narrow.

## Open question
Will a hardware signer and a coordinator ship anti-exfil together, and how would the user see that the check ran? Will any signer let users check the entropy behind a seed it already generated? (COLDCARD now offers View TRNG Words and a public script, but only after the fact.)
