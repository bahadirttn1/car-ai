# AI Car Decision Engine — Technical Architecture

## 1. Tech Stack (confirmed)

| Layer | Choice | Notes |
|---|---|---|
| Frontend framework | Next.js (App Router) + React + TypeScript | SSR/ISR for SEO pages, RSC for report pages |
| Styling | Tailwind CSS + shadcn/ui | Custom theme tokens per design system doc |
| Charts | Recharts | Stacked bar (TCO), line (resale/price trend), radial (scores) |
| Maps | Google Maps JS API | Listing location, comparable-sale geo radius |
| Backend / DB | Supabase (Postgres + Row Level Security + Edge Functions) | |
| Auth | Supabase Auth (or Clerk if richer org/team support needed for Enterprise) | Recommend Supabase Auth for MVP, revisit for Enterprise SSO |
| File/Report storage | Supabase Storage | Generated PDFs, exported reports |
| AI | Claude API (primary), OpenAI as fallback/secondary model | Structured JSON outputs (see §5) |
| Background jobs | Supabase Edge Functions + pg_cron / queue (e.g. Supabase Queues or a lightweight worker on Vercel Cron) | Price tracking, scheduled re-scoring |
| Deployment | Vercel (frontend + API routes) | Edge/serverless functions colocated with Next.js |

## 2. Folder Structure

```
ai-car-decision-engine/
├── apps/
│   └── web/
│       ├── app/
│       │   ├── (marketing)/
│       │   │   ├── page.tsx                  # Home
│       │   │   └── pricing/page.tsx
│       │   ├── (public)/
│       │   │   └── cars/[make]/[model]/[year]/page.tsx   # SEO pages
│       │   ├── analyze/page.tsx
│       │   ├── report/[reportId]/page.tsx
│       │   ├── compare/page.tsx
│       │   ├── dashboard/
│       │   │   ├── layout.tsx
│       │   │   ├── page.tsx
│       │   │   ├── favorites/page.tsx
│       │   │   ├── price-tracking/page.tsx
│       │   │   ├── saved-reports/page.tsx
│       │   │   ├── history/page.tsx
│       │   │   ├── notifications/page.tsx
│       │   │   ├── chat/page.tsx
│       │   │   ├── profile/page.tsx
│       │   │   └── settings/page.tsx
│       │   └── api/
│       │       ├── analyze/route.ts
│       │       ├── reports/[id]/route.ts
│       │       ├── compare/route.ts
│       │       ├── chat/route.ts
│       │       ├── alerts/route.ts
│       │       └── webhooks/stripe/route.ts
│       ├── components/
│       │   ├── ui/                # shadcn primitives
│       │   ├── report/            # VerdictBanner, ScoreGauge, TCOStackedChart...
│       │   ├── compare/
│       │   ├── dashboard/
│       │   └── chat/
│       ├── lib/
│       │   ├── supabase/          # client, server, middleware helpers
│       │   ├── ai/                # prompt templates, scoring orchestration
│       │   ├── scrapers/          # listing parsers per marketplace
│       │   └── pricing/           # TCO + risk calculation logic
│       ├── hooks/
│       ├── types/
│       └── styles/
├── packages/
│   ├── scoring-engine/            # shared deterministic scoring logic (non-AI parts)
│   ├── database/                  # generated Supabase types, migrations
│   └── config/                    # shared eslint/tsconfig
├── supabase/
│   ├── migrations/
│   └── functions/                 # edge functions (price-check-cron, pdf-export, etc.)
└── docs/
```

## 3. Database Schema (PostgreSQL / Supabase)

```sql
-- USERS (mirrors Supabase auth.users, extended profile)
create table public.users (
  id uuid primary key references auth.users(id) on delete cascade,
  email text unique not null,
  full_name text,
  avatar_url text,
  subscription_tier text not null default 'free', -- free | pro | premium | enterprise
  subscription_status text default 'active',
  stripe_customer_id text,
  monthly_analyses_used int default 0,
  monthly_reset_at timestamptz default now(),
  theme_preference text default 'system', -- light | dark | system
  created_at timestamptz default now()
);

-- VEHICLES (canonical vehicle record, deduplicated by VIN or fingerprint)
create table public.vehicles (
  id uuid primary key default gen_random_uuid(),
  vin text,
  make text not null,
  model text not null,
  trim text,
  year int not null,
  mileage_km int,
  price numeric(12,2),
  currency text default 'TRY',
  transmission text,
  fuel_type text,
  city text,
  listing_url text,
  source_marketplace text,
  raw_listing_data jsonb,       -- original scraped payload
  created_at timestamptz default now()
);
create index on public.vehicles (make, model, year);

-- VEHICLE ANALYSES (one per analysis run; vehicles can be re-analyzed over time)
create table public.vehicle_analyses (
  id uuid primary key default gen_random_uuid(),
  vehicle_id uuid references public.vehicles(id) on delete cascade,
  user_id uuid references public.users(id) on delete set null,
  fair_value_estimate numeric(12,2),
  fair_value_confidence text,     -- high | medium | low
  price_delta_pct numeric(5,2),   -- +/- vs fair value
  risk_score int,                 -- 0-100
  reliability_score int,
  negotiation_suggested_offer numeric(12,2),
  negotiation_acceptance_probability numeric(5,2),
  resale_value_1yr numeric(12,2),
  resale_value_3yr numeric(12,2),
  resale_value_5yr numeric(12,2),
  liquidity_score int,
  tco_1yr jsonb,                  -- {fuel, insurance, tax, maintenance, tires, repairs, depreciation}
  tco_3yr jsonb,
  tco_5yr jsonb,
  recommendation text,            -- BUY | NEGOTIATE | DO_NOT_BUY
  recommendation_explanation text,
  full_ai_response jsonb,         -- raw structured AI output for audit/debug
  model_version text,
  created_at timestamptz default now()
);
create index on public.vehicle_analyses (vehicle_id);
create index on public.vehicle_analyses (user_id);

-- ALTERNATIVES (recommended alternatives per analysis)
create table public.alternative_vehicles (
  id uuid primary key default gen_random_uuid(),
  analysis_id uuid references public.vehicle_analyses(id) on delete cascade,
  vehicle_id uuid references public.vehicles(id),
  reasoning text,
  rank int
);

-- FAVORITES
create table public.favorites (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references public.users(id) on delete cascade,
  vehicle_id uuid references public.vehicles(id) on delete cascade,
  created_at timestamptz default now(),
  unique (user_id, vehicle_id)
);

-- WATCHLISTS / PRICE TRACKING
create table public.watchlists (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references public.users(id) on delete cascade,
  vehicle_id uuid references public.vehicles(id) on delete cascade,
  target_price numeric(12,2),
  notify_on_any_drop boolean default true,
  created_at timestamptz default now()
);

-- PRICE HISTORY (time series per vehicle listing)
create table public.price_history (
  id uuid primary key default gen_random_uuid(),
  vehicle_id uuid references public.vehicles(id) on delete cascade,
  price numeric(12,2) not null,
  recorded_at timestamptz default now()
);
create index on public.price_history (vehicle_id, recorded_at);

-- REPORTS (saved/exported/shared snapshots of an analysis)
create table public.reports (
  id uuid primary key default gen_random_uuid(),
  analysis_id uuid references public.vehicle_analyses(id) on delete cascade,
  user_id uuid references public.users(id) on delete cascade,
  title text,
  is_public boolean default false,
  share_slug text unique,
  pdf_url text,
  created_at timestamptz default now()
);

-- NOTIFICATIONS
create table public.notifications (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references public.users(id) on delete cascade,
  type text not null,           -- price_drop | status_change | report_ready | system
  title text not null,
  body text,
  related_vehicle_id uuid references public.vehicles(id),
  read boolean default false,
  created_at timestamptz default now()
);

-- AI CONVERSATIONS (chat assistant history)
create table public.ai_conversations (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references public.users(id) on delete cascade,
  vehicle_id uuid references public.vehicles(id),   -- nullable for general chat
  title text,
  created_at timestamptz default now()
);

create table public.ai_messages (
  id uuid primary key default gen_random_uuid(),
  conversation_id uuid references public.ai_conversations(id) on delete cascade,
  role text not null,            -- user | assistant
  content text not null,
  created_at timestamptz default now()
);
```

**Row Level Security**: every user-owned table (`favorites`, `watchlists`, `reports`, `notifications`, `ai_conversations`, `ai_messages`, `vehicle_analyses` where `user_id` is set) gets an RLS policy restricting access to `auth.uid() = user_id`. `vehicles` and public `reports` (where `is_public = true`) are readable by anyone.

## 4. API Architecture

RESTful routes via Next.js Route Handlers (App Router), thin controllers delegating to `lib/` services.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/analyze` | POST | Accepts `{url}` or manual vehicle fields → scrapes/normalizes → triggers AI analysis → returns `analysisId` (streamed progressively via SSE) |
| `/api/reports/[id]` | GET | Fetch full report data |
| `/api/reports/[id]/export` | POST | Generate PDF, return signed Supabase Storage URL |
| `/api/reports/[id]/share` | POST | Generate/return public share slug |
| `/api/compare` | POST | Accepts array of vehicle/analysis IDs → returns comparison payload + AI summary |
| `/api/favorites` | GET/POST/DELETE | CRUD |
| `/api/watchlists` | GET/POST/DELETE | CRUD, triggers cron registration |
| `/api/chat` | POST | Streaming chat, vehicle-context-aware |
| `/api/alerts/check` | POST (internal, cron-triggered) | Re-check tracked vehicle prices, generate notifications |
| `/api/webhooks/stripe` | POST | Subscription lifecycle events |

**Scraping/ingestion service** (`lib/scrapers/`): per-marketplace adapters implementing a common interface:
```ts
interface ListingAdapter {
  matches(url: string): boolean;
  parse(url: string): Promise<RawVehicleListing>;
}
```
New marketplaces are added by implementing this interface — keeps ingestion extensible without touching core logic.

## 5. AI Architecture & Scoring Logic

### 5.1 Two-layer scoring approach (critical design decision)
Do **not** ask the LLM to invent numeric scores from nothing — it hallucinates. Instead:

1. **Deterministic layer** (`packages/scoring-engine`, plain TypeScript, no AI): computes anything derivable from structured data —
   - Price delta vs. comparable listings (pulled from `price_history` + aggregated market data)
   - Depreciation curves (published/derived depreciation tables per make/model/segment)
   - TCO base math (fuel = mileage × local fuel price / consumption; insurance = base rate × age/segment factors; tax = local vehicle tax tables)
   - These feed **inputs** into the AI layer, not the other way around.

2. **AI reasoning layer** (Claude API): takes the deterministic outputs + unstructured knowledge (common failure points for this model, market sentiment, seller listing quality signals) and produces:
   - Narrative explanation
   - Risk Score adjustments within a bounded range (AI can nudge the deterministic risk score by up to ±15 points, with justification — never invent it from scratch)
   - Reliability commentary
   - Final recommendation (BUY / NEGOTIATE / DO_NOT_BUY) with confidence

### 5.2 Structured output contract
All AI calls request strict JSON (system prompt enforces "respond only with valid JSON, no prose, no markdown fences"), validated against a schema before being trusted:

```json
{
  "risk_score_adjustment": -8,
  "risk_score_reasoning": "string, <300 chars",
  "reliability_notes": ["string", "string"],
  "recommendation": "BUY | NEGOTIATE | DO_NOT_BUY",
  "recommendation_confidence": "high | medium | low",
  "recommendation_explanation": "string",
  "negotiation_reasoning": "string"
}
```
Server validates with `zod` before persisting; on validation failure, retry once with a corrective system message, then fall back to deterministic-only output with a "AI narrative unavailable" flag.

### 5.3 Confidence scoring methodology
Confidence (High/Medium/Low) per estimate is computed deterministically, not by the LLM, based on:
- Number of comparable listings found (sample size)
- Recency of comparable data
- Data completeness of the input listing (VIN present? full service history? etc.)
- Variance among comparable prices

This keeps confidence **auditable** — a regulator or skeptical user can be shown exactly why something is "Low confidence."

### 5.4 Cost/latency optimization
- Cache market aggregate data per make/model/year/trim (refresh daily via cron), not per-request.
- Batch the AI call into a single request per analysis (one well-structured prompt with all deterministic inputs), not 8 separate calls per module.
- Stream partial results to the frontend (deterministic sections render immediately; AI narrative streams in after).
- Use a smaller/faster model for the Chat Assistant's simple Q&A turns; reserve the full reasoning model for the initial analysis.

### 5.5 Model orchestration
```
[Scrape/Manual Input] 
   → [Normalize + VIN/fingerprint dedupe] 
   → [Deterministic Scoring Engine] 
   → [Single structured Claude API call w/ deterministic outputs as context]
   → [Zod validation] 
   → [Persist to vehicle_analyses] 
   → [Stream to client]
```

## 6. Security Architecture

- **Auth**: Supabase Auth (email, OAuth Google/Apple), JWT-based session, short-lived access tokens + refresh rotation.
- **RLS everywhere**: no table trusts application-layer checks alone; Postgres RLS is the source of truth.
- **API rate limiting**: per-user and per-IP limits on `/api/analyze` and `/api/chat` (e.g., via Upstash Redis or Vercel Edge Config) to control AI cost abuse and scraping abuse.
- **Secrets**: all API keys (Claude, Stripe, Google Maps) server-side only, never exposed to client bundles.
- **PII minimization**: scraped listing data contains seller contact info in some cases — strip/redact before storage; only store what's needed for analysis.
- **Input validation**: strict URL allow-listing for scraper (only known marketplace domains accepted, to prevent SSRF).
- **Webhook verification**: Stripe webhook signatures verified server-side.
- **Audit logging**: all AI outputs stored raw (`full_ai_response`) for dispute resolution/debugging.
- **GDPR/KVKK compliance** (Turkey + EU): data export & deletion endpoints for user accounts; clear consent for storing analyzed listing data.

## 7. Scalability Strategy

- **Stateless compute**: Next.js API routes and Edge Functions are stateless — horizontal scaling is automatic on Vercel.
- **Read-heavy caching**: aggregate market data and SEO pages served via ISR (revalidate every N hours) rather than computed per-request.
- **Database scaling**: Supabase Postgres — add read replicas as report-read traffic grows; partition `price_history` by time if it grows very large.
- **Queue-based ingestion**: high-volume scraping/tracking jobs go through a queue (not synchronous request/response) so traffic spikes don't block user-facing analysis requests.
- **AI cost control at scale**: as volume grows, invest in a proprietary lightweight ML model (gradient boosted trees on structured features) to replace the LLM for the deterministic-adjacent parts entirely, reserving Claude API calls purely for narrative/reasoning — cuts cost 5-10x at scale.
- **Multi-region**: Vercel edge network handles frontend; if expanding beyond Turkey/EU, consider regional Supabase projects or read replicas closer to users.
