# Uttarakhand Trip Trek

Rooted in **Uttarakhand** — *Dev Bhoomi* — we build and run a digital platform for **treks, yatras, and travel** across the Himalayas. From Kedarkantha to Kedarnath, our work connects travellers with the mountains: discovery, booking, and everything in between.

🌐 [uttarakhandtriptrek.com](https://uttarakhandtriptrek.com/)

## What we build

A single travel platform delivered as a set of cooperating services:

- **Customer web experience** — a fast, SEO-first, responsive site for discovering treks, yatras, cab routes and rental packages, with search, galleries, reviews and a streamlined booking and payment flow.
- **Admin & content platform** — an internal console for managing packages, availability, bookings, media and pricing, plus a block-based CMS for authoring and publishing content.
- **Backend platform** — the API and business logic behind bookings, availability, content, media and notifications.
- **Agent & automation tooling** — authenticated model-context (MCP) services and repo-local agent skills that let AI assistants perform well-scoped, auditable tasks.
- **Quality & infrastructure** — an automated browser test suite and the deployment, observability and backup tooling that keep everything running.

## Architecture

The platform is **distributed and service-oriented**: small, independently deployable services with clear boundaries, a shared API contract, and a single edge.

- **Frontend web layer** — Next.js + React + TypeScript, styled with Tailwind CSS, using server components, image optimisation and strong SEO (structured data, sitemaps).
- **Backend services** — Java (Spring Boot) REST APIs with contract-first/OpenAPI documentation, security, validation and session management.
- **Content platform** — a custom block-based CMS that composes pages from typed blocks (hero, quick facts, text, media, FAQ, CTA) rather than one monolithic blob. Content from an earlier platform was migrated into it through a rules-based pipeline.
- **Data layer** — relational storage (MySQL) with versioned, automated schema migrations (Flyway), so schema changes ship together with the code.
- **Async & integration layer** — queue-backed processing for notifications, transactional email, messaging and calendar integration, plus PDF generation for documents such as invoices.
- **Edge & runtime** — services are containerised and run behind a reverse proxy that terminates TLS and routes each surface; application builds are self-contained server bundles.
- **Observability** — health and metrics endpoints feed a metrics store, with dashboards and alerting.
- **Resilience** — scheduled database backups to cloud object storage, with defined retention and restore procedures.

## Agent-assisted engineering

We treat AI agents as first-class collaborators, not autocomplete. Our MCP services expose **authenticated, narrowly scoped tools** — for example, a booking-creation tool guarded by OIDC and an email allow-list — and repo-local **agent skills** describe safe, repeatable workflows. Consequential writes are human-confirmed and audited, and agents never bypass the API contract. Agents also assist with content migration, documentation and operational runbooks.

## How we work

- **Small, reviewable changes** shipped behind pull requests.
- **Automated verification on every change** — type-check, lint and a production build, plus an end-to-end browser suite covering navigation, listings, SEO and smoke paths.
- **Continuous integration** on push and pull requests, automated dependency updates, and code scanning for security analysis.
- **Contract-first thinking** — the API reference and architecture decisions live with the code.
- **Defense in depth** — authentication and authorization are enforced at both the edge and the service layer.
- **Documentation as a deliverable** — product requirements, execution plans and operational guides are versioned alongside the code.

## Tech at a glance

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Java, Spring Boot, REST/OpenAPI
- **Data:** MySQL, Flyway migrations
- **Agent tooling:** Python, MCP/FastMCP, OIDC
- **Platform:** containers (Docker/Podman), Nginx, TLS
- **Observability:** Actuator, Prometheus, Grafana
- **Quality:** Playwright, ESLint, CI
