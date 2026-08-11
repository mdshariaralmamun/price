# PriceShariar

Price comparison website for the Saudi market — **[price.shariar.dev](https://price.shariar.dev)**.

Next.js (App Router, TypeScript, ISR) · Tailwind CSS v4 · Elasticsearch 8 · Docker Compose + Caddy.

> The sample store data (TechStore SA, MegaMart, …) is **fictional** and included
> for demonstration. Swap in your own product feed and affiliate networks when
> you're ready — see “Affiliate links” below.

## Features

- **Home** — hero with big search bar, lightweight CSS-only 3D floating deal cards (mouse tilt, no WebGL), category grid, trending products.
- **Category pages** (`/category/[slug]`) — ISR, sorted by best price, breadcrumb + ItemList JSON-LD.
- **Product pages** (`/product/[id]`) — ISR, specs, best-price card, full store-by-store price table, JSON-LD `Product` + `AggregateOffer`.
- **Search** (`/search?q=…`) — Elasticsearch with fuzziness, **graceful fallback** to local filtering when ES is unreachable.
- **SEO** — per-page `generateMetadata` (canonical, OpenGraph, Twitter), `app/sitemap.ts`, `app/robots.ts`, WebSite/SearchAction structured data, semantic HTML, mobile-first responsive layout.
- **Affiliate layer** — every “Visit Store” button goes through one centralized builder.

## Quick start (local dev)

```bash
npm install
npm run dev          # http://localhost:3000 — works with NO Elasticsearch running
```

The site is fully functional without Elasticsearch: search automatically falls
back to the bundled sample data and shows an “offline mode” badge on the
results page.

### With Elasticsearch (optional, local)

```bash
# any local ES 8.x will do — e.g.:
docker run -d --name es -p 9200:9200 \
  -e discovery.type=single-node -e xpack.security.enabled=false \
  docker.elastic.co/elasticsearch/elasticsearch:8.15.3

npm run seed         # creates the `products` index and bulk-indexes sample data
```

`ELASTICSEARCH_URL` (default `http://localhost:9200`) controls the connection.

## How the search fallback works

`lib/search.ts` wraps every Elasticsearch call in try/catch with a 3s timeout:

1. **ES reachable + seeded** → results from the `products` index (`multi_match` with `fuzziness: AUTO` over name/brand/description), badge shows “Live Elasticsearch index”.
2. **ES down, slow, or index missing** → the same query runs through a local relevance ranking over `data/products.json`, badge shows “Built-in index (offline mode)”. No errors reach the user.

## Project structure

```
app/                    # routes: /, /category/[slug], /product/[id], /search, sitemap, robots
components/             # Header, Footer, ProductCard, PriceTable, HeroScene (3D), …
config/site.ts          # ◀ rebrand here: name, domain, description, social
config/affiliates.ts    # ◀ paste real affiliate IDs here (per store)
data/products.json      # sample catalogue (24 products × 3–6 fictional store offers)
data/products.ts        # types + accessors (best offer, price range, …)
lib/affiliate.ts        # ◀ the ONLY outbound-link builder (tracking params attach here)
lib/search.ts           # ES search with local fallback
lib/elasticsearch.ts    # ES client singleton (env: ELASTICSEARCH_URL)
lib/categories.ts       # category metadata
lib/format.ts           # price formatting (currency from config/site.ts)
scripts/seed-elasticsearch.mjs   # `npm run seed` / used in Docker deploys
Dockerfile              # multi-stage, node:20-alpine, non-root, standalone output
docker-compose.yml      # web + elasticsearch + caddy
Caddyfile               # price.shariar.dev → web:3000 (automatic HTTPS)
DEPLOY.md               # step-by-step Contabo VPS deploy guide
```

## Affiliate links

All outbound “Visit Store” URLs are built by `lib/affiliate.ts` using
`config/affiliates.ts`. When you get real network access:

1. Open `config/affiliates.ts` and replace each `YOUR-…-ID` placeholder.
2. Adjust `param` (and `subIdParam`) to what the network expects.
3. If a network uses redirect templates instead of query params, edit the
   one function in `lib/affiliate.ts`.

## Production

```bash
npm run build        # standalone bundle in .next/standalone
npm start            # serves the production build
```

For the full VPS + Docker + HTTPS setup, see **[DEPLOY.md](./DEPLOY.md)**.
