## 👋 Welcome

I'm Dima — a **Product Engineer** with 17+ years of experience. I build backend systems, distributed architectures and full-stack multi-tenant SaaS platforms, mostly for finance, retail, e-commerce and travel.

[![Linkedin](https://img.shields.io/badge/-Linkedin-blue?style=plastic&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/dimdnk)
💎 [My Resume](CV.md) ([pdf](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Product_Engineer_Denisenko_Dmitry.pdf) / [docx](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Product_Engineer_Denisenko_Dmitry.docx)) •
🏠 [Homepage](https://dimdnk.com/) •
📂 [Public Repositories](repo-index.md)

---

### 🚀 Current Focus: iQ Key Value

Most of my time now goes into **iQ Key Value**, an open-source foundation for SaaS products. The **SaaS core** covers hybrid tenancy, schema-per-tenant isolation, identity & SSO (OAuth2/OIDC), payments & subscriptions, and feature gates & entitlements — built on `Spring Boot 4`, `React 19`, `Kubernetes` and Feature-Sliced Design.

The other half is **AI & document intelligence**: production RAG with source citations, conversational chat over documents, tool/function calling and dashboards, on `Spring AI`, `pgvector` and a mix of local and hosted LLMs. Cost is a first-class concern here — retrieval over context stuffing, prompt caching and model routing — because a model that's cheap to run is a model you can actually ship.

You can try it at [demo.iqkv.com](https://demo.iqkv.com), or start from one of the [IQKV templates](https://github.com/orgs/IQKV/repositories?q=template%3Atrue).

---

### 🤖 AI-Assisted Development

I run an agentic SDLC where AI output has to clear the same gates as human work — the speed comes from agents, the safety from the gates, not from trusting the model.

Interfaces, DB migrations and architectural rules live as code (OpenAPI, JSON Schema, ArchUnit) and are checked in CI, so they can't quietly drift; the intent behind a change stays as a short spec plus acceptance criteria and gets archived once merged. Nothing lands on a red pipeline — build, tests (Testcontainers, Playwright), ArchUnit, SonarQube and coverage all block, and AI review bots are a bonus signal rather than the gate. Architecture, contracts, data model and security boundaries stay with humans, while agents take the mechanical, verifiable work: refactors, boilerplate, tests, migrations and docs. Prompts, rules and reusable skills are versioned in `AGENTS.md` like any other artifact, and I track the unglamorous numbers — PR cycle time, review rounds, share merged without human fixups, and token cost per accepted change.

---

### 💻 Skills & Technologies

- **Backend:** Java (17–25), Spring Boot 3/4, Spring Security (OAuth2/OIDC), Spring AI, Spring Batch, Hibernate/JPA, Apache Camel 4, PostgreSQL (+ pgvector), Elasticsearch, MongoDB, Redis, PHP 8+ (Symfony, Laravel)
- **Frontend:** TypeScript, React 19, TanStack (Query/Router), Mantine, MUI, Angular 13+, Vitest, Cypress, Playwright
- **Data & Messaging:** Kafka (Avro, Kafka Streams), RabbitMQ, REST, SOAP, Saga / Event Sourcing
- **Cloud & DevOps:** Kubernetes, OpenShift, Docker, Helm, AWS, Google Cloud Run, GitHub Actions, GitLab CI, Jenkins, Drone CI, Flyway/Liquibase, Traefik
- **Observability & Quality:** Prometheus, Grafana, Loki, ELK Stack, JUnit 5, Testcontainers, WireMock, ArchUnit, SonarQube
