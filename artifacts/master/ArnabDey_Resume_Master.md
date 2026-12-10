# Arnab Dey

Bengaluru, India | (+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

This is the fact library: every true bullet, metric and skill, merged from the resume-tracker master and the SDE Roles base on 2026-12-03.
It is longer than one page on purpose.
`ArnabDey_Resume_Master.tex` is the comprehensive master resume built from it (may exceed one page).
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

Source: STAR Project Excerpts - Merch Tools & Catalog Platform (prod BigQuery and Datadog, to 2026-12-09).
Counts may be rounded up; success rates and uptime stay exact.

- **Import-Export Platform:** Replaced per-team file pipelines with one config-driven upload/import/export platform (3 services: UCS, ICS, ECS); runs 33 workflows for 8 teams and 7,000+ suppliers, 29.4M items across 114K imports at 98.1% success and 99.9% uptime.
  - Extra facts: 2,656 suppliers and 645 employees as direct users; 39M rows / 121K files in 30 days; 1.12M webhooks in 30 days; 15 registered domain import types; zero-downtime phased status migration; 103 tickets, ~82 merged PRs; error-file workbooks, signed URLs, stuck-upload reconciliation cron, Datadog dashboards and monitors.
- **Materials & Samples:** Built the GraphQL catalog write layer for materials and samples, moving 75-90% of supplier association tickets to self-service; 4.4K bulk associations in 2 months, 25.5K items at 97.5% success, backing a $106M 5-year revenue case.
  - Extra facts: 433+ suppliers on bulk imports; 223 suppliers taking write actions in UI; 17.9K write mutations in 30 days at 99.996% success; sample creation orchestrated into PA 2.0; UAT lead and knowledge-transfer owner; 41 tickets, ~68 merged PRs.
- **Domain Bulk Workflows:** Shipped 20 bulk workflows on the platform (variant grouping, consolidations, part-level copy); 107K imports, 32.1M items, 97.7% success across 3,680 consolidation runs.
  - Extra facts: 81+ tickets; raised import cap from 1,000 to 10,000 rows; consolidation hops under 0.3 s p95 per hop; variant grouping 99.9% item success; fixed 6K+ row and 500+ variant exports; addresses duplicate listings (-11% CVR, +8% exit rate).
- **Modernized Merch Tools GA:** 11-month, 17-team program, 10+ releases; 7,000+ suppliers, 82,000+ SKUs; 90% of content-update workflows completed; sub-1% error rate; data-read latency cut 4x (~200ms -> ~50ms).
- **Observability:** Decorator-based custom-metrics framework across 4 services (reactive-aware in BUPS), Datadog monitors, 100% prod APM trace sampling.
- **Mentoring:** Partnered with L2/L4 engineers on platform architecture and mentored interns and contractors.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Update Engine:** Replaced synchronous writes timing out on 21-27% of submissions with an async chunked engine (Pub/Sub, Datastore); 1.19M batches, 5.4M chunks, peak 142K chunks/day, 0 failed batches, 99.996% write success.
  - Extra facts: Built BMS/BUPS lifecycle APIs (initiate, populate, status) from scratch; 32 MB payloads split into 512 KB chunks; 31.9M items at 98.1% success; replaced ~2-week admin ticket workflow with self-service in minutes; old path capped at 500 rows per file; end-to-end tracking IDs across async hops.
- **Delivery Correctness:** Derived batch progress from persisted chunk state instead of counters, staying correct under at-least-once delivery and duplicate messages.
- **Fault Isolation:** Row-level error handling and downloadable error reports; one bad row affects 0.01% of a 10K-row file, not the batch; scaled processors 8 to 20 pods.
- **Distributed Cron:** Replaced Spring's single-node scheduler with a Kubernetes distributed cron, ending recurring record-processing failures across pods.
- **Exception Handling:** Unified exception handling across 3 services into one pattern.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- **PuzzleMe Extension:** Developed a Chrome extension for the PuzzleMe platform that cut internal business team setup time from 5-8 minutes to under 10 seconds (90%+ faster), giving sales a fast, demo-ready tool for live client showcases.
  - Extra facts: The extension sped up client acquisition for the sales team and matched PuzzleMe's existing design language.

## Projects

### Vantage | Algorithmic Trading Platform
Python, Go, gRPC, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

Source: STAR Project Excerpts - Vantage Algorithmic Trading Platform (prod Supabase, to 2026-12-09).
Do not claim a hard 1.5% loss bound, a positive P&L result, or live OLS latency numbers.

- **Risk & Exit Engine:** Replayed 59 trades on 1-min candles to set a 1.5% loss cap and profit lock; profit lock is the top exit (+Rs 1.86L, 133 trades); broker stop made sole loss-exit owner, removing a double-exit race.
  - Extra facts: 463 loss_cap decisions; time exits at 5 and 20 min; pluggable exit controller (legacy, shadow, adaptive) running in shadow with 484 decisions; 2R/4R partial-exit profile; 3 s stop watchdog.
- **Signal Pipeline:** 5.3K signals in 53 days from 2 Telegram channels; consensus and conflict scoring accepts 31.8%, every rejection logged across 11 reasons.
  - Extra facts: retired a relay hop for a direct Unix-socket ingress; fire-and-forget Loki tracing; per-channel parsers to 6 canonical tiers; NSE-first, BSE-fallback symbol resolution; 6.5 bps mean entry slippage.
- **Multi-Tenant Trading:** 3 tenants, 579 trades in 36 days; 8 preflight gates for paper-to-live, per-tenant kill switches, net P&L reconciled to Kite contract notes.
  - Extra facts: versioned config-bank overlay with dynamic reload and audit trail; 46 daily loss-breaker trips, 90 kill-switch decisions; peak 105 trades/day; ~700 commits since Jun 2026.
- **Order Lifecycle Service:** Designed a single-writer Go service over gRPC; shipped in 3 slices with latency histograms, dead-man watchdog and Grafana dashboards; deployed via EC2, SSM, Secrets Manager.
  - Extra facts: separate Go market-feed daemon; Python gRPC funds/margin service live for 3 tenants; engine split into 5 modules; Next.js operator dashboard.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- **Market Screener:** Market-intelligence layer for US and India equities: screens broad index universes daily (S&P 500/400/600, NASDAQ 100, Nifty 500), scores conviction with a deterministic-plus-LLM pipeline (bounded Ollama batches), serves Excel exports through a FastAPI API, and publishes Telegram digests.
  - Extra facts: Screens 2,000+ stocks daily. Feeds Vantage through a documented advisory handoff contract; release scripts run lint and tests, build and push a container image, and deploy to EC2 through SSM with rollback.

## Technical Skills

Tailored resumes drop Resilience4j, pgvector and PyTorch (not backed by the STAR excerpts) unless a posting asks for them.

- **Languages:** Java, Python, Go, SQL, JavaScript
- **Backend & APIs:** Spring Boot, Project Reactor (WebFlux), Resilience4j, FastAPI, REST, GraphQL, gRPC, Webhooks, Microservices
- **Cloud & Infrastructure:** GCP (Pub/Sub, Cloud Storage, Workflows, Datastore), AWS (EC2, SSM, Secrets Manager), Kubernetes, Docker, Terraform
- **Data & Storage:** PostgreSQL, Cloud SQL, Datastore, Firestore, BigQuery, Supabase, pgvector, Liquibase
- **Observability:** Datadog (APM, custom metrics, monitors), Grafana, Loki, Distributed Tracing
- **Engineering:** Event-Driven Architecture, Distributed Systems, Asynchronous Processing, Server-Sent Events, CI/CD, Git, Linux
- **Frontend & Other:** Next.js, Chrome Extensions, PyTorch
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
