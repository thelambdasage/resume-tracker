# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

Tailored for Certa, Software Development Engineer II (SDE-2) Backend (LifeOS job 148).

## Summary

Backend Software Engineer who owns event-driven, distributed microservices from design through rollout at Wayfair, serving 7,000+ suppliers across 82,000+ SKUs at a sub-1% error rate.
Builds with Java/Spring Boot, PostgreSQL and Kubernetes at work, and Python, FastAPI, async Postgres and AWS in personal projects; strongest in asynchronous processing, reliability and platform engineering.

## Professional Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Modernized Merch Tools GA:** Led backend delivery for supplier bulk workflows across 10+ releases in an 11-month, 17-team program; reached 7,000+ suppliers managing 82,000+ SKUs at a sub-1% error rate and cut data-read latency 4x (~200ms to ~50ms).
- **Workflow Orchestration:** Engineered asynchronous upload processing with signed GCS URLs, Pub/Sub, and SSE; implemented atomic status transitions and typed ack/nack handling on a Kubernetes fleet scaling from 8 to 16 pods, contributing to an under 1% GA error/failure rate.
- **Generic Import-Export Platform:** Led platformization of the bulk-update engine into a configuration-driven import-export platform, replacing 11 hardcoded parsers; adopted by 6 teams across 15+ workflows (10,000-20,000 rows/run) with zero core rework; owned client-team onboarding and rollout end to end.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Catalog Updates:** Designed and delivered a chunked, event-driven pipeline using GCP Pub/Sub, Datastore, and GraphQL mutations, replacing an approximately 2-week ticket workflow with self-service updates in minutes for files of up to 10,000 rows.
- **Correctness Under Delivery Failure:** Designed persisted chunk-state aggregation that derives batch progress rather than incrementing counters, keeping orchestration correct under at-least-once delivery and duplicate result messages.
- **Reliability:** Built a Kubernetes-based distributed cron that eliminated recurring record-processing failures across a multi-pod deployment, and isolated failures to the row so one bad row affects 0.01% of a 10,000-row file instead of the whole batch.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the PuzzleMe platform that cut internal business team setup time from 5-8 minutes to under 10 seconds (90%+ faster), giving sales a demo-ready tool for live client showcases.

## Personal Projects

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Python/FastAPI service over Postgres that screens US and India index universes daily and scores conviction with a deterministic-plus-LLM pipeline; release scripts run lint and tests, build and push a container image, and deploy to AWS EC2 through SSM with rollback.

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Signal-driven NSE trading bot in Python with async Postgres and Docker: pluggable broker layer (live, paper, simulated), durable audit trail and restart state in Postgres, Telegram kill switch; on AWS EC2 with SSM releases and Secrets Manager.

## Technical Skills

- **Languages:** Python, Java, JavaScript
- **Backend & APIs:** FastAPI, Spring Boot, Project Reactor (WebFlux), Resilience4j, REST, GraphQL, Webhooks, Microservices
- **Data & Storage:** PostgreSQL, Supabase, Datastore, Firestore, pgvector
- **Cloud & Infrastructure:** AWS (EC2, SSM, Secrets Manager), GCP (Pub/Sub, Cloud Storage, Datastore), Docker, Kubernetes, Terraform
- **Engineering:** Event-Driven Architecture, Distributed Systems, Server-Sent Events, CI/CD, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
