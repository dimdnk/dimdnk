## ☕ Dima Denisenko (Java Developer)

📑 [Download](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Java_Denisenko_Dmitry.pdf)

➡️ Software engineer first — Java, microservices, data and, lately, AI — but I care about what the code is *for*. I build platforms and tools that let other people ship faster and earn
with them: multi-tenant SaaS, integration & ETL engines, and AI features over your own documents (RAG, conversational chat, tooling, dashboards) across local and hosted LLMs —
engineered to stay cheap to run, not just capable.

### ✴️ About Me:

I've been shipping production code since 2009 and never lost the itch. I like being close to the problem — talking to the people who'll actually use the thing, getting something real into
their hands, then making it fast, reliable and cheap to run. And I like the other half too: a working tool that saves someone hours, or helps them make a living, is worth more than any
architecture diagram. The engineering is the craft; the product it becomes is the point.

💼 Professional Summary

- Senior Software Engineer skilled in **Java** 25 (and 17+), **Spring** Framework ecosystem (Boot, Security, Data, Cloud, Batch, Mvc, WebFlux, AI, etc),
  **Apache Camel**, **PHP**, **Symfony**, **ReactJS**, **Adobe Commerce**, **Docker/Kubernetes**, **Linux** Servers, and **Cloud** Services.
- Current focus: **full-stack SaaS** — a multi-tenant platform covering **identity & tenancy**, **payments & subscriptions**,
  **feature gates & entitlements**, and **extensibility by design**.
- Modern Java stack: **Java 25**, **Spring Boot 4**, **Spring Cloud Gateway**, **Spring AI 2.0**, **Spring Security** (OAuth2/OIDC), **MyBatis**, **Liquibase**.
- **Integration, ETL & messaging** (established stack, still very much in use): **Apache Camel 4**, **Apache Kafka / Kafka Streams**, **RabbitMQ / JMS**, **Spring Batch**,
  batch & stream processing, XQuery, plus REST/SOAP/sFTP integrations and **Mapstruct** mapping.
- **AI & document intelligence**: **RAG** (semantic + keyword search with source citations), **conversational chat**, **tooling / function calling**, and
  **dashboards** — on **Spring AI**, **pgvector** and a **hybrid** model setup: local models (**Qwen** via **Ollama**, **LlamaIndex**) wherever they suffice to save tokens,
  hosted LLM APIs elsewhere — with token/cost optimization via a custom **harness**, curated **knowledge bases** and **code-graph indexing**, keeping the cached prefix clean and the context window lean.
- Frontend: **React 19**, **TypeScript**, **TanStack** (Query/Router), **Mantine**.
- Delivery & quality: **Testcontainers**, **ArchUnit**, **JaCoCo**, **SonarQube**, **PMD**, **SpotBugs**, **Checkstyle**, **Playwright**, **Vitest**, **MSW**.
- **DevOps hands-on** (actively applied and evolving): I own and optimize delivery pipelines end to end — **Docker Compose** locally,
  **Jenkins / Drone CI / GitHub Actions** in CI, **Kubernetes** and **OpenShift** in production — with **GitOps**, **Helm**, **Traefik** and
  **Prometheus + Grafana + Loki** observability.
- **AI in the SDLC**: embedding **AI bots** into the development lifecycle — code review, issue/PR triage, docs and automation — to shorten feedback loops.
- Domain expertise: **e-commerce, finance, retail, travel**.
- IT consultant for global firms on **digital transformation** and **cloud** adoption.
- **Client-facing delivery** (forward-deployed style, 2020–2023): **discovery** with stakeholders, **rapid prototyping**, **deploying into the customer's environment**,
  and **stakeholder demos** — translating fuzzy business questions into working software.
- Skilled in building and optimizing **SDLC, QA/Automation, and DevOps** processes.
- Business-focused: adept at aligning tech solutions with strategic goals.
- Active **open-source contributor** on **GitHub**.

🤖 AI & Workflow Innovation

I am focused on exploring AI technologies to enhance Java development workflows. Currently, working with agents, **Model Context Protocols** (MCP), and automation tools like **n8n**.
Integrating copilots and platforms like **Claude Code** to boost productivity and streamline backend processes.
I also embed **AI bots into the SDLC** — automated code review, issue/PR triage and release notes — so quality and feedback loops improve automatically.

Beyond workflow tooling, I build AI features as products: retrieval-augmented generation with source citations, conversational chat over documents, tool/function calling, and dashboards.
Documents are parsed with **Apache Tika**, embedded and indexed in **PostgreSQL + pgvector**, and answered by whichever model fits — a **local LLM** (**Qwen** via **Ollama** / **LlamaIndex**) when it suffices, a hosted API when it doesn't — orchestrated with **Spring AI 2.0**.
Token spend is a design constraint, not an afterthought: I retrieve instead of stuffing the window, keep the cached prefix cache-friendly, compact long histories, cap and clear tool outputs, isolate heavy work in subagents, and route the easy calls to cheaper or local models.

<hr>

- Solid knowledge and hands-on experience in development for the _Java_ platform and related technologies;
- Proficient knowledge of modern _PHP_, _JavaScript_, and popular JavaScript-based libraries and frameworks;
- Experience with _Spring_, _Quarkus_, _Vaadin_, _Angular_, _Zend_, and other MVC frameworks;
- Strong understanding of design patterns, OOP, and development methodologies;
- Experienced in software architecture design and development planning, business analysis, and requirements definition;
- Experience in gathering requirements, establishing development goals, and estimating tasks and projects;
- Experience with DB abstraction layers (_JDBC, Hibernate, JOOQ, + Liquibase, Flyway_) and messaging services (_Apache Kafka, RabbitMQ, JMS_), etc.;
- Experience with different modules of _Spring Framework_ like _Web, Webflux, Batch, Data Couchbase, REST, Security, Spring Cloud (Task, Gateway, Config, Vault, Sleuth)_.
- Working experience in building _ELT_ using _Spring Boot, Kafka Streams, Apache Camel 4, Mapstruct, Commons HttpClient, ELK, Prometheus, Grafana_;
- Designing and implementing various REST APIs using best practices like idempotence, security, content negotiation, HATEOAS, versioning, etc.
- Experience with _Kubernetes, OpenShift_ environments, _AWS_ cloud services like _EC2, S3, Cloudfront, EKS, and Fargate_, and a capability with Google Cloud Run for multi-cloud.
- Deep understanding and hands-on experience with microservice architecture (autonomy, deployability, load balancing, fault tolerance, monitoring, etc.);
- Building **multi-tenant SaaS** end to end: tenant isolation, subscription billing, plan-based entitlements, and an extensible microservice scaffold;
- Hands-on **AI engineering**: **Spring AI**, **Apache Tika**, **pgvector**, local (**Qwen**/**Ollama**/**LlamaIndex**) and hosted LLMs — RAG, conversational chat, tooling and dashboards, with deliberate **token/cost optimization** via a **harness**, **knowledge bases** and **code-graph indexing** — plus prompt caching, history compaction and model routing to keep API spend down;
- Modern front-end delivery with **React 19**, **TypeScript**, **TanStack** and **Mantine**;
- Experience with _CI/CD_ (_Jenkins, GitLab pipelines, Drone CI, GitHub Actions_, etc.);
- Team management skills:
  - Project coordination, guidance, planning, and tasks distribution;
  - Building development processes as a tech leader, code review, and code audit;
  - Team motivation, assistance on team member technical growth;
  - Following development methodology and processes (_Agile, Scrum, SAFe, Kanban_);

### 🔖 Experience

**Founder and Technologist, iQ Key Value Foundation** (2021 - Present)

- Founded IQKV to hand small teams the boring-but-critical parts of a SaaS — identity, billing, entitlements, AI — so they can launch, and start earning, months sooner instead of rebuilding the same groundwork.
- Building a **hybrid-tenancy SaaS boilerplate** with a microservice-first architecture: small, independently deployable services from day one.
- **Identity & multi-tenancy**: sign-up/sign-in by link and via external IdP, isolated tenant workspaces provisioned in the background, invitations and roles.
- **Payments & subscriptions**: several providers behind one layer (Stripe, Lemon Squeezy), plan catalog with trials, per-seat and subscription billing, idempotent webhooks, full subscription lifecycle.
- **Feature gates & entitlements**: plan-based access at the API and UI, typed quotas and limits, one source of truth for what a customer may do.
- **Extensibility**: a single service template so a new microservice can be added without rebuilding the platform.
- **AI & document intelligence**: **Apache Tika** extraction, **Spring AI 2.0**, embeddings + **pgvector** (HNSW), and a **local LLM** (Ollama) — RAG, conversational chat, tooling and dashboards.
- **Front end**: **React 19 + TypeScript + TanStack** (Query/Router) **+ Mantine**.
- **Delivery**: Kubernetes / Helm, Docker, Traefik, Prometheus + Grafana + Loki, Drone CI, plus quality gates (ArchUnit, JaCoCo, SonarQube) and tests (Testcontainers, Playwright, Vitest).

**Java Developer, DataArt Solutions, Inc.** (2021 - 2025)

- I was working on implementing an ETL engine using Spring Boot 4, Apache Camel, Mapstruct, Kafka Streams, and Hibernate (+ Postgres).
- Build an enterprise product information management (PIM) software that provides a single place to collect, manage, and enrich product information, create a product catalog, and distribute
  it to sales and eCommerce channels.
- Migrated 20+ applications from legacy Kubernetes instances to OpenShift 4, improving system scalability and reducing server costs
- Implemented containerization strategies with a variety of *Jenkinsfile*s, *Dockerfile*s, podman
- Developed monitoring and logging systems with Prometheus+Grafana+Loki+Promtail
- Worked directly with customer stakeholders (forward-deployed style): discovery sessions, requirement clarification, rapid prototyping,
  deploying into the customer's environment, and demoing delivered features to non-technical audiences.

**Software Engineer, Amadeus IT Group SA** (2016 - 2021)

- Designed and developed an internal extract-transform-load tool that ran in batch mode to gather descriptive static content from different sources (like REST APIs, sFTP, SOAP servers),
  transform it using XQuery, and finally load it to the third-party consumer.
- Leading in the technical content of the system/functional/design specifications
- Developing Java microservices using Spring Boot, Spring Cloud stack, Kafka, Couchbase, Kubernetes, and OpenShift.

**Tech Lead/Co-founder , WellCart** (2012 - 2016)

- Created open-source components for web applications to reduce overhead and shorten Zend Framework projects' lifecycle
- Solved complex technical and architectural challenges across eCommerce applications, specializing in PHP, Doctrine ORM, and Zend Framework.

**PHP Developer, Hypnotic Response** (2013 - 2015)

- Delivered numerous full‑stack, high‑quality solutions across Slim, Symfony, Zend, and Ruby on Rails projects.

**Team Lead & PHP Developer, MSL** (2011 - 2012)

Played a key role in launching the Evobet platform, delivering full‑stack PHP/Zend services
with RabbitMQ‑driven workflows and Redis‑backed caching to support betting environments.

**PHP Developer, Magento** 2009 - 2011

- Built and customized Magento 1 modules
- Integrated third‑party APIs
- Improved performance with caching, indexing, and DB tuning
- Delivered responsive, accessible UX/UI
- Added automated testing for reliability

### 🚀 Selected Builds

- [microservices-platform](https://github.com/IQKV/microservices-platform) — hybrid-tenancy **SaaS boilerplate**: microservice-first, multi-tenancy, billing, feature gates and observability.
  Live demo: [demo.iqkv.com](https://demo.iqkv.com/)
- [docintelligence-catalog-service](https://github.com/IQKV/docintelligence-catalog-service) — **document intelligence** service: Apache Tika extraction, local-LLM classification, embeddings + pgvector.
- [foundation-ui-app](https://github.com/IQKV/foundation-ui-app) — **React 19 + TanStack + Mantine** front end.

40+ public repositories on [GitHub](https://github.com/dimdnk).

### 💼 Skills

<p align="left">
<img src="https://cdn.svgporn.com/logos/java.svg" alt="java" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/spring-icon.svg" alt="spring" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/117207242-07d5a700-adf4-11eb-975e-be04e62b984b.png" alt="maven" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/117207493-49665200-adf4-11eb-808e-a9c0fcc2a0a0.png" alt="hibernate" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/183891673-32824908-bc5d-44f8-8f72-f0415822404a.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/117533873-484d4480-afef-11eb-9fad-67c8605e3592.png" alt="" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/postgresql.svg" alt="postgresql" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/mysql.svg" alt="mysql" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/kafka-icon.svg" alt="kafka" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/rabbitmq-icon.svg" alt="rabbit" width="48" height="48" />
<img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="Kubernetes" width="48" height="48" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/php/php-original.svg"  alt="php" width="48" height="48" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="48" height="48" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/docker-icon.svg" alt="Docker" width="48" height="48" />
</p>
<p align="left">
<img src="https://user-images.githubusercontent.com/25181517/183892181-ad32b69e-3603-418c-b8e7-99e976c2a784.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/190229463-87fa862f-ccf0-48da-8023-940d287df610.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/184097317-690eea12-3a26-4f7c-8521-729ebbbb3f98.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/184146221-671413cb-b1ae-47db-a232-b37c99281516.png" alt="" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/183868728-b2e11072-00a5-47e2-8a4e-4ebbb2b8c554.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/179090274-733373ef-3b59-4f28-9ecb-244bea700932.png" alt="" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/prometheus.svg" alt="prometheus" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/grafana.svg" alt="grafana" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/190230082-55409fe9-d5a2-4f3d-bdba-0f0946190e67.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/185157723-1ca89950-665d-467c-b653-953559daa1c7.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/183345124-0948a5e0-5326-495f-824f-b99d3aee5467.png" alt="" width="48" height="48" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nginx/nginx-original.svg" alt="nginx" width="48" height="48" />

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="nodejs" width="48" height="48" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/183898674-75a4a1b1-f960-4ea9-abcb-637170a00a75.png" alt="css" width="48" height="48" />
<br>

<img src="https://cdn.svgporn.com/logos/mongodb.svg" alt="mongodb" width="48" height="48" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="redis" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/openapi-icon.svg" alt="REST API" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/graphql.svg" alt="graphql" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192107860-9a9f0894-0e34-4ab3-964d-6297ee4c00e9.png" alt="soap" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192109061-e138ca71-337c-4019-8d42-4792fdaa7128.png" alt="soap" width="48" height="48" />

<img src="https://cdn.svgporn.com/logos/ansible.svg" alt="Ansible" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/terraform-icon.svg" alt="Terraform" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/helm.svg" alt="Helm" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/192108372-f71d70ac-7ae6-4c0d-8395-51d8870c2ef0.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192108374-8da61ba1-99ec-41d7-80b8-fb2f7c0a4948.png" alt="" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192108376-c675d39b-90f6-4073-bde6-5a9291644657.png" alt="" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/192108890-200809d1-439c-4e23-90d3-b090cf9a4eea.png" alt="IDEA" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/linux-tux.svg" alt="linux" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/bash-icon.svg" alt="bash" width="48" height="48" />
</p>
