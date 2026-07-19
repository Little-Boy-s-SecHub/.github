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

_fill in later XD._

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
