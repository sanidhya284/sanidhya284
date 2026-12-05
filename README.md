# Hi, I'm Sanidhya Bisht

**Software Engineer | Backend Engineering | Full-Stack Development**

I'm a Computer Science undergraduate graduating in 2027. I like building reliable, maintainable software and understanding the trade-offs behind system design. I find bugs by writing the failing test first, and I record the decisions behind my designs.

My main interests are backend architecture, PostgreSQL and concurrency, real-time systems, authentication, and testing. I also build full-stack apps with React and TypeScript.

## Projects

### Dox: Real-Time Chat Platform
A real-time chat backend where **PostgreSQL is the source of truth**: acks and pushes follow commit, sends are idempotent, and a row-locked sequence kept message order gap-free across 5,000 concurrent sends.

- **Bugs found by failing tests first:** a refresh-token rotation race, burned sequence numbers, and a PostgreSQL deadlock (132 of 150 test rounds failed before the fix, 0 of 900 after).
- **Client recovery protocol:** stable-ID outbox, subscribe-then-fetch sync, gap detection and anti-entropy; a seeded fault-injection test converged to the database state in 15 of 15 seed-runs.
- **Security:** rotating refresh tokens with family revocation, one-time WebSocket tickets, Origin checks, per-IP rate limits.
- **Delivery:** AWS EC2, Docker Compose and Caddy; GitHub Actions runs Playwright tests and auto-deploys green merges with a health check and automatic rollback. Decisions are written up in ADRs.

**Stack:** Java 21, Spring Boot, PostgreSQL, WebSockets, React, TypeScript, Docker, Caddy, AWS EC2, GitHub Actions
[Live](https://dox-chat.in) · [GitHub](https://github.com/sanidhya284/Dox)

### Poneglyph: Claim Checker for Indian Statistics
Checks claims about India against official PLFS 2025 statistics and shows the evidence. An LLM only extracts the claim and writes the explanation; **unit-tested Python decides the verdict** (supported, contradicted, misleading without context, not verifiable). Every number in an explanation is checked against the retrieved rows.

- **Evaluation:** on 22 labelled dev claims (the tuning set, so not an independent result) the LLM extractor got 22/22 verdicts, against 18/22 for a rules-only baseline. A locked held-out test set has not been run yet.
- **Repeatable tests:** recorded LLM responses, so tests need no network, plus prompt-injection tests and a CI gate on eval regressions.

**Stack:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Docker, Cloudflare Workers AI, GitHub Actions
[Live](https://poneglyph.dox-chat.in)· [GitHub](https://github.com/sanidhya284/poneglyph)

### URL Shortener with Asynchronous Analytics
A full-stack URL shortener that keeps redirects independent of background analytics.

- **Asynchronous processing:** click analytics and GeoIP enrichment run in BullMQ workers behind an immediate HTTP 302.
- **Rate limiting:** Redis token buckets with different limits for anonymous, free and pro users.
- **Auth and practices:** RS256-signed JWTs, Zod validation, Jest/Supertest tests, GitHub Actions CI.

**Stack:** TypeScript, Node.js, Express, Next.js, MongoDB, Redis, BullMQ
[Live](https://dus-web.vercel.app) · [GitHub](https://github.com/sanidhya284/DUS)

## Currently Exploring
- Concurrency and locking in PostgreSQL
- Making LLM features testable: recorded responses, evaluation sets, code-decided outputs
- Real-time delivery and recovery under failure
- Deployment, rollback and production reliability

## Problem Solving
- 700+ problems solved across LeetCode and Code360
- Qualified GATE CS 2026

## Connect
[LinkedIn](https://www.linkedin.com/in/sanidhya-bisht-0282841b1/) · [GitHub](https://github.com/sanidhya284)
