# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

Tailored for: Postman, Software Engineer (Workspaces), LifeOS job 149.

## Summary

Backend Software Engineer building production REST and GraphQL APIs and event-driven services on PostgreSQL, Pub/Sub, and Kubernetes.
At Wayfair, co-led a company-wide import-export platform adopted by 6 teams, and shipped supplier tools used by 7,000+ suppliers at a sub-1% error rate.
Strongest in reliability, asynchronous processing, platform engineering, and developer-facing infrastructure that is generic, extensible, and resilient by design.

## Professional Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Generic Import-Export Platform:** Led platformization of the bulk-update engine into a configuration-driven, plug-and-play platform, replacing 11 hardcoded parsers; adopted by 6 teams across 15+ workflows (10,000-20,000 rows/run) with zero core rework; owned client-team onboarding and rollout end to end.
- **Modernized Merch Tools GA:** Led backend delivery for supplier bulk workflows across 10+ releases in an 11-month, 17-team program; reached 7,000+ suppliers managing 82,000+ SKUs at a sub-1% error rate, and cut data-read latency 4x (~200ms to ~50ms).
- **Workflow Orchestration:** Engineered asynchronous upload processing with signed GCS URLs, Pub/Sub, and SSE; implemented atomic status transitions and typed ack/nack handling on a Kubernetes fleet scaling from 8 to 16 pods, contributing to an under 1% GA error/failure rate.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Catalog Updates:** Designed a chunked, event-driven pipeline using GCP Pub/Sub, Datastore, and GraphQL mutations, replacing an approximately 2-week ticket workflow with self-service updates in minutes for files of up to 10,000 rows; shipped REST and GraphQL endpoints for catalog workflows.
- **Correctness Under Delivery Failure:** Designed persisted chunk-state aggregation that derives batch progress rather than incrementing counters, keeping orchestration correct under at-least-once delivery and duplicate result messages.
- **Distributed Cron:** Built a Kubernetes-based distributed cron job that replaced Spring's single-node scheduler with fault-tolerant execution, eliminating recurring record-processing failures across a multi-pod deployment.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the PuzzleMe platform that cut internal business team setup time from 5-8 minutes to under 10 seconds (90%+ faster), giving sales a demo-ready tool for live client showcases.

## Personal Projects

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Screens US and India index universes daily, scores conviction with a deterministic-plus-LLM pipeline, and serves exports through a FastAPI API; release scripts run lint and tests, push a container image, and deploy to AWS EC2 via SSM with rollback.

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Signal-driven trading bot for NSE equities via Zerodha Kite with a pluggable broker layer (live, paper, simulated) and a kill switch; durable audit trail and restart state in Postgres, Docker on EC2 with Secrets Manager, and a Next.js operator dashboard.

## Technical Skills

- **Languages:** Java, JavaScript, Python
- **Backend & APIs:** REST, GraphQL, Webhooks, Microservices, Spring Boot, Project Reactor (WebFlux), Resilience4j, FastAPI
- **Cloud & Infrastructure:** AWS (EC2, SSM, Secrets Manager), Kubernetes, Docker, GCP (Pub/Sub, Cloud Storage, Datastore), Terraform
- **Data & Storage:** PostgreSQL, Supabase, Firestore, Datastore, pgvector
- **Engineering:** Event-Driven Architecture, Distributed Systems, Server-Sent Events, CI/CD, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
