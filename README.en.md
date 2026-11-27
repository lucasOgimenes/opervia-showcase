# Opervia — operations platform for appliance repair shops

> A modular, multi-tenant SaaS that runs the day-to-day of appliance repair businesses: from the customer's request to the delivery of the repaired appliance, with inventory, finance and online tracking.
> **In production** with its first customer, **Abralux Refrigeração** (Campo Grande, Brazil).

🇧🇷 [Leia em português](README.md)

![Dashboard overview](telas/inicio.png)

*The product UI is in Portuguese (Brazilian market).*

## The problem

Small repair shops track work orders on paper, WhatsApp and spreadsheets. The results are missed visits, unanswered quotes, untracked parts and no idea how much profit each job actually made.

## The solution

A platform focused on **operations**, not just a CRM. Each company subscribes only to the modules it needs, enabled through per-tenant *feature flags*.

| Module | What it does |
|---|---|
| **Work orders** | 8-stage workflow (received → diagnosis → quote → repair → delivery) enforced in the database; full audit trail; warranty |
| **Schedule & technician app** | Visits per technician and per day, address with map, technical record (error code, cause, fix) |
| **CRM** | Lead pipeline (the company website posts straight into the panel) and customer records |
| **Inventory** | Parts, suppliers, stock movements, automatic deduction when a part is used on a work order, restock alerts |
| **Finance** | Income and expenses; the work order's income is posted automatically on delivery |
| **Customer portal** | End customers track their work order by number and phone, no login needed |
| **Team & notifications** | 4 roles (owner, front desk, technician, finance), each seeing only what it needs; push notifications |
| **Reports** | Most problematic appliances, most used parts, technician productivity, most profitable areas |
| **Usability** | Single search box (name, phone, street or work-order number) and a per-user simplified mode for less tech-savvy staff |

<table>
<tr>
<td width="62%"><img src="telas/os-detalhe.png" alt="Work order"></td>
<td width="19%"><img src="telas/tecnico-celular.png" alt="Technician app on mobile"></td>
<td width="19%"><img src="telas/busca-celular.png" alt="Single search on mobile"></td>
</tr>
<tr><td>Work order: workflow, scheduling, technical record, parts and history</td><td>Technician app</td><td>Single search</td></tr>
</table>

## Architecture

```mermaid
flowchart LR
  subgraph Interfaces
    SITE["Company website<br/>(apps/site)"]
    PAINEL["Staff panel<br/>(apps/web)"]
    PORTAL["End-customer portal"]
  end
  SITE -->|quote request| PAINEL
  PAINEL --> CORE["packages/core<br/>pure business rules"]
  PAINEL --> PORTS["packages/integrations<br/>ports: WhatsApp, AI, maps"]
  CORE --> DATA["packages/data<br/>repositories"]
  DATA -->|"DATA_DRIVER=mock"| MOCK["In-memory adapter<br/>development and tests"]
  DATA -->|"DATA_DRIVER=supabase"| DB[("Supabase Postgres<br/>RLS + SQL functions")]
  DB --- EDGE["Edge Functions<br/>team access, push"]
```

Guiding decisions:

- **Business rules in a pure TypeScript core, mirrored in the database.** The same rule (e.g. "a work order can't be completed without recording the fix") applies in the panel and in the SQL functions. The database rejects it even if someone calls the API directly.
- **Real multi-tenancy.** Isolation between companies is enforced by Postgres *Row Level Security*, not just the UI. Time zone, default city and modules are configured per tenant.
- **Decoupled data layer.** An in-memory adapter for development and tests and a Supabase adapter for production, switched by an environment variable. The screens don't know which one is in use.
- **Integrations "ready to plug in".** WhatsApp, AI and Google Maps exist as interfaces (*ports*) with simulated implementations; adding a real provider means swapping one adapter.

## Quality and security

- **448 automated tests:**
  - 53 business-rule tests;
  - 25 data-layer tests;
  - **205 permission tests** that run the migrations on an in-memory Postgres (PGlite) and check each role's access matrix;
  - 165 end-to-end tests;
  - plus an automated crawl of every page for every role.
- **Database:** RLS on every table, controlled privileged functions, role permissions enforced in the database.
- **Panel:** security headers (CSP) and rate limiting on public routes.
- **Operations:** two-factor authentication on infrastructure accounts, automated weekly backups with restore verification, documented security audit.

## Applied AI (in progress)

Before building a **voice assistant** for the team (staff speak, and the system registers the customer, opens the work order or books the visit), I ran an evaluation on real audio clips and supplier invoices, comparing providers on accuracy, latency and cost:

| Task | Choice | Measured result |
|---|---|---|
| Audio → actions in the system | Whisper turbo (transcription) + Claude Haiku (interpretation, structured JSON output) | 13 of 14 scenarios correct · ~4 s · ~US$ 2 per 3,000 clips |
| Invoice photo → inventory items | Claude Sonnet (vision) | 9 of 9 invoices correct, checked against the photos |

Nothing is saved without a person confirming it, and schedule conflicts and phone validation are handled by system rules, not by the AI.

## Tech stack

Next.js 15 (App Router, Server Actions) · React 19 · TypeScript · Tailwind CSS · Zod · Turborepo + pnpm · Supabase (Postgres, Auth, RLS, Edge Functions, Storage) · Vercel · Upstash · PGlite · Node test runner

## More screens

| | |
|---|---|
| ![Work order list](telas/os-lista.png) | ![CRM](telas/crm.png) |
| Work orders filtered by stage | Lead pipeline (CRM) |
| ![Inventory](telas/estoque.png) | ![Reports](telas/relatorios.png) |
| Inventory with restock alerts | Decision reports |

*Screens from the demo mode, with fictitious data.*

## How it was built

I led the project from requirements gathering with the customer to running it in production, using **AI-assisted development** (Claude Code as a pair programmer). I was responsible for:

- product and requirements gathering with the customer;
- every business decision and prioritization based on user feedback;
- validating screens with the real users;
- deployment, the production database, backups and account security.

The first customer's website, which feeds the CRM: [abralux-site.vercel.app](https://abralux-site.vercel.app)

## Source code

Opervia is a commercial product, so the code lives in a private repository. **For technical evaluation in hiring processes, I grant read access on request.** Contact: [your e-mail] · [your LinkedIn]

---

© 2026 [Seu nome completo]. All rights reserved. See [LICENSE](LICENSE).
