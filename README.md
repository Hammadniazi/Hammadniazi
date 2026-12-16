## Hi, I'm Hammad 👋

**Full-stack developer in Oslo.** I build software people use every day, mainly in TypeScript with React, Next.js, Node.js and PostgreSQL. I plan before I build, keep business rules small and testable, and ship through pull requests with tests in CI. I use Claude Code every day and review what it writes like any other pull request.

📄 [Portfolio](https://hammad-portfolio-site.netlify.app/) · 💼 [LinkedIn](https://www.linkedin.com/in/hammad-khan-dev) · ✉️ [Email](mailto:hammadniazi991@gmail.com)

---

### 🔧 In daily use

Three systems I built are in daily use. Their code is private, and I'm happy to walk through it in an interview.

**Full-stack developer (apprenticeship) at [Marriage4Life](https://marriage4life.app)**

- **Sophia, customer AI agent, live since November 2026.** One TypeScript service replaced five separate n8n workflows. It answers customers on WhatsApp, Instagram, website chat, office chat and email, and books, moves and cancels consultations through the company's API with Claude tool use. It ran in shadow mode before launch and has more than 250 tests, including replays of real conversations with personal data masked. Two of the old workflows are switched off and three are kept as a quick rollback.
- **Consultant monitoring service, in production since October 2026.** Scores each consultant's working day from CRM data and sends managers a daily report with a short AI-written note, plus weekly reports and a WhatsApp reminder after 20 minutes of inactivity. Each rule is a small, tested function, the service can only read the CRM, and every alert is recorded before it is sent, so none goes out twice. It runs in Docker on a Hetzner server.

**Freelance full-stack developer for a Norwegian law firm**

- **Advokatsystem, in daily use.** A case, time and billing system that replaced the firm's old practice-management software. It covers cases, time tracking, invoices and credit notes with KID, client funds, documents and reports, in Norwegian and English. Issued invoices can't be changed, invoice numbers have no gaps, and client funds can never go below zero, with a database trigger as a second check. Windows (Active Directory) login, access control per case, encrypted nightly backups and more than 330 tests.

`TypeScript` `Next.js` `Node.js` `Fastify` `PostgreSQL` `Prisma` `Docker` `Claude API` `Vitest`

---

### 🚀 Projects you can open

| Project | What it shows | Stack |
| --- | --- | --- |
| **[Strømpris](https://github.com/Hammadniazi/strompris-dashboard)** · [live](https://strompris-dashboard.vercel.app/) | Live Norwegian electricity prices and what a household actually pays after VAT, markup and grid rent. Zod at the API boundary, a daylight-saving bug caught in review and covered by tests, WCAG 2.1 AA. | React 19 · TypeScript · TanStack Query · Zod · Playwright |
| **[Holidaze](https://github.com/Hammadniazi/holidaze-booking-app)** · [live](https://holidazebooking.vercel.app/) | Booking platform with two user roles, designed in Figma first. More than 140 unit tests, Playwright end-to-end tests and CI on every pull request. | React 19 · TypeScript · TanStack Router · Zod · Tailwind CSS |
| **[InterviewAI Simulator](https://github.com/Hammadniazi/interview-preparation-simulater)** · [live](https://interviews-preparation-simulater.vercel.app/) | Pick a role and level, answer ten questions by typing or speaking, and get each answer scored on four dimensions, then a four-week study plan. It can also suggest questions from your own CV. | Next.js · TypeScript · Supabase · Groq |
| **[StudyGenie AI](https://github.com/Hammadniazi/StudyGenie-AI)** · [live](https://study-genie-ai-sage.vercel.app/) | One uploaded PDF becomes a summary, flashcards, a practice quiz and a study plan. | Next.js · TypeScript · Supabase Auth · Gemini |

**Also built:** a remote MCP server on Cloudflare Workers that works as a custom connector in Claude and ChatGPT. It has OAuth 2.1 sign-in with Better Auth and D1, so each user and company only sees its own data, and 55 automated tests.

---

### 🧰 Toolbox

- **Languages:** TypeScript · JavaScript · SQL · Python · HTML · CSS
- **Frontend:** React · Next.js · Vite · TanStack Query · Tailwind CSS · Recharts · Zod
- **Backend:** Node.js · Fastify · Express · Hono · REST APIs · webhooks · PostgreSQL with Prisma · Supabase · Cloudflare Workers · job queues
- **AI:** Claude API with tool use · MCP (remote servers, Streamable HTTP) · n8n · Groq and Gemini APIs
- **AI tools:** Claude Code · my own Claude Skills · custom connectors in Claude and ChatGPT · an issue-to-pull-request agent loop
- **Testing and DevOps:** Vitest · Playwright · Testing Library · GitHub Actions · Docker
- **Design and process:** Figma · WCAG 2.1 AA · Git · code review · Azure DevOps Boards

---

🎓 BS Computer Engineering, COMSATS University Islamabad (recognised by NOKUT) · Front-End Development, two years, Noroff (120 ECTS) · Agentic AI Architect programme, Panaversity (in progress)

🛢️ Before software: five years as a data acquisition engineer in oil and gas, responsible for data quality in multinational crews.
