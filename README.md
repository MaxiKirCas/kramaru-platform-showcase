# Kramaru — automated multi-site publishing platform

> **Showcase repository.** The Kramaru platform is private and its source code is not public. This repo documents what it does, how it is built and what it reached. Technical walkthroughs are available on request.

[![Kramaru](https://img.shields.io/badge/company-kramaru.es-7A2E8E?style=for-the-badge)](https://kramaru.es/)
![Status](https://img.shields.io/badge/status-in%20production-2EA043?style=for-the-badge)
![Role](https://img.shields.io/badge/role-backend%20%26%20architecture-555555?style=for-the-badge)

![How my systems fit together](docs/systems-overview.png)

*Illustrative overview of the systems I run, from my [portfolio](https://team.kramaru.es/en/maxi/).*

## What it does

A multi-tenant publishing platform in a **TypeScript monorepo**:

- **Next.js sites resolved by domain** — one codebase served up to **14 websites** in English and Spanish.
- **Admin dashboard** with a live view of every queue.
- **Workers and schedulers on PostgreSQL** (pg-boss) that ingest trends, check content and publish.
- **LLM steps** that review content against an editorial rubric, plus a judge that runs in shadow mode until it has been measured.

The automatic article generator was retired on purpose in August 2026; today the platform serves catalogue and guide sites.

## My role

Backend and architecture of the whole monorepo, built together with the Kramaru team.

## Architecture (high level)

```mermaid
flowchart LR
    U[Visitors] --> CF[Cloudflare] --> NX[nginx] --> NJ[Next.js<br/>multi-tenant sites]
    NJ --> PG[(PostgreSQL<br/>source of truth)]
    SC[Schedulers] --> Q[pg-boss queues] --> W[Workers]
    W --> PG
    W --> LLM[LLM review<br/>rubric + shadow judge]
    W --> SRC[20+ trend and news<br/>source adapters]
    W --> AL[Alert digests]
    R[(Redis<br/>cache)] --- NJ
```

## Stack

Node.js · TypeScript · Next.js · PostgreSQL (range partitioning) · pg-boss · Redis · Docker · nginx · Cloudflare · systemd · Claude

## Highlights

| | |
| --- | --- |
| Scale | Up to **14 websites** from one codebase |
| Jobs | **87 scheduled jobs** and **16 systemd timers** |
| Schema | **200+ PostgreSQL migrations** in a single monorepo |
| Ingestion | **20+ source adapters** normalised to a shared schema, with a scoring layer that only promotes what crosses the threshold |

## Engineering stories

**Silent data loss.** A manual bulk publish pushed 37 posts in 10 minutes and tripped a weekly anti-spam cap. Correct so far — but a separate cleanup job archived anything blocked for 48 hours, so 23 posts disappeared without a single error. Two "correct" systems combined into silent loss. The fix was defence in depth: an auto-rescue pass before archiving, alerts when it fires, a watchdog for accounts with a stuck backlog, and a cap-aware gate that stops spending LLM and render time on accounts that cannot publish.

**Analytics without third-party scripts.** A daily job parses the nginx access logs into rollup tables in PostgreSQL, rebuilds sessions from page views and filters bots. The dashboard reads those tables — no cookie banner, near-zero cost, and data I can join with the rest of the business.

**Published is not indexed.** An audit job compares what the platform publishes with what Google actually indexes (Search Console API) and flags orphan pages every day.

---

Built by [Maximilian Kirschberg Castillo](https://github.com/MaxiKirCas) · [LinkedIn](https://www.linkedin.com/in/maximilian-kirschberg-castillo/) · [Portfolio](https://team.kramaru.es/en/maxi/)
