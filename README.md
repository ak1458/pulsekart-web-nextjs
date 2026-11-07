# PulseKart

A retail storefront and operations application with a Next.js frontend, NestJS API, and PostgreSQL data layer.

[![Next.js: App Router](https://img.shields.io/badge/Next.js-App%20Router-111827?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![TypeScript: Typed](https://img.shields.io/badge/TypeScript-Typed-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL: Database](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-64748B?style=flat-square)](LICENSE)

[Case study](https://arranto.com/en/work/pulsekart) · [API contract](docs/openapi.yaml) · [Deployment](DEPLOYMENT.md)

## What is here

- Storefront, cart, account, and order screens.
- Administration screens for stock, delivery, support, and finance workflows.
- A separate NestJS backend with authentication and domain modules.
- TypeORM models, API documentation, and local infrastructure configuration.

## Run locally

```bash
git clone https://github.com/ak1458/pulsekart-web-nextjs.git
cd pulsekart-web-nextjs
npm ci
cd backend
npm ci
```

Configure frontend API settings and backend database/auth settings using the [deployment guide](DEPLOYMENT.md). Review [docker-compose.yml](docker-compose.yml) before starting local services; it provisions databases/cache/storage rather than the application servers. Keep its development credentials and exposed service ports off public hosts.

Run `npm run start:dev` from `backend/` and `npm run dev` from the repository root in separate terminals.

## Engineering notes

| Layer | Location |
| --- | --- |
| Next.js interface | `app/`, `components/` |
| NestJS API and data model | `backend/src/` |
| API contract | `docs/openapi.yaml` |

Frontend checks: `npm run lint`, `npm run build`. Backend scripts include `npm test` and `npm run build`. The root `npm test` command is currently a placeholder and must not be used as evidence of passing application tests.

Payment, delivery, and other external integrations require separate environment verification before live use.

## License

Copyright © 2026 Ashraf Kamal. Reuse is restricted by [LICENSE](LICENSE).
