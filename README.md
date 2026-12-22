<h1 align="center">Ezequiel Pacheco</h1>

<p align="center">
  <strong>Full Stack Developer | Backend and integrations</strong><br>
  I take business problems to software in production.
</p>

<p align="center">
  <a href="https://portfolio-eze-pacheco.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Open Ezequiel Pacheco's portfolio">
  </a>
  <a href="https://www.linkedin.com/in/ezepacheco-dev">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="Visit Ezequiel Pacheco on LinkedIn">
  </a>
  <a href="mailto:ezequielpacheco.dev@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Ezequiel Pacheco">
  </a>
</p>

## What I work on

- Modular APIs and backend services with clear domain boundaries
- PostgreSQL data modeling, transactions, migrations and performance
- Authentication, RBAC, multi-tenancy and secure integrations
- React and Next.js interfaces connected to real product workflows
- Background jobs, real-time systems, testing, observability and delivery

## Selected systems

### [El Picoteo](https://elpicoteo.com.ar) · Production

Ordering site, admin panel and API for my own food business.

- Built it with TypeScript, React, Fastify and PostgreSQL.
- If the server does not answer within 3 seconds, the order goes out through WhatsApp.

### El Editor · Production

CMS behind several news portals, including [El Editor Platense](https://eleditorplatense.com). Team project at DELSUD.

- Built the editorial API with role-based permissions and data isolation between portals.
- Added autosave, revision history and concurrent edit control.
- Worked on the React panel, the Next.js portals and WebSub delivery.

### Elementos · Launching soon

Marketplace for building supply stores, with a panel for each merchant. I am the main backend developer in the DELSUD team.

- Built most of the API: accounts, catalog, stock, orders, Mercado Pago payments and claims.
- Built the background job system. If a worker stops, another one resumes the job.
- Implemented per-branch permissions and held seller funds while a claim is open.
- Built the point of sale and stock screens in the React panel.

### ARCA invoicing · Launching in mid-January 2027

Electronic invoicing inside the Trust Fund CRM. I am the only developer.

- Building the Node.js and PostgreSQL service, the React microfrontend and the CRM integration.
- If ARCA does not answer, the service looks the invoice up before retrying, to avoid issuing a duplicate.

I also worked on the Go, Redis and LiveKit real-time backend of MineCall, as part of a team.

## How I work with agents

I build with Claude Code and Gemini. I define what gets built, set the controls and check that it works.

- The agent interviews me until the plan is settled. El Picoteo had 16 decisions closed before any code.
- A hook blocks destructive commands. Another runs the checks at the end of each turn and returns failures to the agent.
- A model from another provider reviews payments, permissions and data. In El Picoteo it found 11 problems my tests had missed. I fixed eight and documented the other three.
- I measure the method too. Adding an advisor model cost 36% more across three tasks with the same quality, so I dropped it.

I started from work by [Matt Pocock](https://github.com/mattpocock/skills), [pstack](https://github.com/cursor/plugins/tree/main/pstack), [Gentle-AI](https://github.com/Gentleman-Programming/gentle-ai) and [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Core toolkit

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/AWS%20S3-FF9900?style=flat-square" alt="AWS S3">
</p>

**Backend:** Express, Fastify, REST, WebSocket, OpenAPI<br>
**Frontend:** Next.js, React, Astro<br>
**Delivery:** E2E testing, Docker, CI, observability, AWS S3

## Currently

I’m a Full Stack Developer at **DELSUD**, working primarily on backend, data and integrations while contributing across the complete product surface.

Based in Buenos Aires, Argentina.
