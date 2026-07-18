# Little Boy's SecHub - Web Pentest Learning Platform

Welcome to the engineering profile of **Little Boy's SecHub**, the team behind **SecHub**. This document outlines the technical system architecture, tech stack, and repository layout of the platform.

- **Live Demo**: [sechub-academy.vercel.app](https://sechub-academy.vercel.app/)
- **Repositories**: [SecHub](https://github.com/Little-Boy-s-SecHub/SecHub) (app) · [Data](https://github.com/Little-Boy-s-SecHub/Data) (content)

---

## Our Mission

Learning web application security shouldn't stop at reading theory. SecHub pairs a documentation library for each vulnerability class — SQL Injection, XSS, CSRF, SSRF, IDOR, and more — with a hands-on lab that spins up in its own isolated container, so a learner can read how an attack works and immediately exploit it, submit a flag, and get graded.

---

## System Architecture & Data Flow

SecHub is split into two cooperating layers: a content layer (the `Data` repo, curated vulnerability write-ups) and an application layer (the `SecHub` repo, which serves that content and runs the labs).

### 1. Content Sync

- Vulnerability documentation lives in the **`Data`** repository, organized by category (Broken Access Control, Injection, Authentication Failures, API Security, ...).
- The backend's `GithubLessonDataSyncRunner` / `LessonSyncService` pulls this content on sync and normalizes it into `Lesson` / `Vulnerability` / `LearningPath` records in **PostgreSQL**.

### 2. Application Core (Spring Boot)

- **Auth** — registration/login backed by JWT (`jjwt`), enforced via `Spring Security`.
- **Learning domain** — `LearningPathController`, `LessonController`, `VulnerabilityController` serve the synced content; `ProgressController` and `GrowthController` track a learner's advancement.
- **Lab runtime** — `LabController` and `LabRuntimeProxyController` hand off to `DockerService`, which provisions a per-learner container for each lab attempt; `LabExpirationScheduler` reclaims containers after a lab session ends.
- **AI authoring** — `AiController` / `OpenAiService` can generate new lab specs from a prompt for authors building new content.
- **Review & practice** — `PracticeController` / `ReviewController` drive a flashcard-style spaced-repetition review loop.

### 3. Delivery (Next.js)

- The **frontend** (Next.js App Router) renders lessons, the vulnerability catalog, a game-style lab view (`LabGameView`), the leaderboard, and per-user growth dashboard.
- Communicates with the backend over REST (`src/lib/api.ts`), with English/Vietnamese UI translations built in.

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
├── .github/
│   └── workflows/          # CI (ci.yml) and production deploy
├── backend/                # Spring Boot API
│   ├── src/main/java/com/sechub/
│   │   ├── controller/      # REST endpoints
│   │   ├── service/         # Business logic, Docker orchestration, AI
│   │   ├── entity/          # JPA entities
│   │   ├── repository/      # Spring Data repositories
│   │   ├── security/        # JWT provider, user details
│   │   └── seed/            # Data seeding, GitHub content sync
│   └── pom.xml
├── frontend/                # Next.js app
│   └── src/
│       ├── app/              # Routes (labs, learning, leaderboard, ...)
│       ├── components/       # UI components, lab simulator/game view
│       ├── context/          # Auth & language context
│       └── translations/     # EN/VI strings
└── performance/
    └── k6/                  # smoke / load / stress scripts

Data/
├── 01-broken-access-control/
├── 02-security-misconfiguration/
├── ...
├── 11-api-security/
└── security_cheatsheet.md
```

---

## Repository Map

| Repository | Purpose | Primary stack |
|---|---|---|
| [`SecHub`](https://github.com/Little-Boy-s-SecHub/SecHub) | Application: frontend, backend API, lab orchestration, performance tests | Next.js, React, TypeScript, Spring Boot, Java |
| [`Data`](https://github.com/Little-Boy-s-SecHub/Data) | Content: per-vulnerability write-ups and a consolidated security cheat sheet | Markdown |

---

<sub>Little Boy's SecHub — learn pentest by actually exploiting the vulnerability.</sub>
