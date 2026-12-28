# S-Taler + TalerBank

**A bilingual (Arabic/English) digital payment platform: a wallet and marketplace connected to its own bank.**

### Live demo

**[S-Taler Wallet](https://s-taler.onrender.com)** · **[TalerBank](https://talerbank.onrender.com)**

*Hosted on a free plan, so the first load may take up to a minute.*

## Project evolution

| | Phase 1 · Sep 2025 – May 2026 | Phase 2 · Sep – Nov 2026 |
|---|---|---|
| Banking layer | LibEuFin / GNU Taler | TalerBank, my own bank application |
| Apps | Web | Web and Android, for both wallet and bank |
| Highlights | Wallet, transfers, QR payments, cash-to-wallet exchange, marketplace | IBANs, statements, link codes, two-step verification, support calls |
| Hosting | [Migrated to AWS](https://github.com/najwa-1/staler-aws-migration) | Render |
| Code | [najwa-1/Staler](https://github.com/najwa-1/Staler) | This repository |

### Phase 1 demo video

[![Watch the Phase 1 demo](https://img.youtube.com/vi/6_f7TY62vM0/hqdefault.jpg)](https://youtu.be/6_f7TY62vM0)

*The video shows the first version, not the current one.*

## Features (current version)

### S-Taler – wallet
- Transfers by wallet ID, e-mail or QR, and payment-request QR codes
- Cash-to-wallet exchange vouchers for unbanked users
- Marketplace with escrowed orders, automatic refunds, digital goods and a merchant dashboard
- Encrypted messaging, WebRTC support calls and push notifications
- Admin console with reserve reconciliation

### TalerBank – bank
- Accounts with validated Palestinian IBANs (mod-97)
- Transfers with daily limits, and statements with filters and CSV export
- Taler-style withdrawals to the wallet through scoped, revocable links
- Admin console: customers, account suspension, teller desk, ledger, audit log and maintenance mode

## Security

- Two-step verification with recovery codes
- One-time link codes: the wallet never sees the bank password
- Details in [SECURITY.md](SECURITY.md)

## Architecture

```mermaid
flowchart LR
    W["S-Taler<br/>Web + Android"] --> SA[S-Taler API]
    B["TalerBank<br/>Web + Android"] --> BA[Bank API]
    SA <-->|API and webhooks| BA
    SA --> DB[(PostgreSQL · Supabase)]
    BA --> DB
```

Both schemas live in one Supabase database. Each application is served from Render.

| | S-Taler | TalerBank |
|---|---|---|
| API | `apps/staler-api` | `apps/bank-api` |
| Web / Android | `apps/staler-web` | `apps/bank-web` |

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · Capacitor · Node.js · Express · PostgreSQL / Supabase · Vitest · WebRTC · GitHub Actions · Render

## Testing

100+ API integration and end-to-end tests, plus front-end unit tests, run with GitHub Actions.

## Getting started

- [Local development](docs/DEVELOPMENT.md)
- [Deployment and Android builds](docs/DEPLOY.md)
