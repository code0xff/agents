# Feature: Bazaar market (`#/bazaar`)

Research: `docs/research/bazaar.md`.

## Data
`scripts/snapshot.mjs` pages the CDP Bazaar catalog once (1,000 per page) for the `bazaar-cdp`
marketplace snapshot and, from the same pass, `scripts/bazaar-market.mjs` builds
`public/snapshots/bazaar-market.json` (~30 KB): totals, price bands (endpoints and calls),
networks, keyword category estimate, top 100 sellers by host, top 50 endpoints by 30-day calls,
and a daily history. Also `curve` (cumulative call share of the top N sellers) and `demand`
(endpoints per order of magnitude of 30-day calls). History is also kept in `data/bazaar-history.json` (committed, 365 days).

The market file is not written when the read falls more than 2% short of `pagination.total`.

## UI (`src/features/bazaar/`)
- `useMarket.ts`: fetch + shape normalisation.
- `Charts.tsx`: seller concentration curve (log rank), demand long tail, price × demand scatter
  of the top sellers (log/log, size = endpoints). Single series, ink scale only, hover readouts.
- `BazaarPanel.tsx`: headline stats and top-10 concentration; price × demand (endpoint share
  against call share per band); networks; categories (labelled as an estimate); sellers table and
  top endpoints, both paginated; the sellers table has a search box (host or network substring,
  client-side over the 100 rows, rank kept from the full list); daily trend; reading notes.

## Not included
No endpoint explorer: the catalog is tens of MB and would not suit mobile.

## Implementation
Done: collector, route, four locales. Next: link the Bazaar card on Marketplaces to this route.
