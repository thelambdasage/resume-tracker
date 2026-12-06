# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend engineer building reliable distributed systems in Java and Python. At Wayfair, kept a Pub/Sub-based orchestration layer correct under at-least-once delivery on a Kubernetes fleet, and built a distributed cron job that replaced a single-node scheduler. Debugs production failures to root cause and partners with senior engineers on design.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Workflow Orchestration:** Engineered asynchronous upload processing with signed **GCS** URLs, **Pub/Sub**, and **SSE**; implemented atomic status transitions and typed **ack/nack** handling on a **Kubernetes fleet scaling from 8 to 16 pods**, contributing to an **under 1%** GA error/failure rate.
- **Modernized Merch Tools GA:** Led backend delivery for supplier bulk workflows across **10+** releases in an **11-month** program; reached **7,000+ suppliers** managing **82,000+ SKUs**, with **90%** of initiated content-update workflows completed and data-read latency cut **4x**.
- **Engineering Partnership:** Partnered with L2/L4 engineers on platform architecture and mentored incoming interns and contractors on system design and delivery standards.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Distributed Cron:** Built a **Kubernetes**-based distributed cron job, eliminating recurring record-processing failures across a multi-pod deployment by replacing Spring's native single-node scheduler with fault-tolerant distributed execution.
- **Correctness Under Delivery Failure:** Designed persisted chunk-state aggregation that derives batch progress rather than incrementing counters, keeping orchestration correct under **at-least-once** delivery and duplicate result messages.
- **Fault Isolation and Scale:** Implemented row-level error handling and downloadable error reporting so one failed row affects **0.01%** of a 10,000-row file rather than failing the entire batch; processor capacity scaled from **8 to 20 pods**.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the **PuzzleMe** platform that cut internal business team setup time from **5--8 minutes to under 10 seconds** (**90%+** faster), giving sales a demo-ready tool for live client showcases.

## Personal Projects

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): pluggable broker layer (live, paper, simulated), trailing stop-loss strategies, forced flat-exit scheduler, Telegram kill switch, and durable audit trail and restart state in **Postgres**; deployed on **AWS EC2** with **SSM** releases and **Secrets Manager**.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily, scores conviction with a deterministic-plus-**LLM** pipeline, serves Excel exports via **FastAPI**, and feeds Vantage through an advisory handoff contract; ships to **EC2** via **SSM**.

## Technical Skills

- **Languages:** Java, Python, JavaScript
- **Distributed Systems:** Event-Driven Architecture, Asynchronous Processing, Distributed Systems, GCP Pub/Sub, Server-Sent Events
- **Backend & APIs:** Spring Boot, REST, GraphQL, Project Reactor (WebFlux), Resilience4j, FastAPI
- **Databases:** SQL (PostgreSQL), Firestore, Datastore, Supabase
- **Cloud & Infrastructure:** Kubernetes, Docker, GCP (Pub/Sub, Cloud Storage), AWS (EC2, SSM, Secrets Manager), Terraform, CI/CD, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
