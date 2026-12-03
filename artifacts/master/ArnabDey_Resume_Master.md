# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

This is the fact library: every true bullet, metric and skill, merged from the resume-tracker master and the SDE Roles base on 2026-12-03.
It is longer than one page on purpose.
`ArnabDey_Resume_Master.tex` is the one-page general resume built from it.
Tailored resumes may pick, reorder and reword anything here, and must never add anything that is not here.

## Summary

Backend Software Engineer with experience designing event-driven, distributed systems for high-volume catalog ingestion and import-export workflows.
At Wayfair, contributed to supplier-facing tools used by 7,000+ suppliers across 82,000+ SKUs, and co-led the platformization of a company-wide import-export platform adopted across teams.
Builds Java/Spring Boot services with GCP Pub/Sub, Kubernetes, PostgreSQL, GraphQL, and reactive APIs; strongest in platform engineering, asynchronous processing, reliability, and developer-facing infrastructure.
Passionate about systems that are generic, extensible, and resilient by design.
Targeting backend, platform, or infrastructure roles with a deep-tech or AI flavor at high-growth, technically ambitious companies.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Modernized Merch Tools GA:** Led backend delivery for supplier bulk workflows across 10+ internal and external releases in an 11-month program; reached 7,000+ suppliers managing 82,000+ SKUs, with 90% of initiated content-update workflows completed.
- **Catalog modernization scale:** The program spanned 17 teams over 11 months, ran at a sub-1% error rate, and cut data-read latency 4x (~200ms -> ~50ms); the work was recognized company-wide by senior engineering leadership.
- **Generic Import-Export Platform:** Led platformization of the bulk-update engine into a configuration-driven, plug-and-play import-export platform, replacing 11 hardcoded parsers; adopted by 6 teams across 15+ workflows (10,000-20,000 rows/run) with zero core rework, eliminating duplicated bulk-processing builds; owned client-team onboarding and rollout end to end.
- **Workflow Orchestration:** Engineered asynchronous upload processing with signed GCS URLs, Pub/Sub, and SSE; implemented atomic status transitions and typed ack/nack handling on a Kubernetes fleet scaling from 8 to 16 pods, contributing to an under 1% GA error/failure rate.
- **Core catalog platform:** Own the core supplier catalog platform, powering product data (names, media, descriptions, attributes) surfaced to millions of Wayfair customers.
- **Mentoring:** Partnered with L2/L4 engineers on platform architecture and mentored incoming interns and contractors on system design and delivery standards.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Catalog Updates:** Designed and delivered a chunked, event-driven pipeline using GCP Pub/Sub, Datastore, and GraphQL mutations to remove an admin from the critical path, replacing an approximately 2-week ticket workflow with self-service updates in minutes for files of up to 10,000 rows.
- **Correctness Under Delivery Failure:** Designed persisted chunk-state aggregation that derives batch progress rather than incrementing counters, keeping orchestration correct under at-least-once delivery and duplicate result messages.
- **Fault Isolation and Scale:** Implemented row-level error handling and downloadable error reporting so one failed row affects 0.01% of a 10,000-row file rather than failing the entire batch; processor capacity scaled from 8 to 20 pods.
- **Distributed cron:** Built a Kubernetes-based distributed cron job, eliminating recurring record-processing failures across a multi-pod deployment by replacing Spring's native single-node scheduler with fault-tolerant distributed execution.
- **Exception handling:** Consolidated exception handling across three interdependent services into a single pattern, eliminating inconsistent failure paths and speeding up debugging for the team.
- **APIs:** Shipped REST and GraphQL endpoints for supplier catalog workflows and extracted reusable components, cutting duplicate code across services.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the PuzzleMe platform that cut internal business team setup time from 5-8 minutes to under 10 seconds (90%+ faster), giving sales a fast, demo-ready tool for live client showcases.
- The extension sped up client acquisition for the sales team and matched PuzzleMe's existing design language.

## Personal Projects

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): ingests, classifies and sizes signals from Telegram channels, then executes through a pluggable broker layer (live, paper, simulated) with trailing stop-loss strategies, a forced flat-exit scheduler, and a Telegram kill switch; runs in paper mode by default.
- Deployed on AWS EC2 with SSM-driven releases and Secrets Manager; durable audit trail and restart state in Postgres; Next.js operator dashboard.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily (S&P 500/400/600, NASDAQ 100, Nifty 500), scores conviction with a deterministic-plus-LLM pipeline (bounded Ollama batches), serves Excel exports through a FastAPI API, and publishes Telegram digests.
- Feeds Vantage through a documented advisory handoff contract; release scripts run lint and tests, build and push a container image, and deploy to EC2 through SSM with rollback.

## Technical Skills

- **Languages:** Java, Python, JavaScript
- **Backend & APIs:** Spring Boot, Project Reactor (WebFlux), Resilience4j, FastAPI, REST, GraphQL, Webhooks, Microservices
- **Cloud & Infrastructure:** GCP (Pub/Sub, Cloud Storage, Datastore), AWS (EC2, SSM, Secrets Manager), Docker, Kubernetes, Terraform
- **Data & Storage:** PostgreSQL, Firestore, Datastore, Supabase, pgvector
- **Engineering:** Event-Driven Architecture, Distributed Systems, Server-Sent Events, CI/CD, Git, Linux
- **ML & Other:** PyTorch, Chrome Extensions
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
