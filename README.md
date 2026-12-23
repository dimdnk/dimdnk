## 👋 Welcome

I'm Dima, a **Product Engineer** with 17+ years of experience building backend systems, distributed architectures, and full-stack multi-tenant SaaS platforms across finance, retail, e-commerce, and travel.

[![Linkedin](https://img.shields.io/badge/-Linkedin-blue?style=plastic&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/dimdnk)
💎 [My Resume](CV.md) ([pdf](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Product_Engineer_Denisenko_Dmitry.pdf) / [docx](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Product_Engineer_Denisenko_Dmitry.docx)) •
🏠 [Homepage](https://dimdnk.com/) •
📂 [Public Repositories](repo-index.md)

---

### 🚀 Current Focus: iQ Key Value

- **SaaS Core:** Hybrid tenancy, schema-per-tenant isolation, identity & SSO (OAuth2/OIDC), payments & subscriptions, feature gates & entitlements (`Spring Boot 4`, `React 19`, `Kubernetes`, Feature-Sliced Design)
- **AI & Document Intelligence:** Production RAG with source citations, conversational chat over documents, tool/function calling, and dashboards using `Spring AI`, `pgvector`, and hybrid local/hosted LLMs — with deliberate focus on LLM cost optimization (retrieval over context stuffing, prompt caching, model routing)
- **Live Demo:** [demo.iqkv.com](https://demo.iqkv.com) • **Templates:** [IQKV GitHub Templates](https://github.com/orgs/IQKV/repositories?q=template%3Atrue)

---

### 🤖 AI-Assisted Development

I run an agentic SDLC where AI output passes the same gates as human work — speed comes from agents, safety from the gates, not from trusting the model.

- **Contracts over prose specs:** interfaces, DB migrations and architectural rules live as code (OpenAPI, JSON Schema, ArchUnit) and are validated in CI instead of being restated in documents. Per-change intent stays lightweight (short spec + acceptance criteria) and is archived after merge, so specs don't multiply and drift apart.
- **Blocking quality gates:** no merge on red CI — build, tests (Testcontainers, Playwright), ArchUnit architecture tests, SonarQube and coverage thresholds. AI review bots are an extra signal, never the gate.
- **Human-in-the-loop:** architecture, API contracts, data model and security boundaries stay with humans; agents take the mechanical, verifiable work — refactors, boilerplate, tests, migrations, docs.
- **Context as code:** `AGENTS.md` / rules and reusable skills are versioned and reviewed like any other artifact, keeping output consistent across the codebase.
- **Measured, not felt:** PR cycle time, review iterations per PR, share merged without human fixups, and token/cost per accepted change.

---

### 💻 Skills & Technologies

- **Backend:** Java (17–25), Spring Boot 3/4, Spring Security (OAuth2/OIDC), Spring AI, Spring Batch, Hibernate/JPA, Apache Camel 4, PostgreSQL (+ pgvector), Elasticsearch, MongoDB, Redis, PHP 8+ (Symfony, Laravel)
- **Frontend:** TypeScript, React 19, TanStack (Query/Router), Mantine, MUI, Angular 13+, Vitest, Cypress, Playwright
- **Data & Messaging:** Kafka (Avro, Kafka Streams), RabbitMQ, REST, SOAP, Saga / Event Sourcing
- **Cloud & DevOps:** Kubernetes, OpenShift, Docker, Helm, AWS, Google Cloud Run, GitHub Actions, GitLab CI, Jenkins, Drone CI, Flyway/Liquibase, Traefik
- **Observability & Quality:** Prometheus, Grafana, Loki, ELK Stack, JUnit 5, Testcontainers, WireMock, ArchUnit, SonarQube
