# Mr. Vincent Tree Service — demo site

Single-page demo build for a real Englewood, FL tree-service operator. Not live for the client yet:
`<meta name="robots" content="noindex">` is in place and must be removed when the site goes live.

- **Slug:** `mr-vincent-tree`
- **Wave:** 79 (south file), lead index 8
- **Built:** 2026-08-27
- **Tier:** 1 — Clean Slate
- **Live demo:** https://wilsoninnovations.net/mr-vincent-tree/

## Business facts (all sourced, none invented)

| Field | Value | Source |
|---|---|---|
| GBP name | `MR.VINCENT` | Google Places API |
| Site name shipped | Mr. Vincent Tree Service | wave 79 manifest |
| Phone | (727) 458-4693 | Places API — matched to manifest |
| Locality | Englewood, FL | Places API |
| Rating | 5.0 across 26 Google reviews | Places API |
| Hours | Listed as open 24 hours on Google | Places API (softened on page — see below) |
| Existing website | none (`websiteUri` absent at enrichment) | Places API |

**Address is deliberately omitted.** The GBP address (6135 Berkeley St) is residential, so the site ships
locality-only ("Englewood, Florida"), no map embed, and a service-area framing instead: Englewood,
Rotonda, Boca Grande, Venice. JSON-LD carries `addressLocality`/`addressRegion` only — no street.

**Hours are softened.** "Open 24 hours" seven days is a GBP artifact, not a staffing claim. The page
states it as what the Google listing says and pairs it with "call or text whenever it suits you and he
will get back to you" — grounded in the review that mentions an immediate callback.

## Content sourcing

Every claim on the page traces to a Google review or the GBP record:

- **Mangrove window pruning** — Zachary M.: "an amazing job window pruning my mangroves."
- **Same-morning turnaround** — Noah B.: reached out ~8am, trimming and haul-off finished by 11am.
- **A real person answers** — Judith T.: "He called me back immediately. I did not have to go through
  any AI's." Featured verbatim as the page's pull quote.
- **Coconut / palm work** — Toni K. ("trimming my coconut tree") and Noah B. ("palm tree trimming").
- **Professional and respectful on site** — Noah B., EJ R., Judith T.

Reviews are quoted verbatim, attributed first name + last initial, with no dates. The 5.0 / 26 aggregate
is presented as a stat band, not styled as a quote. Reviews render 2-column on desktop, 1-column mobile.

**No credential claims.** Florida regulates mangrove trimming, and nothing in the record evidences a
license, certification, or Professional Mangrove Trimmer qualification. The page therefore says only what
the reviews support — that he does mangrove window pruning — and adds a neutral line noting the work is
regulated and inviting a conversation before anything is cut. Do not add credential language without
evidence (see call items).

## Images

All seven photos are the business's **own** Google Business Profile photos, pulled via the Places API
(`authorAttributions.displayName == "MR.VINCENT"`), re-encoded with PIL to ≤350KB and self-hosted in
`img/`. **Zero Unsplash images were used**, so there is no cross-site image collision surface.

| File | Subject |
|---|---|
| `hero-mangrove-water-view.jpg` | Mangrove flat with open water view (hero + og:image) |
| `mangrove-waterfront-trim.jpg` | Mangrove edge held low at a waterfront dock |
| `mangrove-dock-walkway.jpg` | Dock walkway cut clear of the mangroves |
| `palm-before-after.jpg` | Cabbage palm, before/after side-by-side |
| `shade-tree-canopy.jpg` | Live oak canopy over a front yard |
| `coconut-palm.jpg` | Coconut palm with a clean crown |
| `sabal-palms-pond.jpg` | Cabbage palms along a pond bank |

Two customer-submitted GBP photos were **excluded**: one is a collage with a legible house number, the
other is a customer's own shot. Every shipped photo was inspected at full resolution and in crop-zoom:
no house numbers, no license plates, no vehicles, and **no painted phone number anywhere** to conflict
with (727) 458-4693. Alt text was written against what each photo actually shows.

## Build notes

- Self-contained `index.html` — inline CSS/JS, no build step, no external assets except Google Fonts.
- Fonts: **Benne** (display) + **Karla** (body), pre-assigned by the manifest.
- Palette: coastal sage + deep mangrove green + shell white. Deliberately distinct from the tree
  siblings — no citrus/bark (Wayne's), no tangerine (Polk's), no sky blue (Hi-Point), no stone grey
  (Anthony Stone), no gold (JW).
- Mobile-first: H1 holds 2 lines at 390px, zero horizontal overflow at 390/1366/1440, full hero stack
  (eyebrow → headline → sub → CTA pair → trust chip) above the fold at 1440×900 and 1366×768.
- Scroll reveals are JS-gated and JS-off safe; all motion respects `prefers-reduced-motion`.
- **No contact form** and **no fixed bottom call bar** — phone/text CTAs only, header call CTA flush right
  (icon-only ≤600px).
- Exactly one "Website by Wilson Innovations" footer credit.
- JSON-LD `HomeAndConstructionBusiness` with telephone, locality, areaServed, aggregateRating and a
  service catalog.

## Call items (verify before / during the pitch)

1. **Mangrove qualification — the big one.** Confirm what he is actually qualified to do on mangroves
   (Florida's Mangrove Trimming and Preservation Act; whether he is or works under a Professional
   Mangrove Trimmer). The site currently makes **no** credential claim. If he is qualified, that becomes
   the headline and a genuine moat for waterfront Englewood work. If he is not, leave the copy as is.
2. **Name.** GBP shows the bare, opaque "MR.VINCENT" — it does not say what the business does, which is a
   direct pitch angle. Reviews name the operator **Taylor Vincent**, so "Mr. Vincent" reads as the
   surname. Confirm he is happy shipping as "Mr. Vincent Tree Service" before going live.
3. **Website status.** Verified as none at enrichment; re-check at the call (leads age).
4. **Service area.** Englewood / Rotonda / Boca Grande / Venice is inferred from his Englewood base and
   the coastal work in his photos — confirm the real radius.
5. **Address privacy.** Confirm he is fine with locality-only display (recommended — the GBP address is
   his home).
6. **Hours.** Confirm real availability so the 24-hour listing can be replaced with something honest.

## Pitch nuggets

- The "I did not have to go through any AI's" review is the whole brand in one line. A website does not
  fight that positioning — it is what makes a human-answering operator *findable* in the first place.
  The site sends people straight to his phone; there is no form standing in the way.
- 5.0 across 26 reviews with a fresh review book, and no website at all to point anyone to.
- Mangrove window pruning is regulated, high-value, waterfront work that generalist crews avoid — and
  right now nothing on the internet says he does it.
