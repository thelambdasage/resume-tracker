# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

Tailored for DoorDash, Software Engineer, Backend (Data Programs), Pune.

## Summary

Backend Software Engineer building production platforms in Java and Python: event-driven, distributed systems for high-volume catalog ingestion and import-export workflows.
At Wayfair, own the core supplier catalog platform, co-led a reusable import-export platform adopted by 6 teams, and cut data-read latency 4x.
Strongest in platform engineering, scalability, reliability and developer-facing tooling; uses AI coding tools across the development lifecycle.

## Professional Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Generic Import-Export Platform:** Led platformization of the bulk-update engine into a configuration-driven, plug-and-play platform, replacing 11 hardcoded parsers; adopted by 6 teams across 15+ workflows (10,000-20,000 rows/run) with zero core rework, eliminating duplicated bulk-processing builds; owned client-team onboarding and rollout end to end.
- **Catalog Platform at Scale:** Own the core supplier catalog platform powering product data for millions of customers; led backend delivery of Merch Tools GA across 10+ releases and 17 teams, reaching 7,000+ suppliers and 82,000+ SKUs at a sub-1% error rate.
- **Performance:** Cut data-read latency 4x (~200ms to ~50ms) in the catalog modernization program, with 90% of initiated content-update workflows completed.
- **Workflow Orchestration:** Engineered asynchronous upload processing with signed GCS URLs, Pub/Sub, and SSE; atomic status transitions and typed ack/nack handling on a Kubernetes fleet of 8 to 16 pods.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Catalog Pipeline:** Built a chunked, event-driven pipeline on GCP Pub/Sub, Datastore, and GraphQL, replacing a 2-week ticket workflow with self-service updates in minutes for files of up to 10,000 rows; processor capacity scaled from 8 to 20 pods.
- **Correctness Under Delivery Failure:** Designed persisted chunk-state aggregation that derives batch progress rather than incrementing counters, keeping orchestration correct under at-least-once delivery.
- **Reliability:** Built a Kubernetes-based distributed cron replacing Spring's single-node scheduler, eliminating recurring record-processing failures across a multi-pod deployment.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the PuzzleMe platform that cut internal business team setup time from 5-8 minutes to under 10 seconds (90%+ faster), giving sales a demo-ready tool for live client showcases.

## Personal Projects

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Daily screening of broad US and India index universes (S&P 500/400/600, NASDAQ 100, Nifty 500) with a deterministic-plus-LLM scoring pipeline in bounded batches; serves exports via a FastAPI API; release scripts run lint and tests, build a container and deploy to EC2 via SSM with rollback.

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities (Python, async Postgres, Docker): pluggable broker layer (live, paper, simulated), durable audit trail and restart state, and a kill switch; deployed on AWS EC2 with SSM releases and Secrets Manager.

## Technical Skills

- **Languages:** Java, Python, JavaScript
- **Backend & APIs:** Spring Boot, FastAPI, Project Reactor (WebFlux), Resilience4j, REST, GraphQL, Microservices
- **Data & Storage:** PostgreSQL, Datastore, Firestore, Supabase, pgvector
- **Cloud & Infrastructure:** GCP (Pub/Sub, Cloud Storage, Datastore), Kubernetes, Docker, Terraform, AWS (EC2, SSM, Secrets Manager)
- **Engineering:** Distributed Systems, Event-Driven Architecture, CI/CD, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
