# Hi, I'm Clement Lin

**Full-stack / frontend engineer · React, React Native, TypeScript · AI-assisted product development**

I build web and mobile products end to end, from the product brief to the shipped iOS build. I have about 4–5 years of full-stack and frontend experience, most recently at Rhombus Power. I now run my side projects with a team of AI coding agents, where I act as the product owner and the reviewer. San Jose, CA · open to mid-level software engineering roles (remote, SF Bay Area or Los Angeles).

[Portfolio](https://clement-portfolio.a2040404.workers.dev/) · [Play my arcade](https://hoof-game.a2040404.workers.dev/)
<!-- TODO: add LinkedIn and email links here -->

---

## How I build with AI

I treat AI agents like engineers on a small team. My job is to set the direction, define what "done" means and review the work before it ships.

- **Defined roles.** One model drafts product briefs and acceptance criteria. Claude Code plans features and reviews pull requests. Codex does the scoped implementation. The two coding agents review each other's PRs, and I approve scope, design and every merge.
- **Specs before code.** Each feature starts as a ticket with in-scope and out-of-scope items, UI states, acceptance criteria and a Figma link. Sprints are planned on a monday.com board, and each item is mirrored as a GitHub issue.
- **Evidence, not claims.** Agents have to pass typecheck, lint and tests, and attach before/after screenshots to UI changes. Handoffs between agents follow a fixed format: completed work, decisions, evidence, open risks and the next owner.
- **Guardrails and cost control.** Repo-level agent instructions (`AGENTS.md`) set context budgets, route light tasks to cheaper editor agents and heavy refactors to stronger ones, and require that agents check the current Expo docs rather than their training data.

The result is that I ship like a small team while keeping the judgment calls on product, UX and architecture for myself.

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| **LiftDice** | Strength-training app for iPhone with routines, rest timers, an interactive 3D muscle map and "Dice" controlled-random workouts. It is built with the multi-agent workflow above. *Private, demo on request.* | Expo, React Native, TypeScript, SQLite, Three.js |
| **WhereTo** | AI group trip planner with a storybook-style planner and a two-sided agency + traveler demo, on web and iOS. *Private, demo on request.* | Expo, React Native, TypeScript |
| **[Clement's Arcade](https://github.com/clement55688/clement-arcade)** | Seven browser mini-games with persistent leaderboards, served by a single Cloudflare Worker. [Play it](https://hoof-game.a2040404.workers.dev/) | JavaScript, Cloudflare Workers, D1 |
| **[clement-portfolio](https://github.com/clement55688/clement-portfolio)** | Personal site with tools, games and a live snowfall map. [Visit](https://clement-portfolio.a2040404.workers.dev/) | Next.js, TypeScript, Tailwind CSS, MapLibre, OpenNext |
| **[DJ Intake](https://github.com/clement55688/dj-intake-app)** | Local macOS app that turns DJ track requests into an organized staging library, with menu-bar quick-add and timestamp clips. | Python, Swift, yt-dlp, FFmpeg |

<a href="https://hoof-game.a2040404.workers.dev/"><img src="https://raw.githubusercontent.com/clement55688/clement-arcade/main/dist/social.png" alt="HOOF!, one of the games in Clement's Arcade" width="480"></a>

Practice repos: [react-library-oa-practice](https://github.com/clement55688/react-library-oa-practice) (React + Vitest) · [python-coding-interview-practice](https://github.com/clement55688/python-coding-interview-practice) (31 exercises with unit tests)

## Tech stack

- **Languages:** TypeScript, JavaScript, Python, Swift
- **Frontend and mobile:** React, React Native, Expo (EAS), Next.js, Tailwind CSS
- **Backend and platform:** Node.js, Cloudflare Workers, D1, SQLite
- **Testing and quality:** Vitest, Testing Library, node:test, Python unittest, ESLint
- **AI tooling:** Claude Code, OpenAI Codex, GitHub Copilot
- **Workflow:** GitHub PR reviews, monday.com sprints, Figma

## Experience and education

- **Rhombus Power** (2023–2026)
- **OCBridge** (2021–2022)
- **MCS**, University of Illinois Urbana-Champaign (2025)
- **Master's**, San Jose State University (2020)

## Get in touch

The best way to reach me is through my [portfolio](https://clement-portfolio.a2040404.workers.dev/). I'm happy to give a live demo of LiftDice or WhereTo.
