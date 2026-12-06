# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend-leaning engineer in Java and Python turning business requirements into reliable workflow software. At Wayfair, delivered supplier bulk-update workflows for 7,000+ suppliers and a configuration-driven import-export platform adopted by 6 teams, owning rollout to client teams. Also builds LLM-assisted pipelines and a JavaScript Chrome extension.

## Experience

### Software Engineer - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- **Modernized Merch Tools GA:** Led backend delivery for supplier bulk workflows across **10+** releases in an **11-month** program; reached **7,000+ suppliers** managing **82,000+ SKUs**, with **90%** of initiated content-update workflows completed and data-read latency cut **4x**.
- **Generic Import-Export Platform:** Led platformization of the bulk-update engine into a configuration-driven import-export platform, replacing **11 hardcoded parsers**; adopted by **6 teams** across **15+ workflows** with zero core rework, with end-to-end ownership of client-team onboarding and rollout.
- **Workflow Orchestration:** Engineered asynchronous upload processing with signed **GCS** URLs, **Pub/Sub**, and **SSE**; implemented atomic status transitions and typed **ack/nack** handling on a **Kubernetes fleet scaling from 8 to 16 pods**, contributing to an **under 1%** GA error/failure rate.

### Software Engineer Intern - Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jan 2025 -- Jun 2025

- **Bulk Catalog Updates:** Designed and delivered a chunked, event-driven pipeline using **GCP Pub/Sub**, **Datastore**, and **GraphQL** mutations, replacing an approximately **2-week** ticket workflow with self-service updates in minutes for files of up to **10,000 rows**.
- **REST and GraphQL APIs:** Shipped **REST and GraphQL** endpoints for supplier catalog workflows and extracted reusable components, cutting duplicate code across services.
- **Unified Exception Handling:** Consolidated exception handling across three interdependent services into a single pattern, eliminating inconsistent failure paths and speeding up debugging.

### Software Engineer Intern - Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Developed a Chrome extension for the **PuzzleMe** platform that cut internal business team setup time from **5--8 minutes to under 10 seconds** (**90%+** faster), giving sales a demo-ready tool for live client showcases.

## Personal Projects

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily, scores conviction with a deterministic-plus-**LLM** pipeline, serves Excel exports via **FastAPI**, and feeds Vantage through an advisory handoff contract; ships to **EC2** via **SSM**.

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): pluggable broker layer (live, paper, simulated), trailing stop-loss strategies, forced flat-exit scheduler, Telegram kill switch, and durable audit trail and restart state in **Postgres**; deployed on **AWS EC2** with **SSM** releases and **Secrets Manager**.

## Technical Skills

- **Languages:** Java, Python, JavaScript
- **Backend & APIs:** Spring Boot, REST, GraphQL, FastAPI, Project Reactor (WebFlux), Resilience4j
- **Databases:** SQL (PostgreSQL), NoSQL (Firestore, Datastore), pgvector
- **Cloud & Infrastructure:** GCP (Pub/Sub, Cloud Storage), AWS (EC2, SSM), Kubernetes, Docker, CI/CD, Git, Linux
- **AI Tools:** Cursor (ideation, RFC creation), Claude (technical documentation), Devin Cloud (bug-hunting and PagerDuty first-responder automations)

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Jul 2025
