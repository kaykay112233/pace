# Session notes

## What the chat was
A request to "analyze this chat and remember it" using the link
`https://claude.ai/code/cshk_01HzcoW4MA4yGRV2B7VjvMTw8xNFsuPP9jibfSDGkrzjNX`.
The text pasted back as that chat turned out to be this same session's own
transcript. It contains no project decisions, code, requirements or tasks for
the `pace` repo.

## What happened
- The `cshk_…` link is a private share link. Session tools reject it, since they need `session_…` or `cse_…` IDs.
- Fetching it returned HTTP 403 (login required).
- Attaching the user's Mac via Remote Control failed. The Mac ("Kaydens-MacBook-Air") listed folders "everything" and "claude-work", both marked `not_available` for cloud sessions with no reason given. The likely causes are an outdated Claude desktop app, or a folder path that isn't allowed.
- The user then pasted the transcript directly, which is what this file summarizes.

## Open items
- None for the `pace` codebase.
- Optional: if the Mac should be usable from cloud sessions, update the Claude desktop app, restart it, and re-add a plain folder (not home, not hidden) under Settings > Claude Code > Remote Control.

## Notes
- The session has no persistent memory store. This file is the only record, and it persists only if committed.

---

# Pasted chat: dropshipping product research (CJ / Meta Ad Library)

This is the chat the share link pointed to. It is about e-commerce product
research, not the `pace` code. The user runs a dropshipping business (EU/UK
markets, shipping to Malta, Germany, Sweden, Netherlands, Ireland, UK) and
reinvests all profit, so frozen payouts or ad-account bans are a serious risk.

## Working method (the user's "winning-product-research" process)
- Evaluate each product on: who is really advertising it and for how long (Meta Ad Library), competitor prices, supplier cost on CJ and AliExpress, the **3x rule** (selling price at least 3x landed cost), and a **22-point score**.
- Hard reject rule **G1**: anything that depends on someone else's brand, logo or IP.
- CJ "hot ads" stats (estimated orders, ad spend) are guesses. Real evidence is several sellers running the same ad for months.
- Work was done on the user's Mac via Chrome with the Claude extension (needed for Meta Ad Library and logged-in CJ). The Mac must be awake with Chrome open.
- Results are saved in the user's "winning-products" folder. A skill file (SKILL.md) records how CJ's sourcing form works.

## CJ sourcing requests submitted (all free, "Paid Sourcing ($27.99)" left unticked)
| # | ID | Request | Target |
|---|----|---------|--------|
| 1 | CJSPU961168445 | tuckr, exact product (option A) | $13 |
| 2 | CJSPU961168458 | tuckr, cheaper factory (option B, similar allowed) | $11 |
| 3 | CJSPU961168468 | Hard-bottom dog back-seat cover | $28 |
| 4 | CJSPU961168477 | Dog paw cleaner cup, S/M/L | $4 |
- 4 of 5 free requests used. CJ replies in about 1-3 days; quotes appear under My CJ > Sourcing.
- Each request asks for tiered pricing, MOQ, EU-warehouse stocking and fulfilment, shipping cost and time to the target countries, and sample cost.
- Note: the chat gives two different IDs for request 4 in places (the table says ...477; this is the value the summary used).

## Decision thresholds
- tuckr is viable again if a quote lands at about EUR 10-12 per unit including shipping.
- Dog seat cover needs about EUR 33 or less to be worth a test.

## Product verdict: wireless LED door-sill lights (BloomCar), REJECTED
- Demand is real. BloomCar has about 140 active ads (since May 2026) across several Facebook pages, selling since 2021 at $79.99 (2 doors) / $99.99 (4 doors).
- Fails G1: every product is sold with car-maker logos (trademark infringement). Risks: Meta ad-account bans, Shopify closure, frozen payouts for 90-180 days, EU customs seizure, legal claims.
- Supplier cost too high: sets cost EUR 58-84, margin only about 2-2.8x (under the 3x rule). Also fitment returns, fragile acrylic, battery/adhesive issues, EUR 80-100 is not an impulse price.
- Score 15/22 and auto-rejected. CJ estimates only 3-47 orders on $479-957 spend.
- Possible legal variant to check later: personalised text/initials or generic-pattern sills (no logos), but still ranked below the dog seat cover.
- Saved in the chat as led-door-sill-evaluation.md (lives on the user's Mac, not in this repo).

## Current ranking and next steps
1. Dog back-seat cover is the favourite: two brands advertising 12+ months, no IP issue, quote already requested.
2. tuckr: waiting on cheaper-factory quote.
3. Paw cleaner cup: waiting on quote.
- When CJ quotes arrive, compare them against the 3x rule.
- The user has more product links to analyse. CJ hot-ad links often open blank; screenshots (product name and stats) work better.
- Not legal advice; the assistant is not a lawyer.
