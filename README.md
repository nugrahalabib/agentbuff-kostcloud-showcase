<!-- Showcase repository: the product is real and in use, its source code is private. -->

<a href="https://kos.agentbuff.id"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="AgentBuff KostCloud. Boarding house management in the cloud for kos owners, with an MCP server their AI agent can use."></picture></a>

<p align="center"><a href="https://kos.agentbuff.id"><b>Open kos.agentbuff.id</b></a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

<p align="center"><a href="#the-business">The business</a> · <a href="#product-tour">Product tour</a> · <a href="#for-developers">For developers</a></p>

## Overview

KostCloud is a web app for boarding house (kos) owners in Indonesia. Each owner gets a separate workspace for rooms, tenants, payments and reports, and can let an AI agent do the same work over MCP.

It started as the system of a single boarding house and was rebuilt as a multi-tenant service. Public reservations and tenant accounts were removed: tenants are internal records kept by the owner, and the built-in chat assistant gave way to an MCP server that any agent can connect to.

Owners get KostCloud from the AgentBuff marketplace and sign in with their AgentBuff account. Admins they add sign in with email and password and work on the same boarding house.

| | |
| --- | --- |
| **Status** | Live at [kos.agentbuff.id](https://kos.agentbuff.id) |
| **Role** | An AgentBuff product. Nugraha Labib Mujaddid leads AgentBuff and connected KostCloud to the AgentBuff marketplace: access gate, sign-in with AgentBuff and automatic MCP connection. |
| **Period** | Since Jul 2026 |
| **Source** | Private. This repository presents the product; the code is not published. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/features-dark.svg"><img src="assets/features-light.svg" width="100%" alt="What AgentBuff KostCloud does: Owner and admin roles, Rooms and room types, Payments that place tenants, Tenant biodata by link, Cash flow and reports, Reminders and notifications, MCP for AI agents, Marketplace access gate."></picture>

## The business

AgentBuff KostCloud is a web app for boarding house (kos) owners in Indonesia. The owner keeps rooms, tenants, payments, expenses and reports in one workspace, can add admins who help run the kos, and can hand the same work to an AI agent through an MCP server. Every owner has a separate workspace, and access comes from the AgentBuff marketplace.

### The problem

KostCloud began as the system of one boarding house. That app was built around a single owner: tenants had their own accounts and booked rooms online, admins had more rights than the owner, and a chat assistant was built into the panel. It could not serve a second owner.

The rebuild turned it into a service for many owners. Every table that holds kos data carries the owner it belongs to, public reservations and tenant logins were removed, the owner got full rights in the panel, and the built-in assistant gave way to an MCP endpoint, so the owner can use whichever AI agent they already have.

The rules that matter most in daily work moved into one place: a tenant is placed in a room only when a payment is recorded, an extension continues from the end of the paid period, and a full room refuses a new tenant whether the request comes from the panel or from an agent.

### Who uses it

| Role | What they do with it |
| --- | --- |
| **Kos owner** | Signs in with AgentBuff, sets up room types and rooms, records tenants and payments, reads cash flow and reports, and creates MCP tokens for an AI agent. |
| **Admin staff** | Signs in with the email and password the owner gave them, does the daily work on the same kos, and every page they open lands in the owner's audit trail. |
| **Tenant** | Has no account. Receives a private link from the owner and fills in their own biodata and documents from a phone. |
| **AI agent** | Connects to /mcp with the owner's bearer token and can read the dashboard, add rooms and tenants, record payments and pull report data for that kos only. |
| **AgentBuff** | Signs the owner in, answers whether the owner still has access, and can create the MCP token for the owner's agent automatically. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/before-after-dark.svg"><img src="assets/before-after-light.svg" width="100%" alt="Before and after: One boarding house per installation, locked to a single owner. becomes Many owners on one service, each in a separate workspace.; Tenants booked online and had their own accounts. becomes Tenants are internal records; they only get a private biodata link.; A chat assistant built into the owner panel. becomes An MCP server with 14 tools that any AI agent can connect to.; Placement logic repeated in several payment paths. becomes One allocation service used by the panel, approvals and MCP.; Owner sign-in with Google only. becomes Owner sign-in with AgentBuff, with access checked against the marketplace.."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/journey-dark.svg"><img src="assets/journey-light.svg" width="100%" alt="How work flows: Get KostCloud, Set up, Record tenants, Record payment, Watch the kos, Hand work to an agent."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/value-dark.svg"><img src="assets/value-light.svg" width="100%" alt="What it changes: 14 MCP tools, each scoped to the token owner; 4 types of reports, each as PDF and Excel; 7 base colors an owner can choose, light or dark theme."></picture>

### Model and status

KostCloud is sold as an app on the AgentBuff marketplace. The owner's access is checked against AgentBuff; when it ends, the panel and the MCP endpoint freeze and the data stays. The product page is live at kos.agentbuff.id.

## Product tour

### 1. Sign in and first setup

Owners start on the landing page and sign in with AgentBuff; admins use the email form in the same dialog. A new owner sees a four-step checklist on the dashboard and a guided tour that explains each part of the screen.

- One sign-in dialog: AgentBuff for owners, email and password for admins.
- A new owner gets a workspace on first sign-in.
- Checklist steps tick themselves as room types, rooms, tenants and payments appear.
- The guided tour runs once per user per page and can be replayed from the Panduan button.

<img src="assets/screens/01-landing.jpg" width="100%" alt="Landing page of KostCloud. Two agent names and a sample kos name on the page are masked.">

<sub>Landing page of KostCloud. Two agent names and a sample kos name on the page are masked.</sub>

<p><img src="assets/screens/02-onboarding-tour.jpg" width="100%" alt="A new owner's first dashboard: the four-step setup checklist with the guided tour on step 2 of 12."></p>

<sub>A new owner's first dashboard: the four-step setup checklist with the guided tour on step 2 of 12.</sub>

### 2. Dashboard, rooms and room types

The executive dashboard shows income, pending income, expenses, net result and a projection for next month, with a monthly cash flow chart and room occupancy. Rooms are grouped by floor, and each card shows the tenant, payment state and move-in date.

- Room status: available, occupied or maintenance.
- Room types carry monthly and daily prices, capacity, facilities and photos.
- Filters by floor, status, type and payment state.
- Recent admin activity next to the numbers.

<img src="assets/screens/03-dashboard.jpg" width="100%" alt="Owner dashboard with demo data: totals for the month, cash flow by month and room occupancy.">

<sub>Owner dashboard with demo data: totals for the month, cash flow by month and room occupancy.</sub>

<p><img src="assets/screens/04-rooms.jpg" width="49%" alt="Rooms by floor with the tenant, payment state and move-in date of each room."> <img src="assets/screens/13-dark-blue.jpg" width="49%" alt="The same dashboard in the dark theme with the blue base color."></p>

<sub>Left: Rooms by floor with the tenant, payment state and move-in date of each room. · Right: The same dashboard in the dark theme with the blue base color.</sub>

### 3. Tenants and biodata by link

Tenants are records kept by the owner, not accounts. The tenant list shows room, contact, payment state and due date. From a tenant's page the owner creates a private link and sends it, for example over WhatsApp, so the tenant fills in their biodata and uploads documents from a phone.

- Counters for active tenants, new tenants, leases ending this week and late payers.
- WhatsApp shortcut that prepares a reminder for a late payer.
- The owner's tenant page creates the private link and offers to send it over WhatsApp.
- Identity documents open only for the owner and admins of that kos.

<img src="assets/screens/05-tenants.jpg" width="100%" alt="Tenant list with room, contact, payment state and due date. Names are invented and numbers are placeholders.">

<sub>Tenant list with room, contact, payment state and due date. Names are invented and numbers are placeholders.</sub>

<p><img src="assets/screens/06-biodata-form-phone.jpg" width="100%" alt="The biodata form a tenant opens from the private link, at phone size."></p>

<sub>The biodata form a tenant opens from the private link, at phone size.</sub>

### 4. Payments that place tenants

Recording a payment is how a tenant gets a room. The form fills the amount from the room price and the number of months, asks for a proof image, and on save places the tenant and sets the paid period. A second payment for the same tenant continues from the end of the first period.

- Methods: cash, bank transfer or card machine (EDC).
- Large proof photos are compressed in the browser before upload.
- A full room refuses the payment and nothing is saved.
- Transaction cards show method, room, paid period and reference.

<img src="assets/screens/07-record-payment.jpg" width="100%" alt="Manual payment for a demo tenant: room 104, two months, amount filled from the room price.">

<sub>Manual payment for a demo tenant: room 104, two months, amount filled from the room price.</sub>

<p><img src="assets/screens/08-transactions.jpg" width="100%" alt="After saving: the tenant is placed, and an extension for another tenant starts where the first paid period ended."></p>

<sub>After saving: the tenant is placed, and an extension for another tenant starts where the first paid period ended.</sub>

### 5. Cash flow, reports and notifications

The cash flow page splits income, operating expenses and capital spending for a month, with PDF and Excel export. The report generator builds financial, room status, tenant or combined reports for a month or a whole year, with a preview in the browser and files to download. Notifications collect payments, agent actions and leases that end in 30 or 7 days.

- Expense categories for operations (utilities, payroll, maintenance, cleaning, marketing) and for capital spending.
- Reports are generated as PDF with DomPDF and as Excel with PhpSpreadsheet.
- Notification tabs for urgent items, finance and system messages.
- Lease-ending notices link straight to the tenant.

<img src="assets/screens/09-cash-flow.jpg" width="100%" alt="Cash flow for November 2026 with expense analysis by category (demo figures).">

<sub>Cash flow for November 2026 with expense analysis by category (demo figures).</sub>

<p><img src="assets/screens/10-notifications.jpg" width="100%" alt="Notification center: a lease that ends in 30 days and payments recorded by an AI agent."></p>

<sub>Notification center: a lease that ends in 30 days and payments recorded by an AI agent.</sub>

### 6. Team, MCP and access

The owner adds admins, switches them off and resets their passwords, and reads an audit trail of what each admin opened or changed. The MCP page gives the server URL, a configuration example and tokens the owner can revoke. Each owner can pick a base color, and the whole panel follows the light or dark theme.

- Audit trail with time, actor, activity and detail, exportable as PDF.
- MCP tokens are Sanctum personal access tokens, shown once and revocable.
- Agent actions appear in notifications and the audit trail marked as AI agent actions.
- When AgentBuff reports that access has ended, the panel and /mcp answer with a frozen state.

<img src="assets/screens/11-team-audit.jpg" width="100%" alt="Team and access: demo admins and the audit trail of one admin's session. IP addresses are masked.">

<sub>Team and access: demo admins and the audit trail of one admin's session. IP addresses are masked.</sub>

<p><img src="assets/screens/12-mcp-calls.png" width="49%" alt="Real responses from the local /mcp endpoint: the 14 tools, a summary, an extension and a refused placement."> <img src="assets/screens/14-access-frozen.jpg" width="49%" alt="Owner panel after the local AgentBuff stand-in reported that access had ended. The data stays."></p>

<sub>Left: Real responses from the local /mcp endpoint: the 14 tools, a summary, an extension and a refused placement. · Right: Owner panel after the local AgentBuff stand-in reported that access had ended. The data stays.</sub>

## For developers

### Architecture

KostCloud is a Laravel 12 monolith on PHP 8.3 with MySQL 8. Screens are Blade templates with Alpine.js and Tailwind CSS 3, built by Vite; driver.js runs the guided tours. The owner panel lives under /owner and the admin panel under /admin, each behind a role middleware.

Multi-tenancy is a column, not a database per customer: kos data carries owner_id, and User::resolveOwner() maps an admin to the owner they work for. Controllers, the report service and every MCP tool scope their queries through that owner.

The MCP server uses the Laravel MCP package at /mcp, behind Sanctum bearer tokens and the same AgentBuff access middleware as the web panel. Tools write through the same services as the web forms, so placement rules, audit logging and notifications behave the same for people and agents.

Sign-in for owners is OpenID Connect with AgentBuff (authorization code with PKCE). The access gate asks AgentBuff for the owner's status and caches the answer, and a server-to-server endpoint lets AgentBuff create an MCP token after it proves itself with a signed assertion.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How AgentBuff KostCloud is built."></picture>

### Data model

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/data-model-dark.svg"><img src="assets/data-model-light.svg" width="100%" alt="Data model: User, PemilikKos, TipeKamar, Kamar, Penyewa, Transaksi, BuktiBayar, Pengeluaran, Laporan, Notification, AdminActivityLog."></picture>

### Key flows

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-1-dark.svg"><img src="assets/flow-1-light.svg" width="100%" alt="Recording a payment that places a tenant: Owner, admin or the create-transaksi MCP tool submits tenant, room, amount, months and method. Then Inside one database transaction the paid period is computed from the end of the tenant's latest verified period, or from today. Then The payment is saved as verified and RoomAllocationService places the tenant if they are not in the room yet. Then If the room has no free slot the service fails and the whole transaction rolls back. Then Notifications and an audit entry are written, marked as agent actions when the call came from MCP."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-2-dark.svg"><img src="assets/flow-2-light.svg" width="100%" alt="Owner sign-in with AgentBuff: The owner presses Masuk dengan AgentBuff; the app stores state, nonce and a PKCE verifier in the session. Then AgentBuff signs the owner in and sends an authorization code back. Then The app exchanges the code at the token endpoint with its client credentials and checks issuer, audience, expiry and nonce. Then The owner is matched by AgentBuff subject, then by verified email; a first-time owner gets a new workspace. Then On later requests the gate asks AgentBuff whether access is still active and freezes the panel and /mcp when it is not."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-3-dark.svg"><img src="assets/flow-3-light.svg" width="100%" alt="Automatic MCP connection: AgentBuff calls POST /api/agentbuff/mcp-token with a short-lived ES256 assertion as the bearer. Then The app checks the signature against AgentBuff's published keys, the audience, issuer, purpose and lifetime, and refuses a token id it has seen before. Then Rate limits apply per IP and per owner. Then The owner's previous automatic token is revoked and a new Sanctum token is returned for AgentBuff to install on the owner's agent."></picture>

### Security

- Every owner query is scoped by owner_id, and MCP tools resolve the owner from the bearer token's user.
- Owners cannot use the password form; admin sign-in is rate limited per email and IP, and failed admin logins are logged.
- Payment proofs are served from private storage, and proofs and identity documents open only for the owner or admins of the same kos.
- The biodata form is reached by a random token in the link and is rate limited.
- A security headers middleware adds hardening headers to every response, with HSTS in production.
- The demo data seeder refuses to run unless the environment is local or testing, or an explicit override is set.

### Quality

- PHPUnit feature tests cover the automatic MCP token endpoint (valid, forged, expired and replayed assertions, unknown owners, rate limits) and the standard authentication screens.
- On a MySQL test database the MCP token tests pass; phpunit.xml still points at in-memory SQLite, which some MySQL-only migrations do not support.

### Deployment and operations

Docker Compose with two services: a PHP 8.3 CLI image that builds the front-end assets in a Node 20 stage and serves the app, and MySQL 8.

The entrypoint waits for MySQL, migrates, seeds only a fresh database, clears caches and starts the server.

A daily scheduled command looks for leases that end in 30 or 7 days and notifies the owner.

### Decisions

| Decision | Why |
| --- | --- |
| Tenants as records, not accounts | The product is for running a kos internally, so public reservations and tenant logins were removed and a private biodata link covers what tenants still need to do. |
| MCP instead of a built-in assistant | Owners keep the AI agent they already use, and the app does not hold any AI keys. |
| One allocation service | Manual payments, approvals and the MCP tool all place tenants through the same code inside the caller's transaction, so the rules cannot drift apart. |
| owner_id column for tenancy | It reused the existing schema, which already carried owner_id on many tables, instead of moving to a database per owner. |
| AgentBuff as the door | Sign-in, access checks and token installation come from the marketplace, so KostCloud keeps no billing logic of its own. |
| Freeze, do not delete | When access ends the panel and MCP refuse requests but the kos data stays, so an owner who renews continues where they stopped. |

### Built with

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="AgentBuff KostCloud stack."></picture>

### Engineering highlights

- Manual payments, payment approvals and the MCP payment tool all place tenants through one service inside a database transaction, so a full room rolls the payment back.
- Every MCP tool resolves the owner from the bearer token, so an agent only sees the boarding house of the person who issued the token.
- Automatic MCP connection accepts only short-lived ES256 assertions from AgentBuff and refuses a replayed token id; feature tests cover forged, expired and replayed assertions.
- Payment proofs are streamed from private storage, and proofs and identity documents open only for the owner or admins of the same kos.
- Each owner picks one of seven base colors and a light or dark theme; admins inherit the owner's color.

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>

## Related

- [AgentBuff](https://github.com/nugrahalabib/agentbuff-showcase)
- [Kasir POS](https://github.com/nugrahalabib/agentbuff-pos-showcase)
- [Absentra](https://github.com/nugrahalabib/Agentbuff-Absentra)
- [All my work on GitHub](https://github.com/nugrahalabib)
