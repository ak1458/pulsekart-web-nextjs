<p align="center"><img src=".github/assets/readme-header.svg" alt="PulseKart — Retail storefront &amp; operations · Next.js + NestJS" width="100%" /></p>

# PulseKart

PulseKart separates its customer/admin interface from a NestJS backend. The storefront covers catalog, cart, account, and order pages, while administration screens address stock, delivery, finance, and support operations. Backend modules own API behavior and database access. This split matters during setup: installing the root package alone does not start the API, provision PostgreSQL, or configure payment/email services. The source includes infrastructure and API documentation, but each connected workflow still needs environment-specific verification.

[![Stars](https://img.shields.io/github/stars/ak1458/pulsekart-web-nextjs?style=flat-square)](https://github.com/ak1458/pulsekart-web-nextjs/stargazers)
[![Watching](https://img.shields.io/github/watchers/ak1458/pulsekart-web-nextjs?style=flat-square&label=watching)](https://github.com/ak1458/pulsekart-web-nextjs/watchers)
[![Forks](https://img.shields.io/github/forks/ak1458/pulsekart-web-nextjs?style=flat-square)](https://github.com/ak1458/pulsekart-web-nextjs/forks)
[![Activity](https://img.shields.io/github/last-commit/ak1458/pulsekart-web-nextjs?style=flat-square)](https://github.com/ak1458/pulsekart-web-nextjs/activity)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-64748b?style=flat-square)](LICENSE)

**[How it works](#how-it-works) · [Run locally](#run-locally) · [Configuration](#configuration) · [Commands](#development-commands) · [Versions](#versions-and-distribution) · [License](#license)**

## How it works

1. Start development infrastructure and initialize the configured database using the documented backend setup.
2. Run the NestJS API and Next.js interface in separate terminals with matching API URL and authentication settings.
3. Browse products and prepare orders through the storefront; operational changes are handled through authenticated backend modules.
4. Use admin workflows to inspect and manage records, then test external services in their sandbox environments.

## Architecture

| Path | Purpose |
| --- | --- |
| [app/](<app/>) | Storefront and administration routes. |
| [components/](<components/>) | Shared interface components. |
| [backend/src/](<backend/src/>) | NestJS modules, controllers, services, and TypeORM entities. |
| [docs/openapi.yaml](<docs/openapi.yaml>) | Checked-in API contract. |
| [docker-compose.yml](<docker-compose.yml>) | Local PostgreSQL, Redis, vector, and object-storage services. |
| [lib/](<lib/>) | Frontend API and shared helpers. |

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


## Configuration

There is no root environment template in this snapshot. Follow the linked setup documentation and the module that consumes each setting. Keep credentials server-side and use development or sandbox accounts while validating an integration.

## Development commands

Workspace: [package.json](<package.json>). Run these commands from its directory.

| Command | Script defined in manifest |
| --- | --- |
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm run start` | `next start` |
| `npm run lint` | `eslint` |
| `npm run test` | `echo "No tests specified yet" && exit 0` |

Workspace: [backend/package.json](<backend/package.json>). Run these commands from its directory.

| Command | Script defined in manifest |
| --- | --- |
| `npm run build` | `nest build` |
| `npm run start` | `nest start` |
| `npm run start:dev` | `nest start --watch` |
| `npm run start:debug` | `nest start --debug --watch` |
| `npm run start:prod` | `node dist/src/main` |
| `npm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `npm run test` | `jest` |
| `npm run test:watch` | `jest --watch` |
| `npm run test:cov` | `jest --coverage` |
| `npm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `npm run test:e2e` | `jest --config ./test/jest-e2e.json` |

These are available commands, not a claim that all checks passed in this documentation pass. Connected checks require the services, credentials, and isolated data described above.

## Operational notes

The root and backend are different npm projects. The root npm test is a placeholder that exits successfully, so use backend tests for actual backend checks and do not equate the placeholder with coverage. Docker Compose defines infrastructure, not the frontend/API processes. Its default credentials and published ports are for local development; configure a separate production deployment rather than exposing this Compose stack as-is.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The UI loads but requests fail | Confirm the backend is running and the frontend API base URL matches its configured port/prefix. |
| Database authentication fails | Use one consistent database name/user configuration across Compose and backend settings. |
| A green test command has no tests | Inspect the script in the selected workspace. Root npm test is currently a placeholder; the backend has Jest scripts. |

## Versions and distribution

Manifest versions are application/workspace metadata, not a certification of release readiness.

| Manifest | Declared version |
| --- | --- |
| [package.json](<package.json>) | `0.1.0` |
| [backend/package.json](<backend/package.json>) | `0.0.1` |

No published GitHub Release or version tag was recorded in this snapshot. The default branch is a development/source snapshot; it must not be described as a stable downloadable release merely to populate the sidebar.

GitHub Packages is a separate registry. This README does not imply that a registry package exists; use the installation path documented here rather than an invented package-install command.

## Documentation and maintenance

- [DEPLOYMENT.md](<DEPLOYMENT.md>)
- [PROJECT_STRUCTURE.md](<PROJECT_STRUCTURE.md>)
- [EMAIL_SETUP.md](<EMAIL_SETUP.md>)
- [docs/openapi.yaml](<docs/openapi.yaml>)

For change proposals, see [CONTRIBUTING.md](CONTRIBUTING.md). Include the affected workflow, reproduction steps, and relevant check output when reporting a problem. Do not include credentials or live customer data.

## License

This repository’s project code is **proprietary / all rights reserved**. Public visibility does not grant unrestricted reuse. Read [LICENSE](<LICENSE>) for the exact terms. Third-party dependencies and bundled components retain their own notices.
