# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend software engineer in Java and Python building distributed data pipelines and platform infrastructure at scale. At Wayfair, co-led a company-wide import-export platform adopted across teams, helped scale a catalog to 7,000+ suppliers and 82,000+ SKUs at a sub-1% error rate, and cut data-read latency 4x. Focused on reliability, fault tolerance, and operational tooling, with daily use of AI coding tools across design, coding, and incident response.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- Core infrastructure contributed to a **17-team, 11-month** catalog modernization scaling to **7,000+ suppliers** and **82,000+ SKUs** at a sub-1% error rate, cutting data-read latency **4x** (~200ms → ~50ms); recognized company-wide by senior engineering leadership.
- Engineered asynchronous upload processing with signed **GCS** URLs, **Pub/Sub**, and **SSE**, with atomic status transitions and typed **ack/nack** handling on a **Kubernetes fleet scaling from 8 to 16 pods**.
- Designed a **plug-and-play** ingestion pipeline underpinning Wayfair's company-wide **Generic Import-Export Platform**, onboarding **4--5 teams** across **4 production workflows** (**10,000--20,000 rows/run**) with zero core rework and replacing **11 hardcoded parsers**, eliminating duplicated bulk-processing builds organisation-wide.

### Software Engineer Intern - Wayfair
Bengaluru, India | Jan 2025 -- Jun 2025

- Built a **Kubernetes-based distributed cron job**, eliminating recurring record-processing failures across a multi-pod deployment by replacing Spring's native single-node scheduler with fault-tolerant distributed execution.
- Consolidated exception handling across three interdependent services into a single pattern, eliminating inconsistent failure paths and speeding up debugging for the team.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Built a Chrome extension for the **PuzzleMe** platform that reduced internal business team setup time from 5--8 minutes to under 10 seconds, a **90%+ workflow efficiency improvement**, enabling faster client-facing demos for the sales team.

## Personal Projects

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily (S&P 500/400/600, NASDAQ 100, Nifty 500), scores conviction with a deterministic-plus-**LLM** pipeline, and serves Excel exports via a **FastAPI** API; feeds Vantage through an advisory handoff contract and ships to **EC2** through **SSM** with rollback.

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): classifies and sizes signals and executes through a pluggable broker layer (live, paper, simulated) with trailing stop-loss strategies, a forced flat-exit scheduler, and a Telegram kill switch; deployed on **AWS EC2** with **SSM** releases and **Secrets Manager**; paper mode by default.


## Technical Skills

- **Languages:** Java, Python, JavaScript
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)
- **Backend & APIs:** Spring Boot, FastAPI, REST, GraphQL
- **Data & Storage:** PostgreSQL, Firestore, Datastore, GCS, pgvector
- **Platform & Reliability:** Distributed Systems, Event-Driven Architecture, GCP Pub/Sub, Kubernetes, Docker, AWS EC2, Terraform
- **Tools:** Git, Linux, PyTorch

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Aug 2025
