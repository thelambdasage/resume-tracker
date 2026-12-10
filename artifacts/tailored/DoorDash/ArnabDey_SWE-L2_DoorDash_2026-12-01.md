# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

Tailored for DoorDash, Software Engineer, Backend (Data Programs), Pune.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 - Present

- **Import-Export Platform:** Replaced per-team file pipelines with one config-driven upload/import/export platform (3 services, self-serve onboarding via config); 33 workflows, 8 teams, 7,000+ suppliers; 29.4M items over 114K imports at 98.1% success, 99.9% uptime.
- **Domain Bulk Workflows:** Shipped 20 bulk workflows on the platform (consolidations, variant grouping, data validation at scale); 107K imports, 32.1M items, 97.7% success over 3,680 consolidation runs.
- **Materials & Samples:** Built the GraphQL catalog write layer (materials, samples), moving 75-90% of supplier tickets to self-service; 4.4K bulk associations in 2 months, 25.5K items at 97.5% success, backing a $106M 5-year revenue case.
- **Observability:** Built a decorator-based metrics framework across 4 services (reactive-aware for WebFlux), Datadog dashboards and monitors, 100% prod trace sampling.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 - Jun 2025

- **Bulk Update Engine:** Replaced synchronous writes timing out on 21-27% of submissions with an async chunked engine (event-driven, Pub/Sub queues); 1.19M batches, 5.4M chunks, peak 142K chunks/day, 0 failed batches, 99.996% write success.
- **Delivery Correctness:** Derived batch progress from persisted chunk state, not counters (idempotent aggregation), staying correct under at-least-once delivery and duplicate messages.
- **Fault Isolation:** Row-level error handling and downloadable error reports (failure recovery); one bad row affects 0.01% of a 10K-row file; scaled processors 8 to 20 pods.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 - Aug 2024

- **PuzzleMe Extension:** Built a JavaScript Chrome extension for live sales demos; setup time cut from 5-8 min to under 10 s (90%+ faster).

## Projects

### Vantage | Algorithmic Trading Platform
Python, Go, gRPC, Postgres, Docker, AWS | Jun 2026 - Present

- **Signal Pipeline:** 5.3K signals in 53 days from 2 Telegram channels (Python, Postgres audit trail); consensus scoring accepts 31.8%, every rejection logged across 11 reasons.
- **Risk & Exit Engine:** Replayed 59 trades on 1-min candles to set a 1.5% loss cap and profit lock (data-backed); profit lock is the top exit (+Rs 1.86L, 133 trades); broker stop made sole loss-exit owner.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM, AWS | Aug 2026 - Present

- **Market Screener:** Screens 2,000+ US and India equities daily (Python, Postgres); deterministic plus LLM (Ollama) conviction scoring, FastAPI exports, Telegram digests.

## Technical Skills

- **Languages:** Java, Python, JavaScript, Go, SQL
- **Cloud & Infrastructure:** GCP (Pub/Sub, GCS, Workflows), Kubernetes, AWS (EC2, SSM), Docker, Terraform
- **Engineering:** Event-Driven Architecture, Distributed Systems, Async Processing, SSE, CI/CD, Git, Linux
- **Data & Storage:** PostgreSQL, Cloud SQL, Datastore, Firestore, BigQuery, Supabase, Liquibase
- **Backend & APIs:** Spring Boot, WebFlux, FastAPI, REST, GraphQL, gRPC, Webhooks, Microservices
- **Observability:** Datadog, Grafana, Loki, Distributed Tracing, Custom Metrics
- **AI Tools:** Cursor (ideation, RFCs), Claude (docs), Devin (bug-hunting, PagerDuty automation)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
