# Merge decisions — 4 nodes → 4 lo-fi variations

Brief: sell AI photos to a designer who has been burned by AI stock. Every variation
answers **why a sceptic should trust this catalogue**, not a layout question.

Sources read from pixels: `inspiration/mobbin/{ebay,opensea,epidemic-sound,vestiaire}.png`
(all 1179×2676 = 393×892pt @3x, iOS).

---

## 1. eBay — auditable proof

**Mechanic observed:** the filter row carries `Filter · Sort · Sold Items · Price`. `Sold Items`
is the only control on any of the four screens that lets the buyer *check* a claim instead of
believing a badge. Per-tile proof is dense and factual: `Pre-Owned`, `Open Box`, `13 in · 256 GB`,
`0 bids · 6d 1h`, `13 watchers`, `Located in United States`, `+$14.49 delivery`, `5 stars (2)`,
`4,300,000+ results`.

**Proof quotes:** `Sold Items`, `4,300,000+ results`, `Pre-Owned`, `0 bids · 6d 1h`, `13 watchers`,
`Located in United States`.

**Trust placement:** filters in a row under search header; the rest **on every tile**.

**Fails to prove:** no seller username, no feedback score, no return policy, no Money Back
Guarantee badge, no authenticity guarantee, no photo count. Auditable *availability*, not
auditable *quality*.

**Contributes:** `Sold Items`-style filter — a way to audit rather than accept. Plus raw
inventory scale (`4,300,000+ results`) as a substitute for curation.

---

## 2. OpenSea — provenance as the whole story

**Mechanic observed:** blue verified checks beside `Parallel Alpha` and `Common Ground W…`, plus
`Edition of 60,000`. Provenance, not popularity, is the pitch.

**Proof quotes:** `Edition of 60,000`, `Parallel Alpha` (verified check), `0.0007 ETH`, `24`.

**Trust placement:** verification badge sits **on the tile**, directly beside the number.

**Fails to prove:** and it makes things worse — the same tiles carry `24`, `0`, `0`, `0`.
A verification check next to a zero implies an endorsement the numbers contradict. Also missing:
creator identity, transaction history, buyer protection, rarity rank, reviews.

**Contributes:** the badge-plus-number adjacency — and the warning. **Never put a trust badge
next to a counter that contradicts it.**

---

## 3. Epidemic Sound — the licence product with no licence info

**Mechanic observed:** the closest analogue in the set to a licence-clearance catalogue, and its
home screen's only trust text is `Handpicked by our music experts`, twice, as section subtitles.

**Proof quotes:** `Handpicked by our music experts`.

**Trust placement:** section subtitle only — **never on a tile**, never near a price.

**Fails to prove:** everything that matters for licensing — no rights, no ownership, no artist, no
term, no usage limits, no price, no refund policy. **No search field on home at all.**

**Contributes:** the anti-pattern to fix. If a licensed media catalogue can ship a home screen with
zero licence information and zero search, the gap is the entire opportunity. Trust text in a
subtitle never reaches the item.

---

## 4. Vestiaire Collective — the repeatable trap

**Mechanic observed:** trust pushed into banners. Top banner: `No Selling Fees: Earn more on your
first 3 listings for a limited time.` Hero: `Up to $250 Off First 3 Orders`, `Use first code NEW10`.

**Proof quotes:** `No Selling Fees…`, `Up to $250 Off First 3 Orders`, `Use first code NEW10`.

**Trust placement:** header banner + hero block. **Grid tiles carry no proof at all.**

**Fails to prove:** no seller identity, no ratings, no condition grade, no authentication badge,
no return policy, no buyer protection, no prices, no shipping. `CHRISTIAN DIOR` is legible only
because it is printed on the product photo — the app itself never vouches for authenticity.

**Contributes:** the trap to avoid, named so it is checkable — **trust that never reaches the
item**. Vestiaire, Epidemic Sound and Fiverr all *are* the category and all three push the trust
argument into a banner while the grid stays proof-free.

---

## Merged decision list

| Decision | Source | Why |
|---|---|---|
| A filter that lets the buyer **audit** the claim | eBay `Sold Items` | only mechanic of the four that lets a sceptic check instead of accept |
| Proof **on every tile**, not in a banner | eBay, Faire | banner trust never reaches the item (Vestiaire) |
| Badge must sit beside a **number that agrees with it** | OpenSea + | a check beside `0` reads as a lie |
| Every tile must state **rights + term**, not just aesthetics | Epidemic Sound − | the licence product ships no licence info |
| **Search present on home** | Epidemic Sound − | its absence is a named failure |
| Inventory scale vs curation, as two different bets | eBay `4,300,000+ results` vs Faire handpicked sets | they are opposite trust arguments, worth separating |
| **Risk reversal kept, but demoted** | Vestiaire | free-first-image / credits is a valid mechanic, just not as a banner |

**The line none of the four crosses:** none shows the artifact **doing the buyer's job** — the
image in situ in a website, deck or app. All four prove the transaction. 0 of 4 prove the artifact.
Every variation below that can carry an in-situ slot should carry one.

---

## The four variations — one bet each

| | Name | Bet | Structural signature |
|---|---|---|---|
| **A** | **Audit-led** | You don't have to trust us; you can check. | Search on top. **Full-width audit filter row** (`Right-clearance only · Sold 1k+ times · Licence: web`). Two-column grid, each tile carries a `View proof` affordance. No hero. |
| **B** | **Curation-led** | Taste is the guarantee — hand-picked, art-directed. | No search field (the Epidemic Sound failure, deliberately): editorial hero block + handpicked set, then **1-column large** tiles with a set name. Art-directed rows, not a grid. |
| **C** | **Discovery-led** | Type what the page needs, get it in one tap. | **Oversized search** first thing, query shown as a sentence (`modern dentist office, wide`). Query chips. Two-column grid, minimal chrome, **no hero** — grid starts immediately. |
| **D** | **Risk-led** | Start with zero risk. | **Credits meter pinned in header** (`3 of 3 left` + bar), section 1 tiles badged `FREE`, section 2 tiles struck `$6` → `$0`, one licence panel above the demoted promo. 2-column grid, **no search**, promo pushed below the grid (Vestiaire's banner, demoted). |
