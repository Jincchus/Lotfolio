# Lotfolio

Toss Securities OAuth2 stock portfolio PWA.
Frontend: `lotfolio_web` (Next.js 15, :3000) / Backend: `lotfolio_api` (Fastify, :3001)
API prefix: `/api` / Frontend API client: `lotfolio_web/lib/api.ts`

## Rules (always follow)

- **Lot independence**: Re-buying same stock = create new Lot, never merge with existing
- **API first**: All balance/trades/quotes from Toss Securities API, no manual input
- **Order safety**: idempotency_key required / prevent oversell via order_lot_allocations pre-allocation
- **P&L split**: Sold = realized profit / Held = unrealized profit
- **Token security**: access_token → Zustand memory only / refresh_token → httpOnly cookie only
- **No any**: use unknown + narrowing
- **No SQL injection**: parameterized queries only, no string interpolation
- **No direct Toss API call from frontend**: must go through backend proxy

## Profit Calculation

- All rates: pre-tax (fees excluded)
- USD stocks: KRW-converted rate as default
- Lot unrealized P&L: `(current_price × remaining_qty × current_rate) - (buy_price × remaining_qty × buy_rate)`
- Lot return rate: based on remaining_qty (prevents distortion after partial sell)

## Stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js 15 App Router, TypeScript, Tailwind CSS, Zustand |
| Backend | Fastify (Node.js), PM2 |
| DB | PostgreSQL (Docker) |
| Auth | Toss OAuth2 + mTLS, JWT (access 15m / refresh 30d) |
| Deploy | Nginx + PM2 + Docker Compose + Let's Encrypt |

## Ports

| Service | Port |
|---------|------|
| Next.js | 3000 |
| Fastify | 3001 |
| PostgreSQL | 5432 (127.0.0.1 only) |

## Reference Docs

| Task | File |
|------|------|
| Project overview | `context/frontend-spec.md`, `context/backend-spec.md` |
| API implementation | `context/endpoints.md` |
| DB schema / migration | `context/db-schema.md` |
| Screen structure / routing | `context/frontend-structure.md` |
| Naming / security / Git rules | `context/conventions.md` |
| Branch strategy | `context/branching.md` |
| Auth work | `context/test/auth.md` |
| Portfolio / Lot work | `context/test/portfolio-lot.md` |
| Order work | `context/test/order.md` |
| Alert work | `context/test/alerts.md` |
| Post-feature verification | `context/test/regression.md` |
