# Cannon Vinyl — Discogs integration plan
_Last reviewed: 2026-12-21. Public technical notes; no credentials or personal collection data._

## Objective
A curated weekly album discovery feed for an iOS app and WidgetKit widget. The UI shows up to ten candidate records, album artwork only when usage rights permit, and links to exact Discogs **release** pages. A separate private price-watch can send time-sensitive marketplace findings.

## Verified deployment
- Public feed: https://christophercannon12-cyber.github.io/cannon-vinyl-top10/top10.json
- Public cover gallery: https://christophercannon12-cyber.github.io/cannon-vinyl-top10/
- Repository source: https://github.com/christophercannon12-cyber/cannon-vinyl-top10
- Current feed has `isDemo: true`; it is **not** a verified first-press list or fresh marketplace offer list.
- The installed iOS V4 client has a fixed feed URL and independent app/widget fetches. WidgetKit refresh timing is controlled by iOS; do not imply immediate refreshes.

## How to validate a pressing
1. Identify the original recording/album and primary source for any sample claim (no guessed sample relationships).
2. Search the Discogs database for a **release**, not merely a master recording: `GET /database/search` with artist, year, country, label, format and/or catalog-number filters where available.
3. Consult `GET /masters/{master_id}/versions` to compare pressings, then `GET /releases/{release_id}` for country, label, catalog number, published dates, format, notes and submitted identifiers.
4. Where first-press status depends on matrix/runout, cover variant or other physical characteristics, treat the release-page metadata as a candidate; inspect actual item photos/runout with an appropriate source before making a seller-copy claim.
5. Compare against private collection and wantlist records if a permitted authenticated source is available, excluding owned albums and duplicates. Never publish user collection or wantlist data.

## Market info — keep private and current
- `GET /marketplace/stats/{release_id}` can provide an aggregate for-sale count and lowest asking price; that is not a verified VG+/NM copy, landed price, or complete seller inventory.
- An official documented release-ID endpoint for browsing all seller listings with condition, shipping and photos was not verified. Avoid undocumented interfaces and scraping contrary to Discogs terms.
- Details of actual copies (seller, condition, country, shipping to Iceland and total cost) require a separate legally permitted current listing check; never infer them from the aggregate price.
- Marketplace stats, sales history, prices, user data and release images are Discogs **Restricted Data** under its API terms. **Do not publish them in this public GitHub feed**. In public JSON keep `priceText: null`. Do not republish Discogs user-contributed artwork without confirming rights.
- Discogs restricts stale displayed API data and requires attribution and direct linked credit when Discogs API data is displayed. See https://support.discogs.com/hc/en-us/articles/360009334593-API-Terms-of-Use .

## Publishing workflow
1. Assemble 1–10 well-grounded records from catalogue information, with `rank, id, artist, title, year, country, label, catalogNumber, discogsURL`.
2. Set `firstPressVerified` to `true` **only** with adequate release-level evidence, otherwise `false`. Unverified price, sample or image fields should be `null`.
3. Do not include personal identity, collection state, wantlist notes, credentials, location or Marketplace Restricted Data.
4. Write `top10.json` on `main` using a GitHub credential secured in the connected environment, then verify its raw public HTTPS contents before claiming publication.
5. Set `isDemo: false` only after a real curation pass and successful verification. If verification fails, leave prior feed untouched and report the failure.
6. On iPhone, check the app's refresh and widget separately; their caches are independent, and iOS decides widget refresh cadence.

## Planned validation
- Confirm a genuine new weekly selection is published without manual Xcode edits.
- Confirm artwork sources are appropriate for public linking; otherwise show a fallback disc icon.
- Confirm no inaccurate first-press claims, stale prices or seller-specific information appear in public JSON.
- Keep personalized marketplace deal alerts in private messages with direct source links and timestamps.
