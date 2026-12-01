<img width="100%" src="assets/header.png" alt="Muhammad Shehzad. Software engineer: backend systems, data infrastructure and LLM applications." />

<p>
  <a href="https://www.linkedin.com/in/muhammad-shehzad-aslam"><img src="assets/btn-linkedin.png" width="160" alt="Connect on LinkedIn" /></a>
  <a href="mailto:shehzadaslamoza@gmail.com"><img src="assets/btn-email.png" width="132" alt="Say hi by email" /></a>
</p>

<img src="assets/chips-stack.png" width="600" alt="Go, TypeScript, Python, PostgreSQL, Redis, RabbitMQ, Kubernetes, Docker, React, Next.js, NestJS, GitHub Actions" />

<br />

<img src="assets/h-about-me.png" width="125" alt="About me" />

Software engineer at **SecurePath**. I built **Morpheus**, an internal console that brings Kubernetes, RabbitMQ, databases, container image scans and Sentry errors into one view of every service across 13 environments. I also work on accounting, billing and release testing for the company's main Go and React platform.

Previously an AI and data engineer at **QLU.ai**, where I built a model-agnostic text-to-SQL engine and moved 200 GB of analytics from Postgres to ClickHouse.

I work daily with Claude Code and other AI coding agents.

<br />

<img src="assets/h-featured-work.png" width="185" alt="Featured work" />

<img src="assets/note-private.png" width="330" alt="Most of this is company work, so the code is private." />

### Morpheus

An internal console that shows how every service at SecurePath is running, in one place.

<img src="assets/chips-morpheus.png" width="600" alt="Go, React, Kubernetes, RabbitMQ, PostgreSQL, Redis, Harbor, Sentry, Google Chat" />

- One read-only view of 2 clusters and 13 environments: pods, queues, databases, object storage, image CVEs and errors.
- Alerts in Google Chat the moment a service goes down, so the team hears about it before users do.
- Service catalog and dependency map that show which service reads which queue and where a link is broken.
- Automatic hygiene checks: secrets set inline, images missing from the registry, stale builds, config typos.

### Accounting ledger and billing

The accounting and billing core of SecurePath's main platform.

<img src="assets/chips-ledger.png" width="436" alt="Go, PostgreSQL, React, Playwright, Vitest" />

- Double-entry ledger with database-enforced invariants; every money action is reversible and auditable.
- Invoice PDFs and emails, QuickBooks export, trial balance and receivables ageing.
- End-to-end release suites that run against dev and UAT before each production promotion.

### Text-to-SQL engine

Lets people ask a large database questions in plain English. Built at QLU.ai.

<img src="assets/chips-sql.png" width="570" alt="Python, OpenAI, Anthropic, Qdrant, PostgreSQL, ClickHouse" />

- Turns plain-English questions into SQL across multiple tables with 200+ columns, and returns a complete answer within 30 seconds.
- Model-agnostic: the same pipeline runs on GPT-4, Claude Opus or other models, chosen per deployment.
- Dashboards for token usage, query execution time and pipeline latency, which cut LLM cost by 30% and made queries 50% faster.
- Migrated 200 GB of analytical data from PostgreSQL to ClickHouse; queries became 10–100× faster.
- Took a 401M-row (106 GB) table from minutes to seconds with indexes and materialized views.

<br />

<img src="assets/h-experience.png" width="144" alt="Experience" />

| Company | Role | Location | When |
|:---|:---|:---|:---|
| <img src="assets/logo-securepath.png" width="20" align="absmiddle" alt="" />&nbsp; [SecurePath Technologies](https://www.securepath.tech/) | Software Developer 1 | <img src="assets/flag-us.png" width="21" align="absmiddle" alt="US" />&nbsp; Remote, US | Jun 2026 – present |
| <img src="assets/logo-edgefirm.png" width="20" align="absmiddle" alt="" />&nbsp; [EdgeFirm](https://www.edgefirm.io/) | Software Developer | <img src="assets/flag-pk.png" width="21" align="absmiddle" alt="Pakistan" />&nbsp; Onsite, Karachi, Pakistan | May – Aug 2026 |
| <img src="assets/logo-qlu.png" width="20" align="absmiddle" alt="" />&nbsp; [QLU.ai](https://www.qlu.ai/) | AI & Data Engineer | <img src="assets/flag-pk.png" width="21" align="absmiddle" alt="Pakistan" />&nbsp; Onsite, Karachi, Pakistan | Jun 2025 – May 2026 |
| <img src="assets/logo-securiti.png" width="20" align="absmiddle" alt="" />&nbsp; [Securiti.ai](https://securiti.ai/) | Backend Intern, Data Catalog | <img src="assets/flag-pk.png" width="21" align="absmiddle" alt="Pakistan" />&nbsp; Onsite, Karachi, Pakistan | Jun – Aug 2024 |

<br />

<img src="assets/h-toolkit.png" width="90" alt="Toolkit" />

<img src="assets/toolkit-v2.png" width="100%" alt="Languages: Go, TypeScript, Python, SQL. Backend: Go Fiber, NestJS, FastAPI, REST, gRPC. Data: PostgreSQL, ClickHouse, Redis, RabbitMQ, Qdrant. LLMs: OpenAI, Anthropic and Gemini APIs, RAG, structured output. Platform: Kubernetes, Docker, GitHub Actions, Sentry, AWS, GCP. Testing: Go tests, Vitest, Playwright. AI I build with: Claude Code, Claude, Codex, Gemini, Nano Banana." />

<img src="https://komarev.com/ghpvc/?username=ShehzadAslamOza" width="1" height="1" alt="" />
