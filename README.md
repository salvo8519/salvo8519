### Salvatore Miseo

English | [Italiano](README.it.md) · Portfolio: [salvo8519.github.io](https://salvo8519.github.io/)

AI developer. I bring AI into how companies actually work, and take it to
production: agentic pipelines, RAG systems, AI gateways and integrations with
ERP, WMS and TMS.

I start from the process. As a functional analyst I redesigned business
processes for digital in more than 20 client projects. Before that, I spent a
decade in finance and real estate: credit analysis for SMEs, risk and
valuation of a property portfolio worth around 5 billion euro, investment
analysis, business plans for complex developments. That background shapes how
I build software: results must be exact, traceable and worth what they cost.

#### What I work on

- **Agentic pipelines in production** - a multi-tenant platform that reconciles
  supplier invoices, orders and proofs of delivery against ERP costs, with LLMs
  as the decision engine and a human in the loop.
- **Enterprise integrations** - APIs and connectors towards ERP, WMS and TMS,
  built on versioned data contracts, layers and adapters.
- **Document AI** - agentic extraction from complex documents; research for a
  project funded by the iNEST programme (PNRR) on AI for document management.

#### How I work

The process and the business model come first. AI has removed the old
bottlenecks of development; an engineering method is what turns a fast
prototype into production software that scales. From the real problem to
production: analyse the
real problem with the people who do the work; study the processes and data
flows; turn the needs into written requirements; decide the architecture,
contracts and security first; build a rapid prototype on real data and
validate it with users; take it to production so it scales, with
observability, access control and audit. I develop with coding agents,
spec-driven and contract-first, in sprints.

#### Open source

**[Fairmark](https://github.com/salvo8519/fairmark)** - Deterministic valuation
engine for analysts and AI agents. The model reads and writes, Fairmark does
the math: exact, reproducible, traceable. Rust core, Python SDK, MCP.
[Docs](https://salvo8519.github.io/fairmark/) ·
[PyPI](https://pypi.org/project/fairmark/) ·
[crates.io](https://crates.io/crates/fairmark-core)

**[PLCLake](https://github.com/salvo8519/plclake)** - Industrial data
connector. Collects live data from PLCs, CNC machines and energy meters
through an edge gateway (Modbus TCP, OPC UA, MQTT Sparkplug B, HTTP),
catalogues machines and their signals, validates and stores the data, raises
alerts, and publishes clean datasets for Grafana, Power BI and machine
learning. Runs on-premise, air-gapped or on Kubernetes. TypeScript, React,
PostgreSQL, Python edge.
[Docs](https://salvo8519.github.io/plclake/)

<a href="https://salvo8519.github.io/plclake/"><img src="https://raw.githubusercontent.com/salvo8519/plclake/main/docs/assets/showcase.png" alt="PLCLake live console" width="720"></a>

**[SiftLake](https://github.com/salvo8519/siftlake)** - Data ingestion with
contracts. Feeds from SFTP, FTP, HTTP, S3, SQL databases, local folders or
webhooks, in eight file formats, are validated against data contracts;
invalid records go to quarantine and can be replayed before they reach the
validated datasets, exposed through a versioned REST API. TypeScript, Go,
Rust, PostgreSQL.
[Docs](https://salvo8519.github.io/siftlake/)

<a href="https://salvo8519.github.io/siftlake/"><img src="https://raw.githubusercontent.com/salvo8519/siftlake/main/docs/assets/showcase.png" alt="SiftLake operations dashboard" width="720"></a>

**[CronForge](https://github.com/salvo8519/cronforge)** - Self-hosted control
plane for scheduled jobs and business workflows: schedules that follow
holiday calendars, multi-step workflows, live logs, a failure queue with
replay, an encrypted vault, a role matrix and a tamper-evident audit trail.
Remote agents reach private networks without opening inbound ports.
TypeScript, React, PostgreSQL, NATS, Rust runner.
[Docs](https://salvo8519.github.io/cronforge/)

<a href="https://salvo8519.github.io/cronforge/"><img src="https://raw.githubusercontent.com/salvo8519/cronforge/main/docs/assets/showcase.png" alt="CronForge dashboard" width="720"></a>

**[Keelstone](https://github.com/salvo8519/keelstone)** - Enterprise FastAPI
template, ready on day one: tenants segregated by the database, single
sign-on, a versioned API contract and an agent layer, each guarded by tests.
Copier, Docker, Kubernetes. Pre-release.
[Docs](https://salvo8519.github.io/keelstone/)

<a href="https://salvo8519.github.io/keelstone/"><img src="https://raw.githubusercontent.com/salvo8519/keelstone/main/docs/assets/showcase.png" alt="Keelstone: API keys of a generated project" width="720"></a>

**[Wayloop](https://github.com/salvo8519/wayloop)** - Spec-driven agentic loop
for whole software projects: from idea to merged code, in your issues, with
humans at the gates. Rust core. Pre-alpha.
[Docs](https://salvo8519.github.io/wayloop/)

#### Private projects

**AI workflow orchestration platform** - in progress, moving towards
maturity. Automation workflows served as enterprise-grade APIs: a workflow
enters a registry and becomes an authenticated endpoint, with grants,
multi-level quotas, durable executions and retries. Contracts on input,
output and lifecycle; usage metered in units of work for billing; audit and
GDPR pseudonymisation; white-label per company. The automation engine is a
configuration choice, plugged in through adapters. Next: structured document
parsing, and personal-data anonymisation, which I plan to release as a
separate open-source service written in Rust.

**Enterprise help desk with RAG** - multi-tenant knowledge platform for
companies and departments, with role-based access, a knowledge base hub and
an AI help desk agent. FastAPI, React. Working MVP; next step is moving the
vector store to Qdrant.

**Enterprise authentication service** - designed together with its
security, architecture and GDPR analyses, including a record of processing
activities. FastAPI.

#### Stack

Python (FastAPI, asyncio) · Rust · TypeScript / React · PostgreSQL · Redis ·
Celery / RabbitMQ · NATS · Docker · Kubernetes · LangGraph · LangChain · LiteLLM ·
Langfuse · Qdrant / pgvector · MCP

#### Background

Master in Real Estate Finance, SDA Bocconi – MIP Politecnico di Milano ·
Degree in Economics and Business Administration, University of Salerno

#### Contact

[Portfolio](https://salvo8519.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/salvatore-miseo-72881a134) ·
Salerno, Italy · Italian, English
