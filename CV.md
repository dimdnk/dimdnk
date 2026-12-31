## ☕ Dima Denisenko

📑 [Download](https://github.com/dimdnk/dimdnk/raw/refs/heads/dev/CV_Product_Engineer_Denisenko_Dmitry.pdf)

➡️ I am a product engineer working with Java, microservices and data — and, more recently, AI. What holds my attention is what the code is _for_: I like to work out what is worth building, check that people want it, then build it and see how they actually use it. In practice that means platforms and tools that help other people work faster and earn a living: multi-tenant SaaS, integration and ETL engines, and AI over their own documents (RAG, chat, tools, dashboards), on both local and hosted LLMs. My aim is to keep them cheap to run, not merely powerful.

### ✴️ About Me:

I have been writing production code since 2009, and I still enjoy it. I work on client products and my own, and I tend to handle the whole thing myself: work out the idea, check that people want it, build it, then watch how it is actually used. My strongest side is the path from idea to long life: flexible at the start with short iterations and prototypes, driven by specs and written documentation once an architecture settles — not ad-hoc — and then taken to enterprise quality and kept there for years. Staying close to the problem matters to me: talking to the people who will actually use the product, putting something real in their hands, and then making it fast, reliable and cheap to run. A working tool that saves someone hours, or helps them earn a living, is worth more than any architecture diagram. Engineering is the craft; the finished product is the point.

💼 Professional Summary

- **Product engineering, end to end**: I work out what to build, check there is demand before writing code, then build the backend, UI and infrastructure myself
  and watch how it gets used. Solo or in a small team, in an agile process, with payment by fixed price, time and materials, or a monthly retainer.
- **From prototype to enterprise quality**: flexible at the start — short iterations and prototypes — then, once the architecture settles, driven by specifications and
  written documentation rather than ad-hoc decisions, and finally enterprise quality with long-term support.
- Senior Software Engineer with strong skills in **Java** 25 (and 17+), the **Spring** Framework family (Boot, Security, Data, Cloud, Batch, MVC, WebFlux, AI, and more),
  **Apache Camel**, **Python**, **PHP**, **Symfony**, **ReactJS**, **Adobe Commerce**, **Docker/Kubernetes**, **Linux** servers, and **Cloud** services.
- My current focus is **full-stack SaaS**: a multi-tenant platform with **identity and tenancy**, **payments and subscriptions**,
  **feature gates and entitlements**, and easy **extension by design**.
- Modern Java stack: **Java 25**, **Spring Boot 4**, **Spring Cloud Gateway**, **Spring AI 2.0**, **Spring Security** (OAuth2/OIDC), **MyBatis**, **Liquibase**.
- **Integration, ETL and messaging** (a stack I have used for a long time and still use): **Apache Camel 4**, **Apache Kafka / Kafka Streams**, **RabbitMQ / JMS**, **Spring Batch**,
  batch and stream processing, XQuery, REST/SOAP/sFTP integrations, and **MapStruct** mapping.
- **AI and document intelligence**: **RAG** (semantic and keyword search with source citations), **chat**, **tools / function calling**, and
  **dashboards** — on **Spring AI**, **pgvector**, and a mix of local and hosted models, with careful **token/cost optimization**.
- Frontend: **React 19**, **TypeScript**, **TanStack** (Query/Router), **Mantine**.
- Delivery and quality: **Testcontainers**, **ArchUnit**, **JaCoCo**, **SonarQube**, **PMD**, **SpotBugs**, **Checkstyle**, **Playwright**, **Vitest**, **MSW**.
- **Hands-on DevOps** (used daily, still evolving): building and improving delivery pipelines from start to end —
  **Docker Compose** locally, **Jenkins / Drone CI / GitHub Actions** in CI, **Kubernetes** and **OpenShift** in production — with **GitOps**, **Helm**, **Traefik**, and
  **Prometheus + Grafana + Loki** for monitoring.
- **AI in the SDLC**: embedding **AI bots** into the development process — code review, issue/PR sorting, docs and automation — to get feedback faster.
- Domain expertise: **e-commerce, finance, retail, travel**.
- IT consultant for global companies on **digital transformation** and **cloud** adoption.
- **Work directly with clients** (on-site style, 2020–2023): **discovery** with stakeholders, **fast prototyping**, **deployment into the customer's environment**,
  and **demos** — turning unclear business questions into working software.
- Skilled at building and improving **SDLC, QA/Automation and DevOps** processes.
- Business-focused: connecting tech solutions with strategic goals.
- Active **open-source contributor** on **GitHub**.

🤖 AI & Workflow Innovation

I run an agentic SDLC in which AI output has to pass the same checks as human work. The speed comes from the agents; the safety comes from the checks, not from trusting the model.

- **Contracts over text specs:** interfaces, DB migrations, and architecture rules live as code (OpenAPI, JSON Schema, ArchUnit) and are checked in CI. We do not repeat them in documents. The plan for each change stays small (a short spec and acceptance criteria) and is filed away after merge, so specs do not grow and drift apart.
- **Blocking quality gates:** nothing merges when CI is red — build, tests (Testcontainers, Playwright), ArchUnit architecture tests, SonarQube, and coverage limits. AI review bots give one more signal, but they are never the gate.
- **Human-in-the-loop:** architecture, API contracts, the data model, and security limits stay with people. Agents do the boring, easy-to-check work — refactors, boilerplate, tests, migrations, docs.
- **Context as code:** `AGENTS.md` files, rules, and reusable skills are stored in version control and reviewed like any other file. This keeps the output the same across the codebase.
- **Measured, not felt:** PR cycle time, review rounds per PR, the share merged without human fixes, and token/cost per accepted change.
- **Tooling:** agents and the **Model Context Protocol** (MCP), automation with **n8n**, and platforms like **Claude Code** — built into the SDLC for automatic code review, issue/PR sorting, and release notes, so feedback comes faster.

Beyond workflow tools, I also build AI features as products: RAG with source citations, chat over documents, tool/function calling, and dashboards — see the iQ Key Value experience below for the real implementation.

### ⚙️ How I Work

I work sequentially but fast — prototype quickly to surface real user needs and technical constraints, turn those into a clear specification and scope, then build the production system with validation, architectural integrity and long-term maintainability from the start.

- Ship before the problem is defined — fill the gaps as they appear.
- Think like a founder — own the outcome, not just the part.
- Stay curious, especially where AI meets the product.
- Test ideas instead of debating them.
- Care about the details — performance, polish, and code that reads clearly.
- Keep the user in view and work openly with the team.

<hr>

- Good knowledge and hands-on experience with the _Java_ platform and related technologies;
- Good knowledge of modern _PHP_, _JavaScript_, and popular JavaScript libraries and frameworks;
- Experience with _Spring_, _Quarkus_, _Vaadin_, _Angular_, _Zend_, and other MVC frameworks;
- Strong understanding of design patterns, OOP, and development methods;
- Experienced in software architecture design, development planning, business analysis, and writing requirements;
- Experience with collecting requirements, setting development goals, and estimating tasks and projects;
- Experience with DB abstraction layers (_JDBC, Hibernate, JOOQ, + Liquibase, Flyway_) and messaging services (_Apache Kafka, RabbitMQ, JMS_), etc.;
- Experience with different modules of _Spring Framework_ like _Web, Webflux, Batch, Data Couchbase, REST, Security, Spring Cloud (Task, Gateway, Config, Vault, Sleuth)_.
- Experience building _ELT_ with _Spring Boot, Kafka Streams, Apache Camel 4, MapStruct, Commons HttpClient, ELK, Prometheus, Grafana_;
- Designing and building REST APIs with good practices like idempotence, security, content negotiation, HATEOAS and versioning.
- Experience with _Kubernetes, OpenShift_ environments, _AWS_ cloud services like _EC2, S3, Cloudfront, EKS, and Fargate_, and a capability with Google Cloud Run for multi-cloud.
- Strong understanding and hands-on experience with microservice architecture (autonomy, deployability, load balancing, fault tolerance, monitoring, etc.);
- Building **multi-tenant SaaS** from start to end: tenant isolation, subscription billing, plan-based entitlements, and an easy-to-extend microservice base;
- Hands-on **AI engineering**: **Spring AI**, **Apache Tika**, **pgvector**, local (**Qwen**/**Ollama**/**LlamaIndex**) and hosted LLMs — RAG, chat, tools, and dashboards;
- Modern front-end work with **React 19**, **TypeScript**, **TanStack**, and **Mantine**;
- Experience with _CI/CD_ (_Jenkins, GitLab pipelines, Drone CI, GitHub Actions_, etc.);
- Team management skills:
  - Project coordination, guidance, planning, and job assignment;
  - Building development processes as a tech lead, code review, and code audit;
  - Team motivation and help with team members' technical growth;
  - Following development methods and processes (_Agile, Scrum, SAFe, Kanban_);

### 🔖 Experience

**Founder & Product Engineer, iQ Key Value Foundation** (2025 - Present)

- Founded the **open-source** (**Apache 2.0**) Key Value project, which gives small teams the boring but important parts of a SaaS — identity, billing, entitlements, AI — so they can launch and start earning sooner instead of building the same base again.
- Building a **hybrid-tenancy SaaS boilerplate** with a microservice-first architecture: small services that can be deployed on their own from day one.
- **Identity and multi-tenancy**: sign-up and sign-in by link and via an external IdP, separate tenant workspaces created in the background, invitations, and roles.
- **Payments and subscriptions**: several providers behind one layer (Stripe, Lemon Squeezy), a plan catalog with trials, per-seat and subscription billing, idempotent webhooks, and the full subscription lifecycle.
- **Feature gates and entitlements**: plan-based access in the API and UI, typed quotas and limits, and one single source of truth for what a customer can do.
- **Extensibility**: one service template, so a new microservice can be added without rebuilding the platform.
- **AI and document intelligence**: **Apache Tika** extraction, **Spring AI 2.0**, embeddings + **pgvector** (HNSW), and a **local LLM** (Ollama) — RAG, chat, tools, and dashboards.
- **Front end**: **React 19 + TypeScript + TanStack** (Query/Router) **+ Mantine**.
- **Delivery**: Kubernetes / Helm, Docker, Traefik, Prometheus + Grafana + Loki, Drone CI, plus quality gates (ArchUnit, JaCoCo, SonarQube) and tests (Testcontainers, Playwright, Vitest).
- **Live demo**: [demo.iqkv.com](https://demo.iqkv.com).

**Senior Software Engineer, DataArt Solutions, Inc.** (2021 - 2025)

- Built an ETL engine with Spring Boot, Apache Camel, MapStruct, Kafka Streams and Hibernate (+ Postgres).
- Built enterprise product information management (PIM) software that gives one place to collect, manage and improve product information, create a product catalog, and send
  it to sales and eCommerce channels.
- Moved 20+ applications from old Kubernetes clusters to OpenShift 4, improving scalability and cutting server costs.
- Set up containerization with a variety of *Jenkinsfile*s, *Dockerfile*s and podman.
- Built monitoring and logging with Prometheus+Grafana+Loki+Promtail.
- Worked directly with customer stakeholders (on-site style): discovery sessions, clarifying requirements, fast prototyping,
  deployment into the customer's environment, and demos of delivered features to non-technical people.

**Software Engineer, Amadeus IT Group SA** (2016 - 2021)

- Designed and built an internal extract-transform-load tool that ran in batch mode to collect descriptive static content from different sources (like REST APIs, sFTP, SOAP servers),
  transform it with XQuery, and load it to the third-party consumer.
- Led the technical content of the system, functional and design specifications.
- Developed Java microservices with Spring Boot, the Spring Cloud stack, Kafka, Couchbase, Kubernetes and OpenShift.

**Tech Lead/Founder, WellCart** (2012 - 2016)

- Created open-source components for web applications to reduce overhead and shorten the life of Zend Framework projects.
- Solved complex technical and architectural challenges across eCommerce applications, specializing in PHP, Doctrine ORM and Zend Framework.

**PHP Developer, Hypnotic Response** (2013 - 2015)

- Delivered numerous full-stack, high-quality solutions across Slim, Symfony, Zend and Ruby on Rails projects.

**Team Lead & PHP Developer, MSL** (2011 - 2012)

Played a key role in launching the Evobet platform, building full-stack PHP/Zend services
with RabbitMQ-driven workflows and Redis-backed caching to support betting environments.

**PHP Developer, Magento** (2009 - 2011)

- Built and customized Magento 1 modules.
- Integrated third-party APIs.
- Improved performance with caching, indexing and DB tuning.
- Delivered responsive, accessible UX/UI.
- Added automated testing for reliability.

### 🚀 Selected Builds

- [microservices-platform](https://github.com/IQKV/microservices-platform) — hybrid-tenancy **SaaS boilerplate**: microservice-first, multi-tenancy, billing, feature gates, and monitoring.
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
<img src="https://user-images.githubusercontent.com/25181517/183891673-32824908-bc5d-44f8-8f72-f0415822404a.png" alt="liquibase" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/117533873-484d4480-afef-11eb-9fad-67c8605e3592.png" alt="junit" width="48" height="48" />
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
<img src="https://user-images.githubusercontent.com/25181517/183892181-ad32b69e-3603-418c-b8e7-99e976c2a784.png" alt="mockito" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/190229463-87fa862f-ccf0-48da-8023-940d287df610.png" alt="lombok" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/184097317-690eea12-3a26-4f7c-8521-729ebbbb3f98.png" alt="testcontainers" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/184146221-671413cb-b1ae-47db-a232-b37c99281516.png" alt="sonarqube" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/183868728-b2e11072-00a5-47e2-8a4e-4ebbb2b8c554.png" alt="CI/CD" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/179090274-733373ef-3b59-4f28-9ecb-244bea700932.png" alt="jenkins" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/prometheus.svg" alt="prometheus" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/grafana.svg" alt="grafana" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/190230082-55409fe9-d5a2-4f3d-bdba-0f0946190e67.png" alt="loki" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/185157723-1ca89950-665d-467c-b653-953559daa1c7.png" alt="micrometer" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/183345124-0948a5e0-5326-495f-824f-b99d3aee5467.png" alt="vault" width="48" height="48" />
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
<img src="https://user-images.githubusercontent.com/25181517/192109061-e138ca71-337c-4019-8d42-4792fdaa7128.png" alt="postman" width="48" height="48" />

<img src="https://cdn.svgporn.com/logos/ansible.svg" alt="Ansible" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/terraform-icon.svg" alt="Terraform" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/helm.svg" alt="Helm" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/192108372-f71d70ac-7ae6-4c0d-8395-51d8870c2ef0.png" alt="git" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192108374-8da61ba1-99ec-41d7-80b8-fb2f7c0a4948.png" alt="github" width="48" height="48" />
<img src="https://user-images.githubusercontent.com/25181517/192108376-c675d39b-90f6-4073-bde6-5a9291644657.png" alt="gitlab" width="48" height="48" />

<img src="https://user-images.githubusercontent.com/25181517/192108890-200809d1-439c-4e23-90d3-b090cf9a4eea.png" alt="IDEA" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/linux-tux.svg" alt="linux" width="48" height="48" />
<img src="https://cdn.svgporn.com/logos/bash-icon.svg" alt="bash" width="48" height="48" />
</p>
