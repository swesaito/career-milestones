# AI-Oriented Engineering Milestones — Marcos Saito

## Professional Summary

Senior Software Engineer with 10+ years of experience building scalable backend systems, data pipelines, and intelligent automation. Deep expertise in search relevance, event-driven microservices, distributed architectures, and rule-based decision systems. Foundational background in neural networks and reinforcement learning (UFU academic research). Career trajectory is AI-forward: every system built has targeted data quality, automated decision-making, observability, and scalable architecture — the core substrate for production AI systems.

**Core Stack:** Node.js · TypeScript · Python · C# (.NET) · NestJS · GraphQL · Elasticsearch · Kafka · Redis · PostgreSQL · Docker · GitLab CI/CD · Datadog

---

## Career Timeline

| Period | Role | Company |
|---|---|---|
| Jul 2026 – Present | Creator and Sole Engineer (personal project) | Claverino |
| Nov 2022 – Present | Senior Software Engineer | FullStack Labs (Remote, US-based consultancy) |
| Sept 2021 – Nov 2022 | Senior Software Engineer | Questrade Financial Group (Remote, Canada) |
| Jun 2020 – Sept 2021 | Backend Software Engineer | Luiza Labs (Remote, Brazil) |
| Sept 2019 – Jun 2020 | Senior Mobile Software Engineer | Social Bank (Brazil) |
| May 2014 – Oct 2018 | Junior Full Stack Engineer | Cedro Technologies (Brazil) |

> Questrade was a direct employer (Canada), not a FullStack Labs client. FullStack Labs client work includes Paciolan.

---

## Technical Milestones

---

## AI-Augmented Development — Pac-IO | Paciolan (React.js / NestJS)

**Problem:** Legacy screen-based workflows needed to be modernized into a scalable web application architecture without slowing ongoing product delivery.

**Action:** Acted as an AI-augmented engineer — using Claude as a code generation agent to transcript and migrate legacy screens into modern React.js microfrontends and NestJS microservices. Responsibilities included monitoring agent output, reviewing generated code for correctness and standards compliance, and providing precise feedback to guide iterative generation cycles.

**Impact:** Worked on **15 of the 39 legacy screens (38%)** in the migration program, shipped work on **12**, and closed **36 tickets**. Resolved a **23-rule parity audit** on one migrated screen. Accelerated modernization without a proportional increase in engineering headcount.

**AI / Knowledge Signal:** Human-in-the-loop AI workflows, prompt engineering for code generation, code review at scale, LLM-assisted software delivery, microfrontend and microservices architecture.

### Cloud Infrastructure — AWS (Paciolan)
**Company:** FullStack Labs (client: Paciolan)
**Problem:** New Pac-IO microservices needed notification delivery, asynchronous orchestration, and container hosting without heavy operational overhead.

**Action:** Designed and deployed AWS infrastructure using **S3** for email template storage, **SNS** for user notification delivery, **SQS** for asynchronous microservice orchestration, and **ECS with Fargate** for container management and scalable deployment.

**Impact:** Delivered low-overhead, scalable infrastructure for the modernized Pac-IO services.

**AI / Knowledge Signal:** Event-driven cloud architecture, asynchronous queues, managed container platforms — infrastructure patterns used to serve and scale AI workloads.

---

### Data Indexing & Search Optimization — Elasticsearch
**Company:** FullStack Labs
**Problem:** Relational database–based search suffered from poor relevance and high latency, negatively impacting user experience at scale.

**Action:** Migrated critical datasets to Elasticsearch, designing text indexing strategies and user-oriented DSL queries optimized for search relevance and intent.

**Impact:** Reduced query response time by **90%+**, significantly improving UX and search efficiency.

**AI / Knowledge Signal:** Search relevance optimization, text indexing, query modeling, data retrieval performance — direct foundations for RAG pipelines, semantic search, and intelligent information retrieval systems.

---

### Microservices Architecture — NestJS / TypeScript
**Company:** FullStack Labs
**Problem:** User service exhibited high coupling and low maintainability, slowing feature delivery and increasing change risk.

**Action:** Influenced domain separation (controller, service, repository) following Clean Architecture principles and modular design.

**Impact:** Accelerated delivery speed, reduced code complexity, and lowered regression risk during changes.

**AI / Knowledge Signal:** Domain modeling, separation of concerns, scalable service design — essential for ML-ready, data-driven, and model-serving architectures.

---

### REST APIs & Data Mutation Strategy — Node.js / TypeScript
**Company:** FullStack Labs
**Problem:** Strict JSON Patch implementation on a relational database introduced excessive complexity and frequent update errors.

**Action:** Designed and implemented a pragmatic adaptation of the JSON Patch protocol aligned with real API usage patterns.

**Impact:** Simplified update operations, reduced error rates, and improved long-term API maintainability.

**AI / Knowledge Signal:** API evolution strategies, data consistency, resilient system design — relevant to model API versioning and data pipeline contract management.

---

### Platform Security & Reliability — GraphQL Armor
**Company:** FullStack Labs (client: Paciolan)
**Problem:** An external penetration test found an alias-overloading denial-of-service vulnerability on the high-traffic consumer GraphQL gateway, reproduced with a **100-alias query**.

**Action:** Initiated and co-designed the fix, enforcing query complexity limits and schema-level security directives with Node.js, GraphQL, and GraphQL Armor.

**Impact:** Queries are now capped at **250 tokens**, blocking the alias-overloading pattern the pen tester reproduced and protecting gateway availability under load.

**AI / Knowledge Signal:** Query complexity control, adversarial input patterns, system resilience — critical for protecting AI inference endpoints from abuse and denial-of-service patterns.

---

### Installment Checkout — Bill Plans
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Customers needed to pay for ticket orders in installments (a deposit or past payment plus future payments) during checkout.

**Action:** Built installment-plan checkout across the cart frontend, the cart and order microservices, and DynamoDB.

**Impact:** The checkout flow was load-tested with 250 concurrent users for 10 minutes (Jan 2026): **13,194 orders and 39,582 tickets (3,958 tickets/min)** for deposit-plus-future-payment plans, and **10,608 orders (3,182 items/min)** for past-payment-plus-future-payment plans. Results cover the whole checkout flow, which several engineers built.

**AI / Knowledge Signal:** Payment flows, multi-service data consistency, load testing of high-stakes transactional paths.

---

### Cart Extensions — Donation Offers, Round-Ups and Combos
**Company:** FullStack Labs (client: Paciolan)
**Problem:** The cart needed to support donation offers, round-ups, and multi-event combo items.

**Action:** Extended the cart microservice to add and persist donation offers and round-ups, and added cart and checkout load tests to the pipeline. Updated the cart microservice's seat search to support combo (multi-event) items.

**Impact:** With 250 concurrent users for 10 minutes, the Donation Offers and Round-Ups flow reached **11,942 orders (about 3,580 tickets/min)** in a practice run (Feb 2025), and the Combos flow reached **10,901 orders on a 7-event, 90,000-seat season combo** (May 2025). Results cover the whole checkout flow.

**AI / Knowledge Signal:** Performance testing in CI, transactional cart design, bursty-load readiness.

---

### PCI DSS Compliance — Account & Auth Services
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Account and authentication services had to meet PCI DSS password requirements.

**Action:** Implemented PCI DSS password controls across account and auth services: login lockout, password-reuse blocking, and longer operator passwords.

**Impact:** Lockout after **6 failed logins**, reuse of the **last 4 passwords** blocked, and operator passwords lengthened to **12 to 16 characters**.

**AI / Knowledge Signal:** Compliance engineering, authentication security, regulated payment environments.

---

### Vulnerability Remediation
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Critical and high security vulnerabilities were reported in OTP, email notification, and account login services.

**Action:** Remediated the vulnerabilities, including Node.js and AWS SDK v3 upgrades.

**Impact:** Critical and high findings resolved across **4 services**.

**AI / Knowledge Signal:** Dependency hygiene, secure upgrades, production risk reduction.

---

### Elasticsearch v2 → v8 Migration
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Services depended on Elasticsearch v2, which had to be migrated to v8.

**Action:** Delivered index, alias, and reindexing work for the migration across Java and Node.js services.

**Impact:** Closed **13 tickets** in the migration.

**AI / Knowledge Signal:** Search infrastructure, zero-downtime reindexing with aliases, cross-language service work.

---

### Account Linking & OTP Activation
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Customers needed to link accounts and activate them by email or OTP.

**Action:** Built REST and GraphQL endpoints for account linking and email/OTP activation: linked and locked status, preferred email, and recent activity.

**Impact:** Closed about **25 tickets** in one epic.

**AI / Knowledge Signal:** Identity and verification flows, API design across REST and GraphQL.

---

### Architecture & Technical Documentation
**Company:** FullStack Labs (client: Paciolan)
**Problem:** Teams needed shared API and data contracts, documentation standards, and a diagnosis of slow customer search.

**Action:** Authored API and DynamoDB contracts and microservice documentation standards. Ran a spike that traced slow customer search to live database scans and proposed a per-tenant search index.

**Impact:** Authored **9 technical documents**. The spike found about **12 live database scans per two-word search** and proposed replacing them with **1 index query** (decision pending).

**AI / Knowledge Signal:** System diagnosis, data access design, written technical communication.

---

### Delivery Record — Paciolan
**Company:** FullStack Labs (client: Paciolan)

- Closed **212 tickets** from 2023 to 2026: 110 stories, 67 bugs, 18 subtasks, 13 tasks, 4 spikes.
- Accounts project (closed tickets since Nov 2022): **163 tickets**, 5th of 24 people; **140 stories and bugs**, 4th of 24; about **22% above** the core-team median (134); **3rd of 13** in 2024 (81 tickets) and **4th of 13** in 2025 (49 tickets); 9% of all closed project tickets (163 of 1,809).

> Counts include only tickets assigned to me. The Accounts comparison leaves out 48 tickets from other projects and does not adjust for role, time on the team, or ticket size. Compiled from Jira and Confluence on 3 Dec 2026; GitLab merge request and commit counts are not included.

---

### Resume Bullets — Paciolan
- Worked on 15 of 39 legacy back-office screens (38%) in Paciolan's migration to React microfrontends and microservices, shipping work on 12 and closing 36 tickets by guiding an AI code generation agent (Claude) through iterative review cycles.
- Initiated and co-designed the fix for an external pen-test finding (alias-overloading denial of service, reproduced with a 100-alias query) on the high-traffic consumer GraphQL gateway, enforcing a 250-token query limit and schema-level security directives with Node.js, GraphQL, and GraphQL Armor.
- Built installment-plan (Bill Plans) checkout across the cart frontend, cart and order microservices, and DynamoDB; the flow was load-tested at 13,194 orders and about 3,950 tickets per minute with 250 concurrent users.
- Extended the cart microservice to persist donation offers and round-ups and added checkout load tests to the pipeline; the flow sustained about 3,580 tickets per minute with 250 concurrent users.
- Implemented PCI DSS password controls across account and auth services: lockout after 6 failed logins, a block on reusing the last 4 passwords, and 12 to 16 character operator passwords.
- Remediated critical and high security vulnerabilities in 4 services, including Node.js and AWS SDK v3 upgrades.
- Delivered 13 tickets for the Elasticsearch v2 to v8 migration across Java and Node.js services.
- Closed 212 tickets from 2023 to 2026 (110 stories, 67 bugs); ranked 3rd of 13 on the Accounts team by closed tickets in 2024.

---

## Message Aggregation Microservice — Questrade (Node.js / Express / Kafka)

**Problem:** High-frequency inter-service communication generated excessive individual Kafka messages, increasing broker load and reducing throughput across downstream services.

**Action:** Designed and implemented a Node.js/Express microservice to aggregate batches of incoming requests into a single compressed Kafka message, optimizing payload size before forwarding to the next service in the pipeline.

**Impact:** Reduced inter-service communication overhead and improved throughput at scale by consolidating message volume without losing data integrity.

**AI / Knowledge Signal:** Event-driven architecture, message batching strategies, data compression pipelines, Kafka producer/consumer patterns — foundations for high-throughput and real-time data systems.

---

### KYC & Compliance Engineering — .NET / CI/CD
**Company:** Questrade
**Problem:** Financial KYC workflows experienced recurring deployment failures and low production reliability.

**Action:** Refactored .NET (C#) services and redesigned GitLab CI/CD pipelines, strengthening validations, automation, and release controls.

**Impact:** Reduced deployment failures by **~30%**, increasing reliability of compliance-critical workflows monitored via Datadog.

**AI / Knowledge Signal:** Regulated systems engineering, observability, automated quality gates — critical for trustworthy AI, compliance pipelines, and auditable automated decision systems.

---

### Microservices Architecture — Domain-Driven Design
**Company:** Questrade
**Problem:** Tightly coupled systems limited extensibility and slowed product evolution.

**Action:** Implemented microservices using DDD principles, SOLID practices, and clear responsibility boundaries.

**Impact:** Delivered extensible, maintainable services prepared for continuous evolution and independent scaling.

**AI / Knowledge Signal:** Domain-driven modeling, service autonomy, scalable architectures — directly applicable to ML system decomposition and feature store design.

---

### Fraud Prevention — Python Rule Engine
**Company:** Luiza Labs
**Problem:** Manual review processes failed to scale against fraudulent product registrations in a high-traffic marketplace.

**Action:** Designed and implemented a **Python-based rule-driven service** to automatically block fraudulent listings using pre-configured business rules.

**Impact:** Eliminated manual review bottleneck and prevented invalid listings at scale.

**AI / Knowledge Signal:** Rule-based decision systems, automated classification, fraud prevention pipelines — a precursor to ML-based anomaly detection and risk scoring systems.

---

### Automated Testing & Quality Engineering
**Company:** Luiza Labs
**Problem:** Low test coverage caused frequent regressions and production bugs.

**Action:** Designed and implemented unit and integration test strategies in Node.js, establishing a sustainable, automated test foundation.

**Impact:** Increased test coverage to **~80%** and reduced production bugs by **~30%**.

**AI / Knowledge Signal:** Test-driven reliability, signal quality for automated systems — essential for validating AI-assisted code generation and model-serving pipelines.

---

### CI/CD & Continuous Delivery
**Company:** Luiza Labs
**Problem:** Slow delivery process limited release frequency and stability.

**Action:** Implemented GitLab CI/CD pipelines for automated build, testing, and deployment across multiple services.

**Impact:** Enabled **~13 stable releases per week**, accelerating business value delivery.

**AI / Knowledge Signal:** Deployment automation, fast feedback loops — foundational for MLOps, continuous model delivery, and automated evaluation pipelines.

---

### Observability & Incident Intelligence
**Company:** Luiza Labs
**Problem:** Inconsistent error handling hindered monitoring and slowed incident response.

**Action:** Built a centralized Express `ErrorHandler` standardizing logs and exception handling across services.

**Impact:** Improved system monitoring and implemented proactive security alerts in Datadog.

**AI / Knowledge Signal:** Observability, anomaly detection readiness, operational intelligence — directly applicable to AI system monitoring and drift detection.

---

### Event-Driven Microservices — Kafka & Redis
**Company:** Luiza Labs
**Problem:** High-volume logistics and e-commerce systems required reliable, low-latency inter-service communication.

**Action:** Stabilized systems using **Kafka** for event-driven microservices and **Redis** for distributed caching, improving reliability and reducing service latency.

**Impact:** Improved throughput and reliability of core logistics workflows.

**AI / Knowledge Signal:** Streaming data pipelines, real-time event processing — infrastructure backbone for online feature computation and real-time AI inference.

---

## Image Moderation Microservice — Social Bank (Node.js / Firebase / AI)

**Problem:** Gift card custom covers allowed user-uploaded images with no automated moderation, creating risk of inappropriate or blocked content reaching the platform.

**Action:** Designed and implemented a Node.js microservice integrating Firebase's AI image detection service to automatically analyze and flag user-uploaded gift card cover images, blocking non-compliant content before it reached production.

**Impact:** Automated image moderation at the point of upload, reducing manual review overhead and protecting the platform from inappropriate content at scale.

**AI / Knowledge Signal:** AI-powered content moderation, image classification pipelines, human-safe content enforcement, integration of vision-based ML APIs into production Node.js services.

---
### Smart POS Application — White-Label Mobile Platform
**Company:** Social Bank
**Period:** Sept 2019 – Jun 2020
**Problem:** Gas station POS systems required a scalable, customizable software solution with high reliability requirements.

**Action:** Led end-to-end development of a **Smart POS application** for gas stations, designing it as a white-label platform ready for multi-brand customization.

**Impact:** Drove adoption of open-source platforms and code reuse strategies, reducing project costs by **~50%** without compromising quality or security.

**AI / Knowledge Signal:** Edge device software, embedded decision logic, cost-efficient architecture — relevant to on-device AI, inference at the edge, and resource-constrained ML deployment.

---

### Full Stack Engineering — Financial Data Systems
**Company:** Cedro Technologies
**Period:** May 2014 – Oct 2018
**Promotion:** Intern → Junior Engineer within **6 months**, recognized for rapid technical growth and consistent delivery.

**Action:** Developed financial applications and APIs using **C#, JavaScript, Java, and Swift**. Improved query performance through SQL optimization, index creation, and elimination of inefficient subqueries.

**Impact:** Contributed across multiple system layers in a data-intensive financial domain.

**AI / Knowledge Signal:** Financial data modeling, query optimization, multi-language delivery — relevant to data engineering for financial AI systems and quantitative pipelines.

---

## Personal Project — Claverino (Vestibular Exam Prep Platform)

**Period:** Jul 2026 – Present
**Role:** Creator and sole engineer
**Stack:** Node.js · Express · EJS · Next.js · PostgreSQL · Redis · Stripe · Google OAuth · Umami · Claude / Linear MCP

**Problem:** Brazilian students preparing for vestibular entrance exams lacked a single place to practice real past-exam questions, take full simulated exams, and get study material targeted at their weak subjects.

**Action:** Designed and built the platform end to end:
- A **Node.js/Express REST API** with a Controller → Service → Repository architecture on **PostgreSQL**, with **Redis** for caching and sessions, covering accounts, questions, tagging, exams and performance tracking.
- Authentication with email/password and **Google OAuth**, email confirmation, and password reset flows.
- An **Express/EJS web app** for practice, question search, full past exams with per-subject results, and a custom simulado generator, plus a **Next.js admin dashboard**.
- A **seed data pipeline** that turns entrance-exam PDFs into structured JSON with cropped figures, and classified **~1,280 questions** across all subjects into a hierarchical tag taxonomy.
- **Personalized study recommendations:** "Estude agora" YouTube video suggestions ranked by each student's error rate per topic, with student voting.
- **Monetization:** **Stripe** subscriptions with webhook handling, overdue-payment blocking, and a guardian account that invites and pays for students.
- Product analytics with **Umami** and a sign-up funnel redesign (Google sign-up, step-by-step registration) to reduce drop-off.

**AI-Augmented Delivery:** Runs the project with a **Claude-based PM agent** connected to Linear through MCP, which turns daily plans into epics, features and tickets using a JSON-schema-enforced ticket format, and hands tickets to design and engineering agents for implementation.

**Impact:** Built a complete, monetization-ready platform as a solo engineer, from data ingestion to payments, planning and tracking 100+ tickets through an agent-driven workflow.

**AI / Knowledge Signal:** Agentic software delivery, MCP tool integration, structured LLM output, personalized recommendation logic, data pipelines from unstructured documents — end-to-end ownership of an AI-assisted product.

---

## Education

**Bachelor's Degree in Computer Science**
Universidade Federal de Uberlândia (UFU), Brazil · 2011 – 2015

Authored an academic article on **Neural Networks learning the concept of influence in the game of Go**, detailing the evolution of an intelligent agent solving a complex strategic environment with high-dimensional state spaces.

**AI / Knowledge Signal:** Reinforcement learning concepts, neural networks, game intelligence, intelligent agent design — direct academic grounding in modern AI/ML paradigms.

---

## Volunteer Work & Mentorship

### eCommerce Platform — Mercado Pokémon

Led end-to-end development of a **remote eCommerce platform** using **Node.js and React**, collaborating directly with non-technical stakeholders to define requirements and prioritize features.

**Impact:** The platform's success enabled the hiring of **three junior engineers**, scaling both the team and the product.

**AI / Knowledge Signal:** Full-stack system ownership, stakeholder communication, product delivery from zero — relevant to leading AI-product initiatives with cross-functional teams.

---

### Mentorship & Career Development

**Successfully mentored 3 of 5 junior engineers to secure their first professional software engineering jobs**, providing hands-on guidance in backend fundamentals, real-world project delivery, and code review best practices — while fostering technical confidence and career readiness.

**AI / Knowledge Signal:** Knowledge transfer, team capability development — relevant to building AI-aware engineering teams and fostering responsible AI adoption.