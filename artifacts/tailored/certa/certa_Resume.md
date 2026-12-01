# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend software engineer in Python and Java who owns services from design through production. At Wayfair, owned the core supplier catalog platform serving millions of customers, built asynchronous event-driven services on GCP and Kubernetes backed by PostgreSQL, and scaled to 7,000+ suppliers at a sub-1% error rate. Experienced in REST API design, fault-tolerant processing, and mentoring engineers.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- Own the core supplier catalog platform, powering product data - names, media, descriptions, attributes - surfaced to millions of Wayfair customers.
- Engineered asynchronous upload processing with signed **GCS** URLs, **Pub/Sub**, and **SSE**, with atomic status transitions and typed **ack/nack** handling on a **Kubernetes fleet scaling from 8 to 16 pods**.
- Core infrastructure contributed to a **17-team, 11-month** catalog modernization scaling to **7,000+ suppliers** and **82,000+ SKUs** at a sub-1% error rate, cutting data-read latency **4x** (~200ms → ~50ms); recognized company-wide by senior engineering leadership.
- Partnered with L2/L4 engineers on platform architecture and mentored incoming interns and contractors on system design and delivery standards.

### Software Engineer Intern - Wayfair
Bengaluru, India | Jan 2025 -- Jun 2025

- Shipped **REST and GraphQL** endpoints for supplier catalog workflows and extracted reusable components, cutting duplicate code across services.
- Consolidated exception handling across three interdependent services into a single pattern, eliminating inconsistent failure paths and speeding up debugging for the team.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Built a Chrome extension for the **PuzzleMe** platform that reduced internal business team setup time from 5--8 minutes to under 10 seconds, a **90%+ workflow efficiency improvement**, enabling faster client-facing demos for the sales team.

## Personal Projects

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): classifies and sizes signals and executes through a pluggable broker layer (live, paper, simulated) with trailing stop-loss strategies, a forced flat-exit scheduler, and a Telegram kill switch; deployed on **AWS EC2** with **SSM** releases and **Secrets Manager**; paper mode by default.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily (S&P 500/400/600, NASDAQ 100, Nifty 500), scores conviction with a deterministic-plus-**LLM** pipeline, and serves Excel exports via a **FastAPI** API; feeds Vantage through an advisory handoff contract and ships to **EC2** through **SSM** with rollback.


## Technical Skills

- **Languages:** Python, Java, JavaScript
- **Backend & APIs:** FastAPI, REST, GraphQL, Spring Boot, Microservices
- **Databases:** PostgreSQL, Firestore, Datastore, pgvector
- **Cloud & Messaging:** AWS (EC2, SSM, Secrets Manager), GCP (Pub/Sub, Cloud Storage), Docker, Kubernetes, Terraform
- **Tools:** Git, Linux, Chrome Extensions, PyTorch
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Aug 2025
