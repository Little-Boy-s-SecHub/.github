# Little Boy's SecHub - Web Pentest Learning Platform

Welcome to the engineering profile of **Little Boy's SecHub**, the team behind **SecHub**. This document outlines the technical system architecture, tech stack, and repository layout of the platform.

### Hackathon Metadata
 
- **Hackathon Submission**: [SecHub on Devpost](PASTE_DEVPOST_LINK_HERE)
- **Hackathon Event**: [Open AI Build Week](https://openai.devpost.com/resources)
- **Live Demo**: [sechub-academy.vercel.app](https://sechub-academy.vercel.app/)
- **Repositories**: [SecHub](https://github.com/Little-Boy-s-SecHub/SecHub) (app) · [Data](https://github.com/Little-Boy-s-SecHub/Data) (content)

---

## Our Mission

Learning web application security shouldn't stop at reading theory. SecHub pairs a documentation library covering vulnerability classes like SQL Injection, XSS, CSRF, SSRF, and IDOR with a hands-on lab that spins up in its own isolated container, so a learner can read how an attack works and immediately exploit it, submit a flag, and get graded.

---

## System Architecture & Data Flow
 
SecHub runs as four cooperating layers: client, edge/application, data + lab runtime, and external services, plus a separate CI/CD pipeline that ships each layer independently.
 
[![System Design](https://github.com/Little-Boy-s-SecHub/.github/raw/main/profile/system_design.png)](https://github.com/Little-Boy-s-SecHub/.github/blob/main/profile/system_design.png)
 
### 1. Client
 
- **Vercel Frontend (Next.js 16, React 19)**: serves Learning, Labs + 2D Game, Growth + Review, and Notifications over HTTPS.
- Talks to the API over HTTPS and receives live updates over **SSE (Server-Sent Events)**.
### 2. Edge + Application
 
- **Nginx + TLS 1.3** terminates HTTPS at `api.littleboys.biz` before forwarding to the backend.
- **Spring Boot 3.4 API (Java 17, JWT + RBAC)** hosts five responsibilities: Learning + Progress, Growth + Review + Author, Realtime Notifications, an AI Lab Orchestrator, and the Lab Runtime Proxy.
### 3. Lab Launch Flow
 
When a learner starts a lab, the request moves through five steps:
 
1. **Start Lab**: the frontend sends a start request to the Spring Boot API.
2. **Generate Profile**: the API generates a lab profile/spec and persists it in PostgreSQL.
3. **Build + Run**: using the generated lab artifacts (`manifest.json`, `app.py`, `Dockerfile`), a per-attempt Docker container is built and run in an isolated sandbox on a random host port, seeded with a unique flag. If Docker is unavailable, a simulated runtime stands in.
4. **Runtime Token**: a scoped runtime token is issued back to the Lab Runtime Proxy so it can securely address the running container.
5. **Secure Iframe**: the lab is exposed to the learner through a secure iframe in the frontend rather than a direct connection to the container.
### 4. Data Layer
 
- **PostgreSQL 16** stores Users, Courses, Progress, Labs, Attempts, and Notifications.
- **Generated Lab Artifacts** are kept as source-controlled templates, separate from the running containers built from them.
### 5. External Services
 
- **GitHub Data**: the `Data` repository (77 lesson READMEs) is pulled in via content sync to populate lessons.
- **OpenAI Responses API**: powers AI-generated lab specs and practice/review cards.
### 6. Delivery Pipeline
 
`GitHub Push` to CI (**Maven + Vitest + Docker build**) to **Restricted SSH Deploy** to **Immutable JAR + systemd** to Production VPS. The frontend deploys independently via **Vercel Deploy** on the same push.
 
### Security & Observability
 
BAC + JWT auth, TLS 1.3 everywhere, SSE for realtime delivery, structured logging, health checks, and optional k6 load testing.

---

## Technology Stack Detail

| Category | Technology | Detail / Purpose |
|---|---|---|
| **Backend Core** | Spring Boot 3.4, Java 17 | REST API, JPA, validation, actuator health checks |
| **Auth** | Spring Security, JJWT | Stateless JWT authentication |
| **Database** | PostgreSQL | Persistent store for users, content, progress, lab attempts |
| **Lab Runtime** | Docker | Isolated, per-attempt vulnerable target containers |
| **AI** | OpenAI API (`gpt-4o-mini`) | Author-assisted lab generation |
| **Frontend** | Next.js 16, React 19, TypeScript | App Router SPA, i18n (EN/VI) |
| **Testing** | Vitest, JUnit, JaCoCo, k6 | Unit/component tests, coverage gates, load/stress testing |
| **CI/CD** | GitHub Actions, Vercel, Railway | Lint/test/build on every PR; frontend on Vercel, backend on Railway |

---

## Codebase Directory Structure
 
```
SecHub/
 .github/                  # CI workflows (ci.yml, production deploy)
 backend/                  # Spring Boot API
    src/main/java/com/sechub/
       controller/         # REST endpoints
       service/            # Business logic, Docker orchestration, AI
       entity/             # JPA entities
       repository/         # Spring Data repositories
       security/           # JWT provider, user details
       seed/               # Data seeding, GitHub content sync
    pom.xml                # Maven configuration
 frontend/                 # Next.js app
    src/
       app/                # Routes (labs, learning, leaderboard, ...)
       components/         # UI components, lab simulator/game view
       context/            # Auth & language context
       translations/       # EN/VI strings
    package.json           # Node configuration
 performance/
    k6/                    # smoke / load / stress scripts
 
Data/
 eng/
    01-broken-access-control/
    02-security-misconfiguration/
    03-supply-chain/
    04-cryptographic-failures/
    05-injection/
    06-insecure-design/
    07-authentication-failures/
    08-data-integrity-failures/
    09-logging-alerting/
    10-exceptional-conditions/
    11-api-security/
    security_cheatsheet.md
 vietnam/
    01-broken-access-control/
    02-security-misconfiguration/
    03-supply-chain/
    04-cryptographic-failures/
    05-injection/
    06-insecure-design/
    07-authentication-failures/
    08-data-integrity-failures/
    09-logging-alerting/
    10-exceptional-conditions/
    11-api-security/
    security_cheatsheet.md
```

---

## Repository Map

| Repository | Purpose | Primary stack |
|---|---|---|
| [`SecHub`](https://github.com/Little-Boy-s-SecHub/SecHub) | Application: frontend, backend API, lab orchestration, performance tests | Next.js, React, TypeScript, Spring Boot, Java |
| [`Data`](https://github.com/Little-Boy-s-SecHub/Data) | Content: per-vulnerability write-ups and a consolidated security cheat sheet | Markdown |
