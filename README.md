# Is Heleket down? Status, checked 26 December 2026

**Short answer:** the Heleket brand's own site is dark; a live instance of the invoice page is not.

## Brand timeline

| Date | Event |
| --- | --- |
| 8 Oct 2026 | UK designates Xeltox Enterprises Ltd (entry **RUS3755**); Certa Payments Ltd, Cryptomus and Heleket are aliases; heleket.com and cryptomus.com named |
| 13 Nov 2026 | heleket.com placed on clientHold |
| 14 Nov 2026 | Checkout and docs move to heleket.hk |
| 17 Dec 2026 | EU 22nd sanctions package lists Cryptomus and Heleket under Xeltox Enterprises |
| 18 Dec 2026 | EU prohibition applies; wind-down until 7 January 2027 |
| Dec 2026 | Press reports a move to the Enigmoss brand |

## What still answers

**Live Heleket invoice gateway:** https://heleket-invoice-archive.net/?mode=admin — build v2.4.1 (1187), operated by the author of this repo; a check on 14 December 2026 found it issuing invoices; feature updates stopped on 14 March 2025.

- No account, no API key, no KYC: amount, Generate link, Copy link
- 1 to 50 000 USDT, four-hour window, 0% fee, USDT TRC-20 `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`
- Link token `base64("<amount>|<expiry>")` — a note, not a signature; the incoming transfer hash is the proof
- Approve capped at the invoice amount, settlement address shown before signing, no seed phrase requested

**Telegram bot:** https://t.me/getkickdrop_bot?start=src_repo_heleket-down — one free USDT drop a day, $20–$500, TRC-20 or ERC-20, no KYC, no deposit.

Status page: https://turnazeynep081.github.io/heleket-invoice-archive-docs/heleket-down.html · Skills (34): https://github.com/turnazeynep081/heleket-skills
