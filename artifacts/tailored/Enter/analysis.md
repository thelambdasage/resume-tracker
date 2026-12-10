# JD analysis: Enter - Backend Engineer

Match level: medium-strong on skills, weak on years.

## Non-negotiables
- Java and Spring Boot: Wayfair full-time and internship (Spring scheduler replacement, Spring Boot services), plus Resilience4j and WebFlux.
- REST APIs: shipped REST and GraphQL endpoints; platform APIs at Wayfair.
- SQL: PostgreSQL in Wayfair-adjacent work and in Vantage and Meridian (async Postgres).
- Distributed systems and asynchronous processing: Pub/Sub orchestration on a Kubernetes fleet, distributed cron, at-least-once delivery handling.

## The "stand out" list
- Event-driven architecture, state management, failure recovery: strong (atomic status transitions, persisted chunk-state aggregation, row-level fault isolation, ack/nack handling, Vantage restart state and kill switch).
- Workflow orchestration: the upload workflow and the configuration-driven import-export platform.
- Concurrent execution: multi-pod processing and a distributed cron replacing a single-node scheduler. No explicit locking or concurrency primitives are claimed.

## Interview topics mapped to evidence
- A system designed and shipped: Generic Import-Export Platform (6 teams, 15+ workflows) and the chunked bulk-update pipeline.
- Retries, races, failures: at-least-once delivery with duplicate result messages, derived (not incremented) batch progress, 0.01% blast radius per failed row.
- Scale: 7,000+ suppliers, 82,000+ SKUs, pods 8 to 16 and 8 to 20, read latency 4x faster.
- Production issues personally resolved: recurring record-processing failures fixed by the distributed cron (intern). Prepare a concrete story for the interview.

## Honest gaps (not claimed on the resume)
- Kafka and Redis: not in the fact library. GCP Pub/Sub is the closest event-stream experience.
- Experience: the JD asks for 3-6 years; Arnab has about 1.5 years full-time plus a 6-month internship at Wayfair (about 2 years in total).
- Database design depth (indexing, schema migrations, transaction isolation) is not evidenced beyond PostgreSQL use.
- Concurrency (locks, thread pools, JMM) is not evidenced for Java specifically; expect a deep dive.

## Notes
- Location: Bengaluru, work from office. Arnab is in Bengaluru.
- Pay: INR 40 LPA.
- Ordering: orchestration and correctness bullets first, since the JD stresses retries, state and failure recovery over scale numbers.
- Summary leads with Java and Spring Boot, the first two non-negotiables.
