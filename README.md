# Uttarakhand Trip Trek

**Rooted in Uttarakhand. Crafted for the Himalayas.**

From Kedarkantha to Kedarnath—and from short weekend meadow walks to high-altitude passes, winter snow treks, and sacred yatras—we run Himalayan journeys and the distributed software platform behind them.

🌐 [uttarakhandtriptrek.com](https://uttarakhandtriptrek.com/)

## Rooted in Uttarakhand

Operating out of **Halduchaar / Nainital** and **Dehradun**, our team combines local trail expertise with disciplined software engineering:

- **Local-First Operations:** Itineraries shaped by Uttarakhand terrain, weather shifts, and trail culture.
- **Safety & Pacing:** Thoughtful acclimatization, first-aid readiness, gear support, and balanced groups.
- **Responsible Travel:** Low-impact mountain practices, cleaner trails, and community respect.
- **Clear Support:** Transparent planning before departure and reliable on-ground help.

## Journeys, Treks & Services

- **Weekend Treks:** Nag Tibba, Chopta, Auli Gorson, Ali Bedni, Khaliya Top.
- **Winter & High-Altitude Treks:** Kedarkantha, Brahmatal, Har Ki Dun, Winter Kuari Pass, Dayara Bugyal, Rupin Pass, Roopkund, Bali Pass & Ruinsara Tal, Kuari Pass & Pangarchulla, Gaumukh.
- **Sacred Circuits & Hubs:** Char Dham, Do Dham, Panch Kedar, Adi Kailash, plus Rishikesh, Mussoorie, Nainital, Jim Corbett, Auli, Haridwar, rentals, taxis, and custom itineraries.
- **Digital & Ops Surfaces:** SEO-first customer web app, internal admin & block-based CMS console, core booking/business APIs, authenticated MCP/agent tooling, and automated browser tests, observability, and backups.

## Architecture

Distributed, service-oriented services behind a single edge with a shared API contract:

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS (server components, image optimization, structured data, sitemaps).
- **Backend:** Java (Spring Boot) REST APIs with OpenAPI contracts, validation, security, and session handling.
- **Content & Data:** Typed block-based CMS (populated via a rules-based migration pipeline) backed by MySQL and Flyway migrations.
- **Async & Integrations:** Queued notifications, email, messaging, calendar sync, and invoice/PDF generation.
- **Runtime, Observability & Resilience:** Containerized services behind a TLS-terminating reverse proxy, health/metrics endpoints with dashboards and alerts, and scheduled object-storage backups with tested restore procedures.

## Agentic Engineering & How We Work

We treat AI agents as bounded collaborators—not autocomplete:

- **Scoped & Audited Agents:** OIDC-guarded, allow-listed MCP tools and repo-local skills keep consequential writes human-confirmed and API-contract compliant, while assisting with migrations, docs, and runbooks.
- **Safe Delivery:** Small PRs verified by type-checks, linting, production builds, and Playwright end-to-end tests across navigation, listings, SEO, and smoke paths.
- **Guardrails:** CI on push/PR, automated dependency updates, code scanning, contract-first docs, and edge + service auth.

## Tech at a Glance

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Java, Spring Boot, REST/OpenAPI
- **Data:** MySQL, Flyway
- **Agents:** Python, MCP/FastMCP, OIDC
- **Runtime:** Docker/Podman, Nginx, TLS
- **Observability:** Actuator, Prometheus, Grafana
- **Quality & CI:** Playwright, ESLint, CI

## Connect

- **Web & Contact:** [uttarakhandtriptrek.com](https://uttarakhandtriptrek.com/) · [info@uttarakhandtriptrek.com](mailto:info@uttarakhandtriptrek.com) ·
- **Offices:** Gopipuram, Halduchaar, Lalkuan, Nainital (262402) · Raipur Road, Wani Vihar, Dehradun (248007)
