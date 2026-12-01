# Arnab Dey

(+91)-7359764705 | dey.arnab@proton.me | linkedin.com/in/dey-arnab

## Summary

Backend software engineer with experience designing distributed data pipelines and platform infrastructure at scale.
At Wayfair, built a resilient supplier catalog ingestion system serving millions of customers, and co-led the platformization of a company-wide import-export infrastructure now adopted by multiple teams across the organization.
Passionate about systems that are generic, extensible, and resilient by design.
Targeting backend, platform, or infrastructure roles with a deep-tech or AI flavor at high-growth, technically ambitious companies.

## Experience

### Software Engineer — Wayfair | Merch Tools, Catalog Experience
Bengaluru, India | Jul 2025 -- Present

- Own the core supplier catalog platform, powering product data — names, media, descriptions, attributes — surfaced to millions of Wayfair customers.
- Designed a plug-and-play ingestion pipeline underpinning Wayfair's company-wide Generic Import-Export Platform, onboarding 4--5 teams across 4 production workflows (10,000--20,000 rows/run) with zero core rework, eliminating duplicated bulk-processing builds organisation-wide.
- Core infrastructure contributed to a 17-team, 11-month catalog modernization scaling to 7,000+ suppliers and 82,000+ SKUs at a sub-1% error rate, cutting data-read latency 4x (~200ms → ~50ms); recognized company-wide by senior engineering leadership.
- Partnered with L2/L4 engineers on platform architecture and mentored incoming interns and contractors on system design and delivery standards.

### Software Engineer Intern — Wayfair
Bengaluru, India | Jan 2025 -- Jun 2025

- Consolidated exception handling across three interdependent services into a single pattern, eliminating inconsistent failure paths and speeding up debugging for the team.
- Built a Kubernetes-based distributed cron job, eliminating recurring record-processing failures across a multi-pod deployment by replacing Spring's native single-node scheduler with fault-tolerant distributed execution.
- Shipped REST and GraphQL endpoints for supplier catalog workflows and extracted reusable components, cutting duplicate code across services.

### Software Engineer Intern — Amuse Labs
Bengaluru, India | May 2024 -- Aug 2024

- Built a Chrome extension for the PuzzleMe platform that reduced internal business team setup time from 5--8 minutes to under 10 seconds — a 90%+ workflow efficiency improvement — enabling significantly faster client-facing demonstrations.

## Personal Projects

### Vantage | Algorithmic Trading Bot
Python, Postgres/Supabase, Docker, AWS | Jun 2026 -- Present

- Telegram-signal-driven trading bot for NSE equities via Zerodha Kite (Python, async Postgres, Docker): pluggable broker layer (live, paper, simulated), trailing stop-loss strategies, forced flat-exit scheduler, and Telegram kill switch; deployed on **AWS EC2** with **SSM** releases and **Secrets Manager**.

### Meridian | Market Intelligence
Python, FastAPI, Postgres, LLM scoring, AWS | Aug 2026 -- Present

- Market-intelligence layer for US and India equities: screens broad index universes daily, scores conviction with a deterministic-plus-**LLM** pipeline, serves Excel exports via **FastAPI**, and feeds Vantage through an advisory handoff contract; ships to **EC2** via **SSM**.

## Technical Skills

- **Languages:** Java, JavaScript, Python
- **Frameworks & Technologies:** Spring Boot, FastAPI, PyTorch, Docker, Kubernetes, AWS (EC2, SSM)
- **Databases & APIs:** PostgreSQL, Firestore, pgvector, REST, GraphQL
- **Tools & Platforms:** Git, Linux, Chrome Extensions

## Education

### Plaksha University
Mohali, India | BTech in Computer Science & Artificial Intelligence | CGPA: 8.44/10 | Aug 2025
