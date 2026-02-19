# Product Requirement Document: Rails Spreecommerce (Core Engine)

## Background

### Problem Statement
In the competitive e-commerce landscape, standard "out-of-the-box" solutions often fail the "scalability vs. customization" test. Monolithic SaaS platforms lock developers out of the middleware, while fragmented custom builds lead to technical debt. The Rails Spreecommerce Core Engine solves this by providing a high-performance, Rails 7.2-optimized boilerplate built on Spree 5.3.0, specifically designed for rapid CLI-driven deployment and deep architecture-level extensibility.

### Market Opportunity
Market trends indicate a shift towards "Composeable Commerce." This project captures the gap between generic Spree installs and high-end bespoke builds. By offering a pre-configured stack (Postgres, Redis, Hotwire), it serves as a technical blueprint for developers and agencies to spin up production-ready instances in minutes, bypassing the initial boilerplate fatigue.

### User Personas & Friction Points

1.  **Direct-to-Consumer (DTC) Brand Owner (Marco):**
    *   **Need:** A premium, "high-conversion" storefront that reflects brand identity without the performance lag of heavy plugins.
    *   **Friction Point:** Existing apps often have "slow-to-load" landing pages and rigid checkout headers that frustrate mobile users and kill conversion rates.
2.  **Agency Tech Lead (Sophia):**
    *   **Need:** A standardized, reliable foundation for multiple client projects that supports rapid iteration and custom business logic.
    *   **Friction Point:** Inconsistent dependency management and hidden Spree core overrides in older versions make maintaining many client instances a technical nightmare.
3.  **Dropshipping Merchant (Ken):**
    *   **Need:** Automated inventory synchronization and a "zero-touch" backend for multi-supplier management.
    *   **Friction Point:** Default platforms lack the "high-concurrency" support for bulk vendor API updates, leading to inventory desync and cancelled orders.

### Vision Statement
Establish a CLI-first, developer-centric ecosystem for building professional-grade e-commerce on Rails, optimized for performance, security, and developer happiness.

### Product Origin
The project originated as a technical response to the "boilerplate sprawl" in Rails-based commerce. It consolidates best practices into a single, replicable command-line workflow (`npx` installation, `bin/setup`, and `db:seed` automation).

---

## Objectives

### SMART Goals
1.  **Zero-Configuration Setup:** Enable a full `bin/setup` to production-ready state in < 15 minutes.
2.  **Architecture Integrity:** Maintain 0% modification of `spree_core` files, utilizing `Spree::Events` and `Deface` for all modifications.
3.  **Deployment Velocity:** Target a sub-5 minute CI/CD pipeline from `git push` to `staging` deploy.

### KPIs
-   **TTFB (Time To First Byte):** < 100ms on server-side rendered storefront product pages.
-   **CLI Reliability:** 100% success rate for `bin/rails spree_sample:load` across standard UNIX environments.
-   **Security Compliance:** Zero "High" or "Critical" vulnerabilities reported by `brakeman` on every build.

### Qualitative Objectives
-   **Technical Elegance:** Clean, readable code that utilizes modern Ruby (3.x) and Rails (7.2) conventions.
-   **Extensible DNA:** A codebase that "welcomes" custom service objects and decorators.

### Strategic Alignment & Risk Mitigation
-   **Alignment:** Strategic technical asset for fast-tracking enterprise-grade commerce.
-   **Risk:** Version mismatch with Spree 5.x ecosystem. **Mitigation:** Strict `Gemfile.lock` enforcement and automated dependency auditing.

---

## Features (Technical Context)

### Core Features
-   **Modular Core Theme:** A CSS/JS-isolated UI layer that overrides Spree storefront without coupling.
-   **Hotwire-Optimized Cart:** Real-time feedback using Turbo Streams for add-to-cart actions.
-   **Configuration-Driven SEO:** Automated meta-tag generation via `content_for` blocks in `application.html.erb`.

### User Benefits & Technical Specifications
-   **Context:** `bin/setup` and `bin/dev` automation. **Spec:** `Procfile.dev` integration for concurrent Rails, Redis, and CSS watcher execution.
-   **Integration:** Multi-store logic via `Spree::Store` middleware. **Spec:** Subdomain scoping and isolated store-specific configurations.

### Feature Prioritization (MoSCoW)
-   **Must Have:** PostgreSQL 14+ backend, Redis-backed Action Cable, Devise-based Auth, Spree 5.3.
-   **Should Have:** Sidekiq for background emails, `pg_trgm` fuzzy search, PWA manifest.
-   **Could Have:** Dockerized dev environment, ElasticSearch integration.
-   **Won't Have:** Legacy Sprockets support (fully transitioning to Importmap).

### Future Enhancements
-   Fully automated Terraform/Ansible deployment scripts.
-   Custom CLI tool for scaffolding Spree decorators (`bin/rails generate spree:decorator`).

---

## User Experience (Developer & End-User)

### UI Design Principles (Production-Ready Theme)
-   **Micro-animations:** Subtle Stimulus-controlled CSS transitions for hover states.
-   **Loading States:** Skeleton screens for async content fetching (Turbo-ready).

### User Journey Mapping (CLI-First)
1.  **Provisioning:** `git clone` -> `bin/setup` -> `bin/dev`.
2.  **Customization:** Edit `config/initializers/spree.rb` -> Create decorators in `app/overrides`.
3.  **Verification:** `bin/rspec` -> `bin/brakeman`.

### Usability Testing & Accessibility
-   Automated accessibility audits using `axe-core` in CI.
-   Semantic HTML5 tags for optimized screen reader navigation.

---

## Milestones

### Development Phases & Critical Path
1.  **Infra-Bootstrap:** Environment variable setup, DB schema stabilization (`db:migrate`).
2.  **Theme Injection:** Porting the core production theme onto Spree's storefront routes.
3.  **Service Realignment:** Refactoring checkout logic into isolated Service Objects.

### Review Points & Launch Plan
-   **Migration Audit:** Verifying 140+ database migrations for idempotent execution.
-   **Production Sync:** Staging deployment to Heroku/AWS for real-world latencies.

---

## Technical Requirements (The "Techie" Spec)

### Tech Stack & System Architecture
-   **Backend:** Ruby 3.3 / Rails 7.2 / Spree 5.3.0.rc1.
-   **Persistent Layer:** PostgreSQL (JSONB for metadata), Redis (Caching/Signals).
-   **Frontend Engine:** Importmap (ESM), Turbo/Stimulus, Vanilla CSS (CSS Variables).
-   **Infrastructure:** Puma (Web), Active Storage (AWS S3/Local), Action Mailer (Letter Opener/SendGrid).

### Security Measures
-   **Compliance:** GDPR-ready data handling (parameter filtering, audit logging).
-   **Hardening:** `Rack::Attack` for rate limiting, `Brakeman` for static analysis, `Devise` for session hardening.

### Performance Metrics & Integration Requirements
-   **Lighthouse:** > 90/100 Core Web Vitals.
-   **API Integrations:** Support for Spree Storefront API v2 with OAuth2/Doorkeeper authentication.
-   **Concurrency:** Optimized Puma worker/thread counts for high-traffic handling.
