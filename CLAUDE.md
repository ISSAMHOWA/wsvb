# WasCRM — Project Bible for Claude Code

## What is WasCRM?
A WhatsApp-native CRM for small businesses in MENA. Replaces the chaos of managing customers via WhatsApp manually. Think HubSpot, but built specifically for WhatsApp + Arabic-first markets.

**Core promise:** A business owner in Riyadh or Cairo can manage 500 customers, automate follow-ups, and track deals — all through WhatsApp — in under 10 minutes of setup.

---

## Tech Stack (non-negotiable)

### Frontend
- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript (strict mode, no `any`)
- **Styling:** Tailwind CSS + shadcn/ui components
- **State:** Zustand for global, React Query (TanStack) for server state
- **Realtime:** Socket.io client for live chat updates
- **Forms:** React Hook Form + Zod validation

### Backend
- **Runtime:** Node.js 20 LTS
- **Framework:** Fastify (not Express — faster, typed)
- **Language:** TypeScript
- **ORM:** Prisma with PostgreSQL
- **Queue:** BullMQ + Redis (for async jobs)
- **Auth:** JWT + refresh tokens, multi-tenant by workspace

### Database & Services
- **Primary DB:** PostgreSQL via Supabase
- **Cache/Queue:** Redis (Upstash for production)
- **File Storage:** Cloudflare R2
- **Email:** Resend
- **WhatsApp:** WhatsApp Business API (via 360dialog or Meta directly)

### Deploy
- **Frontend:** Vercel
- **Backend:** Railway (or Render as fallback)
- **DB:** Supabase
- **CDN/DNS:** Cloudflare

---

## Project Structure

```
wascrm/
├── apps/
│   ├── web/          # Next.js frontend
│   └── api/          # Fastify backend
├── packages/
│   ├── db/           # Prisma schema + migrations
│   ├── types/        # Shared TypeScript types
│   └── utils/        # Shared utilities
├── CLAUDE.md
└── package.json      # Turborepo monorepo
```

---

## Core Data Models

```
Workspace (tenant)
  └── Users (team members, roles: owner/agent/viewer)
  └── Contacts (customers)
       └── Conversations (WhatsApp threads)
            └── Messages
  └── Pipelines (sales stages)
       └── Deals (linked to contacts)
  └── Automations (trigger → action rules)
  └── Tags
  └── CustomFields
```

---

## Multi-Tenancy Rules
- Every DB query MUST be scoped by `workspaceId`
- Never return data across workspaces
- Use Row Level Security (RLS) in Supabase as a safety net
- Workspace slug is used in URLs: `app.wascrm.com/[workspace-slug]/...`

---

## API Design Rules
- All routes prefixed: `/api/v1/`
- Auth header: `Authorization: Bearer <token>`
- Response format always:
  ```json
  { "data": {}, "meta": {}, "error": null }
  ```
- Error format:
  ```json
  { "data": null, "error": { "code": "NOT_FOUND", "message": "..." } }
  ```
- Pagination: cursor-based (not offset) for conversations/messages
- Rate limiting: 100 req/min per workspace on WhatsApp endpoints

---

## WhatsApp Integration Rules
- Use webhooks for incoming messages (POST /api/v1/webhooks/whatsapp)
- Verify webhook signature on every request
- Store raw webhook payload before processing (for debugging)
- Message status updates: sent → delivered → read
- 24-hour session window: track last customer message timestamp
- Template messages required outside 24h window

---

## UI/UX Principles
- **Arabic-first:** RTL layout support from day 1 (dir="rtl" on html)
- **Mobile-ready:** All views work on tablet (business owners use iPad)
- **Fast:** Optimistic updates on message send (don't wait for API)
- **Inbox layout:** Left sidebar (contacts list) + right panel (chat) — like WhatsApp Web
- **Color system:**
  - Primary: `#25D366` (WhatsApp green)
  - Surface: neutral grays
  - Danger: red for unread/urgent
  - Success: green for deal won

---

## Feature Priority (build in this order)

### Phase 1 — MVP (weeks 1-4)
1. Auth: signup, login, workspace creation
2. WhatsApp connection: link WA Business account
3. Inbox: receive & send messages, basic contact auto-creation
4. Contacts: list, view, edit, tag
5. Basic pipeline: kanban board with deal cards

### Phase 2 — Growth (weeks 5-8)
6. Automations: if new message → assign agent, if no reply 24h → send reminder
7. Bulk messaging: send template to a segment
8. Notes & tasks on contacts
9. Team: invite agents, assign conversations

### Phase 3 — Scale (weeks 9-12)
10. Reports: response time, deal conversion, agent performance
11. AI: message suggestions, contact summary
12. Integrations: Zapier webhook, basic API for power users

---

## Code Quality Rules
- No `console.log` in production code — use `pino` logger
- Every API route has Zod input validation
- Every DB query has a try/catch with proper error codes
- No raw SQL — use Prisma client only
- Tests: write at minimum a smoke test for each API route
- Commits: conventional commits format (`feat:`, `fix:`, `chore:`)

---

## Environment Variables Pattern

```env
# Backend
DATABASE_URL=
REDIS_URL=
JWT_SECRET=
JWT_REFRESH_SECRET=
WHATSAPP_API_TOKEN=
WHATSAPP_WEBHOOK_VERIFY_TOKEN=
R2_BUCKET=
R2_ACCOUNT_ID=
R2_ACCESS_KEY=
R2_SECRET_KEY=
RESEND_API_KEY=

# Frontend
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_WS_URL=
NEXT_PUBLIC_APP_URL=
```

---

## What to NEVER do
- Never store WhatsApp messages only in memory — always persist to DB
- Never expose workspace data without auth middleware
- Never build a feature without mobile responsiveness
- Never skip input validation — all user input goes through Zod
- Never use `any` type in TypeScript
- Never commit `.env` files

---

## Current Status
Starting from scratch. Build Phase 1 MVP first. Get to a working demo with real WhatsApp connection before adding anything fancy.
