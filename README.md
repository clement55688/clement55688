# Hi, I'm Clement Lin

**Full-stack engineer · React / Next.js / React Native · Python / FastAPI · AI-assisted development**

I'm a full-stack engineer with 5 years of shipping React/Next.js and Python/FastAPI products, from Department of Defense planning platforms to **LiftDice**, the iOS fitness platform I'm building now. I work on cloud-native systems, microservices, CI/CD and multi-agent AI development workflows. I'm based in San Jose, CA, and open to full-stack roles (remote, SF Bay Area or Los Angeles).

[Portfolio](https://clement-portfolio.a2040404.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/clin0801/) · [Email](mailto:clementlin234@gmail.com) · [Play my arcade](https://hoof-game.a2040404.workers.dev/)

---

## Currently building: LiftDice

**Founder & software engineer, Jan 2026 – present.** LiftDice is an offline-first iOS strength-training platform, built from zero to one and now in TestFlight beta.

- **App:** React Native / Expo, TypeScript and SQLite. It has 1,880+ exercises, routines and rest timers, 3D muscle visualization in Three.js, fatigue-aware recommendations and "Dice" controlled-random workouts.
- **Backend:** serverless REST APIs on Cloudflare Workers (Hono, D1), with Apple and Google sign-in, rate limiting, audit logs and migrations. It also includes a Workers AI translation service behind a feature flag.
- **AI coach (in design):** RAG, embeddings, tool calling and guardrails. The targets are 500 knowledge records, 100 LLM evaluation cases and 85% coach approval, with the evals seeded from 30+ beta users.
- **Engineering:** 120+ merged PRs and 200+ automated tests, built with the multi-agent workflow below.

*The repository is private. I'm happy to give a demo or a code walkthrough on request.*

## How I build with AI

I treat AI agents like engineers on a small team. My job is to set the direction, define what "done" means and review every change before it ships.

- **Defined roles.** One model drafts product briefs and acceptance criteria. Claude Code plans features and reviews pull requests. Codex does the scoped implementation. The two coding agents review each other's PRs, and I approve scope, design and every merge.
- **Specs before code.** Each feature starts as a ticket with in-scope and out-of-scope items, UI states, acceptance criteria and a Figma link. Sprints are planned on monday.com, and each item is mirrored as a GitHub issue.
- **Evidence, not claims.** Agents have to pass typecheck, lint and tests, and attach before/after screenshots to UI changes. Handoffs between agents follow a fixed format: completed work, decisions, evidence, open risks and the next owner.
- **Bugs become tests.** In the triage loop, each defect that escapes to users leads to new test coverage that an AI agent proposes and I review.
- **Guardrails and cost control.** Repo-level agent instructions (`AGENTS.md`) set context budgets, route light tasks to cheaper editor agents and heavy refactors to stronger ones, and require that agents check the current framework docs rather than their training data.

## Experience

**Rhombus Power**, Software Engineer, Full Stack, Palo Alto, CA (Apr 2023 – Jan 2026)
- Modernized the DoD's Unified Force Structure Planner from PHP/CodeIgniter to React 18 + Python/FastAPI. The production codebase shrank 40% (measured by SonarQube), and resource-limit validation is now automated for 2,500+ planners.
- Built a full-stack PowerPoint export engine for mission briefs (Mapbox, FastAPI, Redis-cached assets) that produces decks 70% faster than the manual workflow it replaced.
- Built the release foundation: JWT/Redis session fencing, RBAC, dockerized services and GitLab CI/CD across DEV/SIT/PROD. Deployment time went down 25–30%.
- Hardened the authentication, export and data-validation APIs and added PHPUnit/Jest coverage, which cut post-release defects by 20%.

**OCBridge**, Data Engineer / Software Engineer, Full Stack, San Jose, CA (Oct 2021 – Dec 2022)
- Built Python ETL pipelines (Airflow, S3, MySQL, Redshift, PySpark) that turned 700,000+ candidate profiles into structured datasets.
- Built data-labeling and reconciliation workflows that combine vendor labels with ML-generated labels.
- Automated ingestion with Selenium and AWS Lambda, cutting manual intervention by 80%.
- Led 6 engineers building Node.js/Flask microservices, APIs and data integrations.

**TRC Robotics**, Software Engineer Intern, San Jose, CA (Jun 2021 – Oct 2021)
- Containerized React/Node.js workloads with Docker/Kubernetes and integrated AWS Lambda. Deployment efficiency went up 30% and downtime went down 25%.

## Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| **WhereTo** | AI group trip planner with a storybook-style planner and a two-sided agency + traveler demo, on web and iOS. *Private, demo on request.* | Expo, React Native, TypeScript |
| **[Clement's Arcade](https://github.com/clement55688/clement-arcade)** | Seven browser mini-games with persistent leaderboards, served by a single Cloudflare Worker. [Play it](https://hoof-game.a2040404.workers.dev/) | JavaScript, Cloudflare Workers, D1 |
| **[clement-portfolio](https://github.com/clement55688/clement-portfolio)** | Personal site with tools, games and a live snowfall map. [Visit](https://clement-portfolio.a2040404.workers.dev/) | Next.js, TypeScript, Tailwind CSS, MapLibre, OpenNext |
| **[DJ Intake](https://github.com/clement55688/dj-intake-app)** | Local macOS app that turns DJ track requests into an organized staging library, with menu-bar quick-add and timestamp clips. | Python, Swift, yt-dlp, FFmpeg |

<a href="https://hoof-game.a2040404.workers.dev/"><img src="https://raw.githubusercontent.com/clement55688/clement-arcade/main/dist/social.png" alt="HOOF!, one of the games in Clement's Arcade" width="480"></a>

Practice repos: [react-library-oa-practice](https://github.com/clement55688/react-library-oa-practice) (React + Vitest) · [python-coding-interview-practice](https://github.com/clement55688/python-coding-interview-practice) (31 exercises with unit tests)

## Skills

- **Languages:** Python, TypeScript, JavaScript, SQL, PHP, Swift
- **Frontend and mobile:** React, Next.js, Redux, TanStack Query, React Native / Expo, MUI, Tailwind CSS
- **Backend:** FastAPI, Node.js, Hono, Flask, Django, REST APIs, WebSockets, microservices
- **Cloud and DevOps:** AWS (EC2, S3, Lambda, RDS, ECS, EKS, SQS, API Gateway), CloudFormation, Cloudflare Workers / D1 / Workers AI, Docker, Kubernetes, GitHub Actions, GitLab CI/CD
- **Data:** Airflow, PySpark, MySQL, Redshift, MongoDB, Redis, SQLite
- **Testing:** Jest, Vitest, React Testing Library, PHPUnit, node:test
- **AI:** LLM integration (OpenAI, Anthropic, Gemini and xAI APIs), RAG, structured outputs, tool calling, MCP, LLM evals, Claude Code, Codex

## Education

- **M.S. Computer Science**, University of Illinois Urbana-Champaign (GPA 3.9/4.0)
- **M.S. Engineering**, San José State University
- **B.S. Computer Science**, National Taiwan University of Science and Technology

## Get in touch

- **Email:** [clementlin234@gmail.com](mailto:clementlin234@gmail.com)
- **LinkedIn:** [linkedin.com/in/clin0801](https://www.linkedin.com/in/clin0801/)
- **Portfolio:** [clement-portfolio.a2040404.workers.dev](https://clement-portfolio.a2040404.workers.dev/)

I'm happy to give a live demo of LiftDice or WhereTo.
