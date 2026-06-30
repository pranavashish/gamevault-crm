# GameVault CRM

A B2C-style "customer 360 for gamers," built as a CRM-pattern training ground on Salesforce
(API v67 / Summer '26). Game ≈ Product, User Profile ≈ Account/Contact, Purchase ≈ Opportunity,
Review ≈ Case-like engagement record.

## Personas
- **Gamer**: manage library, wishlist, get notified on price drops.
- **Catalog Manager**: games auto-synced nightly from RAWG.
- **Support Agent**: see a user's full library/purchases/reviews on one screen.
- **Analyst**: dashboards on genre popularity, review sentiment, wishlist→purchase conversion.
- **Integration Admin**: every callout logged, retried, feature-flagged.

## Build status
- [x] Phase 0 — Foundation & Repo
- [ ] Phase 1 — Data Model
- [ ] Phase 2 — Admin Configuration
- [ ] Phase 3 — Enterprise Architecture (fflib)
- [ ] Phase 4 — Apex Depth
- [ ] Phase 5 — Async Apex
- [ ] Phase 6 — LWC
- [ ] Phase 7 — Integrations (RAWG / CheapShark / IGDB)
- [ ] Phase 8 — Testing
- [ ] Phase 9 — CI/CD
- [ ] Phase 10 — Security/Perf/Docs

See `/docs/erd.md` for the data model.