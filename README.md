# SealedPost ✉️🔒 — What does the chain see about you?

**BNB Chain Privacy Hackathon · AnomaPay track "Onchain Privacy Made Easy" ($10,000)**
Deadline: 15 January 2027, 23:59 UTC · Submit on HackQuest

> Every public payment is a postcard. Anyone can read it — forever.
> SealedPost lets you live a freelancer's week twice in 3 minutes: once on a
> public chain, once sealed inside AnomaPay's shielded pool — and *feel* the
> difference instead of reading about cryptography.

## Why this fits the track

The track asks builders to *use AnomaPay to make onchain privacy easier to use
**or understand***, and explicitly welcomes technical, **LLM-assisted** and
non-code entries. SealedPost attacks the "understand" half, which is the real
adoption bottleneck: most users don't reject privacy, they just can't picture
what a public ledger exposes or what a shielded pool actually seals (and what
it doesn't).

## What you do in the app (single static page, no wallet, no funds)

1. **Live the same week two ways** — Mina, a freelance designer, gets paid by
   two clients, pays her editor, donates, gifts, pays rent. Side-by-side
   "explorer views" show the public postcard vs the sealed envelope, with a
   running *what a stranger now knows* leak meter.
2. **Privacy is a crowd** — drag the shielded-pool crowd from 3 to 3,000 and
   watch your gold dot get lost; guesser odds update live (1 ÷ crowd).
3. **The door is public** — a deposit/withdraw correlation checker: exact
   amounts, short waits and address reuse raise linkability risk; rounding,
   slicing, waiting and fresh addresses lower it.
4. **Prove one thing, reveal nothing else** — selective-disclosure proof
   generator: prove income to a landlord without exposing clients, balance or
   donations. Copyable receipt with checksum.
5. **60-second privacy audit** — 5-question quiz with explanations and a
   shareable score.

Plus plain-language glossary cards (shielded pool, mint→transfer→burn, Pay
Address/payment links, gas abstraction).

## Honest scope (what is real vs simulated)

- **Simulated:** the shielded pool, balances, proof checksum, correlation
  score. No funds move, no wallet connects, no fake transaction hashes.
- **Faithful to AnomaPay's documented model:** shielded pool on EVM chains
  (incl. BNB Smart Chain), public deposit/withdraw ramps with a sealed middle,
  payment links, gas paid in the spent asset, selective disclosure.
  Source: https://docs.anoma.net/anoma-pay-introduction
- **Not claimed:** Anoma App SDK integration. Production path: swap the
  simulated pool for the SDK on BNB Smart Chain, replace the demo checksum
  with viewing-key/ZK proofs, add a "paste a real tx → see its postcard" lens.

## Run it

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

No build step, no dependencies, mobile-friendly. Deploy free on GitHub Pages /
Vercel / Netlify by publishing this folder.

## Originality & AI-use disclosure

- SealedPost is an **original work** created for this hackathon. It does not
  copy existing entries (e.g. token-safety checkers, creator-payout tools or
  bill-splitting apps in the same track); the persona-week simulator, crowd
  visualizer, correlation checker and disclosure generator were designed and
  written for this submission. No third-party code or assets are included.
- **AI assistance disclosure:** this project was built with LLM assistance
  (Muse, with a Gemini second-opinion review of the concept), as expressly
  welcomed by the AnomaPay track ("LLM-assisted projects … are welcome").
  All content was reviewed and is submitted under the entrant's responsibility.
- Demo data only; not financial advice. "AnomaPay" and "BNB Chain" are used
  nominatively to describe the hackathon track; no affiliation is claimed.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML/CSS/JS, no dependencies) |
| `README.md` | This file |
| `VIDEO_PITCH.md` | 90-second video pitch script + shot list |
| `X_POST.md` | X (Twitter) post draft |
| `SUBMISSION.md` | HackQuest submission text + checklist |
