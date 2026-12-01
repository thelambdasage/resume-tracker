# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend software engineer building REST and GraphQL APIs and event-driven services on queues and event streams (GCP Pub/Sub), Kubernetes, and PostgreSQL. At Wayfair, co-led a company-wide import-export platform adopted across teams and helped scale a catalog serving 7,000+ suppliers while cutting data-read latency 4x. Strong on testing, reliability, and shipping features end to end; also built a JavaScript Chrome extension and developer-facing tooling.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- Engineered asynchronous upload processing with signed **GCS** URLs, **Pub/Sub**, and **SSE**, with atomic status transitions and typed **ack/nack** handling on a **Kubernetes fleet scaling from 8 to 16 pods**.
- Designed a **plug-and-play** ingestion pipeline underpinning Wayfair's company-wide **Generic Import-Export Platform**, onboarding **4--5 teams** across **4 production workflows** (**10,000--20,000 rows/run**) with zero core rework and replacing **11 hardcoded parsers**, eliminating duplicated bulk-processing builds organisation-wide.
- Core infrastructure contributed to a **17-team, 11-month** catalog modernization scaling to **7,000+ suppliers** and **82,000+ SKUs** at a sub-1% error rate, cutting data-read latency **4x** (~200ms → ~50ms); recognized company-wide by senior engineering leadership.

### Software Engineer Intern - Wayfair
Bengaluru, India | Jan 2025 -- Jun 2025

- Shipped **REST and GraphQL** endpoints for supplier catalog workflows and extracted reusable components, cutting duplicate code across services.
- Built a **Kubernetes-based distributed cron job**, eliminating recurring record-processing failures across a multi-pod deployment by replacing Spring's native single-node scheduler with fault-tolerant distributed execution.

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

- **Languages:** JavaScript, Java, Python
- **APIs & Developer Tooling:** REST, GraphQL, Spring Boot, FastAPI, Chrome Extensions
- **Queues & Event Streams:** GCP Pub/Sub, Server-Sent Events, Event-Driven Architecture
- **Databases & Storage:** PostgreSQL, Firestore, Datastore, pgvector
- **Infrastructure:** Kubernetes, Docker, GCP, AWS (EC2, SSM), Terraform, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Aug 2025
