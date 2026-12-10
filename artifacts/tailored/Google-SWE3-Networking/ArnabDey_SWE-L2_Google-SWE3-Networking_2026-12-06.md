# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 - Present

- **Import-Export Platform:** Replaced per-team file pipelines with one config-driven upload/import/export platform (3 services on Kubernetes, Cloud SQL); 33 workflows, 8 teams, 7,000+ suppliers; 29.4M items over 114K imports at 98.1% success, 99.9% uptime.
- **Observability:** Built a decorator-based metrics framework across 4 services (metrics, tracing, alerting), Datadog dashboards and monitors, 100% prod trace sampling.
- **Merch Tools Modernization:** Backend delivery across 10+ releases of an 11-month, 17-team program (performance, reliability); 82,000+ SKUs, 90% workflow completion, read latency cut 4x (200ms to 50ms).
- **Domain Bulk Workflows:** Shipped 20 bulk workflows on the platform (variant grouping, consolidations, part-level copy); 107K imports, 32.1M items, 97.7% success over 3,680 consolidation runs.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 - Jun 2025

- **Bulk Update Engine:** Replaced synchronous writes timing out on 21-27% of submissions with an async chunked engine (event-driven, Pub/Sub queues); 1.19M batches, 5.4M chunks, peak 142K chunks/day, 0 failed batches, 99.996% write success.
- **Delivery Correctness:** Derived batch progress from persisted chunk state, not counters (idempotent aggregation), staying correct under at-least-once delivery and duplicate messages.
- **Distributed Cron:** Replaced Spring's single-node scheduler with a Kubernetes distributed cron (leader-safe execution), ending recurring record-processing failures across pods.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 - Aug 2024

- **PuzzleMe Extension:** Built a JavaScript Chrome extension for live sales demos; setup time cut from 5-8 min to under 10 s (90%+ faster).

## Projects

### Vantage | Algorithmic Trading Platform
Python, Go, gRPC, Postgres, Docker, AWS | Jun 2026 - Present

- **Order Lifecycle Service:** Designed a single-writer Go service over gRPC (Unix socket); shipped in 3 slices with latency histograms, dead-man watchdog, Grafana dashboards.
- **Risk & Exit Engine:** Replayed 59 trades on 1-min candles to set a 1.5% loss cap and profit lock (data-backed); profit lock is the top exit (+Rs 1.86L, 133 trades); broker stop made sole loss-exit owner.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM, AWS | Aug 2026 - Present

- **Market Screener:** Screens 2,000+ US and India equities daily (Docker, EC2 via SSM with rollback); deterministic plus LLM (Ollama) conviction scoring, FastAPI exports, Telegram digests.

## Technical Skills

- **Languages:** Java, Python, Go, JavaScript, SQL
- **Backend & APIs:** gRPC, Spring Boot, WebFlux, FastAPI, REST, GraphQL, Webhooks, Microservices
- **Cloud & Infrastructure:** Kubernetes, GCP (Pub/Sub, GCS, Workflows), AWS (EC2, SSM), Docker, Terraform
- **Engineering:** Distributed Systems, Event-Driven Architecture, Async Processing, SSE, CI/CD, Git, Linux
- **Data & Storage:** PostgreSQL, Cloud SQL, Datastore, Firestore, BigQuery, Supabase, Liquibase
- **Observability:** Datadog, Grafana, Loki, Distributed Tracing, Custom Metrics
- **AI Tools:** Cursor (ideation, RFCs), Claude (docs), Devin (bug-hunting, PagerDuty automation)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
