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

- Clinical and research labs, including QR sample tracking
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

## Project portfolio

Every implementation I have built and maintain, described by industry and what makes it different. Client names are left out on purpose.

### AI and conversational agents

- **Multi-profile AI live agent (consumer lending and logistics):** Gemini + Chatwoot + Meta WhatsApp. Bot profiles are switched by configuration, service gateways have a mock mode for safe testing, and an admin console shows live activity, prompt editing and system status, protected with Basic Auth in production.
- **Rules panel and API for a Zoho chatbot (logistics):** operators edit the bot's decision rules from a web panel, and the bot reads them through an API, so flows change without redeploying.
- **Zoho Desk ticket sync with carrier tracking (logistics):** a cron reads open and closed tickets, pulls shipment events from the carrier's API and updates custom fields in Zoho. It is reentrant: it saves its state when it reaches its 3-minute time budget and resumes on the next run. Daily logs, status statistics and a backoffice.

### WhatsApp messaging (FlashBot)

- **Multi-tenant campaign platform (contact center, several retail and e-commerce brands):** web backoffice, a Slim + JWT API to upload records as JSON or CSV, and an outbound runner that picks the sending device and Meta template. Each brand is its own instance, with per-instance configuration and secrets kept out of version control. Includes live stats dashboards and a mobile-first admin UI.
- **WhatsApp decision-tree bots (parcel carrier, two service lines):** separate bots for registered and express parcels, each with its own decision trees and QA test suite.
- **FlashBot admin panel with dynamic queues (parcel carrier):** inbound and outbound flows, user management and automated backups.
- **Messaging analytics dashboards:** per-bot message dashboards built on the Wassenger API, and a FlashBot-to-Zoho dashboard with visit analytics.

### DynamoCRM implementations

- **Virology lab CRM (research institute):** customers submit analysis orders, technicians load results, and the system produces downloadable reports and sends email notifications. Dockerized with an Azure Pipelines build, later moved to a cloud LAMP version.
- **Biosafety lab sample management (research institute):** full traceability of biological samples by virus, species and origin, QR label printing, storage boxes shown as a position grid, depots, human and animal patients, PDF/Excel reports and dashboards. Rebuilt in 2026 on the new DynamoCRM core.
- **Mutual-aid association:** member management with self-registration and unsubscribe, a legacy module for economic-aid requests with CSV imports and tests, and a public landing page connected to the CRM through an API.
- **Veterinary sector:** a clinic portal (pet owners, patients, appointments), a CRM for a veterinary medical team, and a fee-management app for a cooperative team with shifts, dynamic fee rules, settlements and role-based access.
- **Football player management:** a CRM to track players, with a modern front-end build (webpack, gulp, ESLint, Prettier).
- **Port operations:** operations management with document parsing and catalog validation, plus a proposed module for operational checklists and alerts.
- **Retail and POS (Dynamo Stores):** point of sale with multiple payment methods and atomic sale confirmation that updates stock, cash and audit records in one transaction. Low-stock alerts, cash sessions and KPI dashboards.
- **Contact center for an electronics retail chain:** an early Dynamo version (2016) for call-center operations.
- **Response tracking app:** tracks users' answers by a unique ID.
- **DynamoCRM commercial website:** SME-focused site organized around five solution areas, with demo requests.

### Financial services and payments

- **Debt payment portal (collections):** debtors see their obligations, simulate payment plans and pay through several payment gateways. Server-side DataTables and per-entity customization.
- **Billing and invoicing for a CX platform reseller:** reads consumption from the Botmaker API and applies per-client rates, with costs, sales, balances and a rate manager.
- **Bank customer-acquisition landing:** a landing page with its own API and legal flows.
- **Access portals (Next.js):** domain-based login that validates credentials against one of two web services depending on the user's domain, deployed on Cloudflare.
- **Agent toolbar for a contact-center telephony platform:** a CRM toolbar integrated with the dialer.
- **Housing CRM portal:** a customer portal for a housing company.

### Data integration and e-commerce

- **MultiSync (technology distributor):** supplier connectors (XML and JSON feeds, test fixtures and a guide for adding new suppliers) and price scrapers compared against the ERP for dropshipping. Two-way sync with PrestaShop, a rule that excludes suppliers with data older than 72 hours, monitoring dashboards and a REST API that controls the scraping and sync jobs.
- **Generic REST API:** Slim with Bearer-token validation and QA tests.
- **SMS gateway API:** sends SMS through Portech GSM hardware (public repo).

### Websites

- My company's website, my portfolio with a blog and admin area, insurance quote landings, a regional sports league site with member login, an artist's site with a voting demo, and an online CV for a veterinary professional.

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
