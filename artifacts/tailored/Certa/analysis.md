# Analysis - Certa, Software Development Engineer II (SDE-2) Backend

## Match level

**Medium.**
Level, years, remote-India setup and the backend/microservices/reliability shape fit well.
The stack is the gap: Certa is Python/Django-first on AWS, while Arnab's production work is Java/Spring Boot on GCP, with Python, Postgres and AWS coming from personal projects.

## Requirements Arnab meets

| Requirement | Evidence from the master library |
| --- | --- |
| 2+ years backend | Wayfair intern from Jan 2025, full-time from Jul 2025: about 2 years of backend work. |
| Python | Vantage (Python, async Postgres, Docker) and Meridian (Python, FastAPI, Postgres). |
| Own services from architecture to production | Led backend delivery of Merch Tools GA across 10+ releases; owns the core supplier catalog platform; led platformization of the import-export platform with end-to-end onboarding and rollout. |
| PostgreSQL | PostgreSQL in skills; async Postgres audit trail and restart state in Vantage; Postgres-backed Meridian. |
| Performance | Data-read latency cut 4x (~200ms -> ~50ms) in catalog modernization. |
| Microservices, scaling under load | Kubernetes fleet scaled 8 -> 16 pods; processor capacity 8 -> 20 pods; files of 10,000-20,000 rows per run. |
| AWS deployment and CI/CD | EC2, SSM-driven releases and Secrets Manager for Vantage and Meridian; Meridian release scripts run lint and tests, build and push a container image, deploy with rollback. |
| Async / queue-based processing (SQS/SNS analogue) | GCP Pub/Sub pipelines with typed ack/nack and correctness under at-least-once delivery. |
| Reliability and incident prevention | Sub-1% GA error rate; distributed cron eliminating recurring record-processing failures; consolidated exception handling across three services; Devin Cloud PagerDuty first-responder automations. |
| Design docs and stakeholder communication | Cursor used for RFC creation; Claude for technical docs; partnered with L2/L4 engineers on architecture; program across 17 teams. |

## Honest gaps

- **Django / Django REST Framework:** not in the library. Nearest is FastAPI (Meridian) and Spring Boot. This is the headline ask, so expect a screen on it.
- **Production Python:** Python work is personal projects; production services are Java.
- **AWS breadth:** library AWS is only EC2, SSM and Secrets Manager. No ECS, Lambda, S3, RDS, SQS/SNS or IAM.
- **Observability:** no OpenTelemetry, X-Ray, CloudWatch, Grafana or Datadog, and no structured-logging or tracing work in the library.
- **Postgres depth:** no evidence of `EXPLAIN ANALYZE` tuning, index design or zero-downtime migrations on live databases.
- **Incident ownership / RCA:** no explicit on-call or RCA bullet beyond the PagerDuty automation.

## Keywords

Python, Django REST Framework, PostgreSQL, query optimization, indexing, migrations, AWS, EC2, microservices, CI/CD, observability, distributed tracing, structured logging, root-cause analysis, production incidents, design documents, scalability, reliability.

## Notes

- **Years asked:** 2+; Arnab meets it.
- **Location:** remote from India, which suits Arnab in Bengaluru.
- **Hours:** PST/CST working hours, i.e. roughly a night shift in IST. Worth deciding before applying.
- **Onsite:** none required; optional hubs (Jaipur is the Indian one).
- **Pay:** no number; "top-of-market" plus bonus and equity. Confirm it clears the floor early.
- **Source:** job-board listing only (job-sea.com), posted about a week before fetch; find the original Certa careers / ATS page before applying.
- **Prep:** pick up DRF basics (viewsets, serializers, permissions, Celery-style background tasks) and Postgres `EXPLAIN ANALYZE` before interviews.
