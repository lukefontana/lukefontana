# Luciano E. Fontana

### AI Engineer · Forward Deployed Engineer · Full-Stack & Integrations

Software engineer with **20+ years** of experience building business software, integrations and automation, now focused on **AI Engineering and Forward Deployed Engineering**: working close to the customer, understanding how the operation actually runs, and shipping AI systems that hold up in production.

I usually take projects from an ambiguous business requirement to a maintainable production system: discovery with non-technical stakeholders, architecture, build, deployment and long-term support.

🎓 **Anyone AI Fellow** (AI Engineering, top 3% of LATAM applicants) · program ends January 2027
📍 Buenos Aires, Argentina · open to remote work with international teams

[Portfolio](https://lucianofontana.dev) · [LinkedIn](https://www.linkedin.com/in/lucianofontana/)

---

## AI in production

AI where it produces a measurable operational benefit, with deterministic code and humans in the loop where it matters.

- **Gemini credit assistant:** the LLM classifies intent with structured outputs; identity checks and loan math run in deterministic PHP, so the model never computes money.
- **Autonomous support agents (n8n + Zoho Desk):** intent classification, a rules engine, LLM response caching and structured escalation to human agents.
- **Bot-to-human handoff:** FlashBot conversations move into Zoho Desk tickets enriched with customer and shipment context, so the operator never starts from zero.
- **AI-assisted engineering:** I use Claude Code daily with agents and hooks, behind a safety net of tests, small reversible commits and versioned SQL with rollback scripts.

## Anyone AI Fellowship

Hands-on AI Engineering program covering LLMs, AI agents, evaluation and deployment of AI systems.

- **Assignment 1, AI-assisted refactor of PrettyTable (Python 3.13):** locked a 338-test baseline first, then refactored in small, separately committed steps validated with `pytest`, `mypy` and `Ruff`, using Claude Code with agents and hooks.

## Products I build and run

### FlashBot: WhatsApp automation platform

In production for logistics, retail and e-commerce clients.

- Campaigns over the **Meta WhatsApp Cloud API**, with a rules engine that reacts to interactive replies
- Async workers, webhooks, multi-provider routing and opt-out compliance
- Multi-tenant admin panels per client (campaigns, batches, templates, rates, users)
- Live API reporting dashboards: today vs. yesterday at the same hour, hourly and daily trends
- Mobile-first admin UI: one shared layer turns every DataTable into responsive cards

### DynamoCRM: modular business platform (since 2014)

A modular CRM and business application core in PHP and MySQL, with shared users, roles, reporting and integrations, adapted to many verticals:

- Clinical and research labs, including QR sample tracking for INTA
- Retail, POS and store management
- Collections and payment portals
- HR, mutual-aid organizations and membership management
- Veterinary clinics, sports clubs and player management
- Port operations, with checklists and operational alerts

### Integration and data platforms

- **MultiSync:** price scrapers and sync processes that compare supplier data against an ERP and keep e-commerce catalogs with thousands of SKUs up to date
- REST APIs and middleware between ERPs, PrestaShop, CRMs, Zoho, Botmaker and banking and identity services
- Payment portals, authentication front ends and landing pages for financial and government clients
- Microservices in **FastAPI** and **Node.js**

## Experience

**DS&R: Founder & Lead Engineer (AI, Integrations & SaaS)** · 2014 – present
Forward-deployed work with client teams: on-site discovery, mapping real workflows, scoping, and owning solutions through architecture, build, deployment and support.

**Equifax Veraz: Back-end Developer & Team Lead** · 2012 – 2016
Led a 5-person team building PL/SQL data products and reports for financial and commercial clients. 2012 Productivity Recognition award.

## Core stack

**AI and automation**
`LLM APIs (Claude, Gemini, OpenAI)` · `Structured outputs` · `AI agents` · `n8n` · `Claude Code` · `Human-in-the-loop workflows`

**Backend**
`PHP 7/8` · `Laravel` · `SlimPHP` · `Python` · `FastAPI` · `Node.js` · `C# / .NET`

**Frontend**
`JavaScript` · `React` · `Next.js` · `jQuery` · `HTML5` · `CSS3` · `Bootstrap` · `Materialize`

**Data**
`MySQL` · `MariaDB` · `PostgreSQL` · `SQL Server` · `Oracle PL/SQL` · `Redis`

**Integrations**
`REST APIs` · `Webhooks` · `Meta WhatsApp Cloud API` · `Zoho Desk API` · `OAuth 2.0` · `JWT`

**Operations and quality**
`Linux` · `Apache` · `Nginx` · `Docker` · `Google Cloud` · `Cloudflare` · `Git` · `pytest` · `mypy` · `Ruff`

## Engineering approach

- Pragmatic architecture over unnecessary complexity
- LLMs for language, deterministic code for anything that must be exact
- Tests and a baseline before refactoring; small commits that can be reverted on their own
- Database changes as versioned SQL with a matching rollback script
- Secure handling of authentication, sessions, secrets and data
- Changes to legacy systems without disrupting production

## Public repositories

Most of my production work is built for clients and stays private because it contains proprietary business logic and integrations. Some public examples:

- [MayDay Login for Neotel](https://github.com/lukefontana/mayday_login_neotel): Next.js authentication portal with domain-based service integration
- [Portech SMS API](https://github.com/lukefontana/API_SMS_PORTECH): PHP integration for sending SMS through Portech hardware gateways
- [MayDay Cloudflare Login](https://github.com/lukefontana/login-mayday-cloudflare): authentication interface prepared for Cloudflare deployment

## Education and certifications

- **Anyone AI**: AI Engineering Fellowship (in progress, ends January 2027)
- **MITx (edX)**: Introduction to Computer Science and Programming Using Python (2024)
- **UTN Buenos Aires**: PHP & MySQL Advanced (2015)

## Contact

Available for AI engineering, forward-deployed and solutions roles, systems integration and technical consulting.

[Visit my portfolio](https://lucianofontana.dev) · [Connect on LinkedIn](https://www.linkedin.com/in/lucianofontana/)
