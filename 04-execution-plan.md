# AI Car Decision Engine — MVP & Execution Plan

## 1. MVP Definition

**Goal:** Prove that a user will paste a listing URL, trust the verdict, and come back / share it. Everything else is secondary until this loop is validated.

### MVP includes:
- Manual entry + URL paste (start with 1–2 marketplace scrapers, manual entry as fallback for all others)
- Fair Market Value + confidence
- Risk Score (deterministic + AI narrative)
- Basic Reliability notes
- Total Cost of Ownership (1yr, 3yr, 5yr)
- Final Recommendation (BUY / NEGOTIATE / DO_NOT_BUY) with explanation
- PDF export
- Free tier limit + simple Pro paywall (Stripe)
- Auth (email + Google OAuth)
- Save report / basic history

### MVP explicitly excludes (Phase 2+):
- Negotiation Assistant details (acceptance probability, avg. days-on-market) — ship simplified version or stub
- Resale Prediction chart
- Alternatives Engine
- AI Chat Assistant
- Comparison tool
- Price Tracking/Alerts
- Browser extension

## 2. 90-Day Development Roadmap

### Days 1–15: Foundations
- Repo scaffold (Next.js + TS + Tailwind + shadcn), Supabase project setup, auth wired up
- Database schema migrated (core tables: users, vehicles, vehicle_analyses, reports)
- Design system tokens implemented (colors, type scale, base components: Button, Card, Badge, ScoreGauge)
- First scraper adapter built for one marketplace (structured extraction of make/model/year/mileage/price/location)
- Deterministic scoring engine v0: TCO math + basic price-delta calc using seed comparable-price dataset

### Days 16–35: Core Analysis Engine
- AI orchestration layer: single structured Claude API call, zod validation, retry/fallback logic
- Report page UI: Verdict Banner, Fair Value card, TCO chart, Reliability notes, Recommendation section
- Streaming analysis flow (SSE) from `/api/analyze` → progressive UI reveal
- Manual entry form as fallback path
- Internal QA: run 50+ real listings through the pipeline, manually validate verdict sanity, tune deterministic weights

### Days 36–50: Monetization & Accounts
- Stripe integration: Free/Pro tiers, subscription webhook handling, usage metering (monthly_analyses_used)
- Dashboard shell: sidebar nav, History, Saved Reports, Profile, Settings
- PDF export pipeline (server-rendered report → PDF → Supabase Storage)
- Dark/Light mode toggle
- Email transactional flows (welcome, report-ready, upgrade confirmation)

### Days 51–65: Polish & Trust Signals
- Confidence scoring visible and explained (tooltip: "why is this Medium confidence?")
- Empty states, error states, loading states fully designed (not default spinners)
- Mobile responsive pass on all core screens
- Basic SEO pages (`/cars/[make]/[model]/[year]`) generated from aggregate analysis data, ISR-enabled
- Analytics instrumentation (verdict delivered, share clicked, PDF exported, upgrade clicked)

### Days 66–80: Beta Launch
- Closed beta with 100–200 real users in the beachhead market
- Rate limiting + abuse protection live
- Feedback loop: in-report "Was this accurate?" micro-survey feeding a calibration dataset
- Fix top 10 issues surfaced by beta cohort
- Legal: ToS, Privacy Policy, KVKK/GDPR data export & deletion flows live

### Days 81–90: Public Launch
- Public launch on Product Hunt / relevant local communities
- Content seeding: 15–20 SEO/blog posts published day 1
- Monitor cost-per-analysis and latency at real traffic; tune caching
- Ship Phase 2 kickoff: begin Negotiation Assistant + Comparison tool build

## 3. Post-MVP Feature Sequencing (Months 4–9)

| Priority | Feature | Why this order |
|---|---|---|
| 1 | Comparison tool | High engagement, reuses existing report data, no new data sources needed |
| 2 | Negotiation Assistant (full) | Needs days-on-market + acceptance-rate data — build data pipeline in parallel with #1 |
| 3 | Price Tracking / Alerts | Requires background job infra — build once comparison ships |
| 4 | Alternatives Engine | Needs a broader indexed vehicle catalog to recommend from |
| 5 | AI Chat Assistant | Highest AI cost feature — ship after cost optimization from real MVP usage data |
| 6 | Browser Extension | Marketing/growth investment once core product-market fit signals are positive |

## 4. Production-Readiness Checklist

**Before public launch, confirm:**
- [ ] RLS policies tested on every user-owned table (attempt cross-user access manually)
- [ ] Rate limits active on `/api/analyze` and `/api/chat`
- [ ] Stripe webhook idempotency handled (no double-charging/duplicate entitlements)
- [ ] AI output validation + fallback path tested (kill the AI call, confirm deterministic-only report still renders gracefully)
- [ ] PDF export tested on long reports (pagination, no clipped content)
- [ ] Mobile tested on real devices (iOS Safari + Android Chrome), not just resized desktop browser
- [ ] Core Web Vitals pass on report page and SEO pages
- [ ] Error tracking (e.g., Sentry) wired into both frontend and API routes
- [ ] Backups configured on Supabase Postgres, restore tested at least once
- [ ] Legal pages (ToS, Privacy, Refund policy) reviewed for the launch jurisdiction
- [ ] Load test `/api/analyze` at expected launch-day concurrency

## 5. Team & Roles Needed for This Plan

- 1 Full-stack lead (Next.js/Supabase) — owns architecture
- 1 Frontend/design-systems engineer — owns component library + design polish
- 1 Backend/data engineer — owns scrapers, scoring engine, AI orchestration
- 1 Product/design (can be founder) — owns UX flows, copy, trust/confidence framing
- Part-time: growth/SEO contractor from Day 60 onward for content seeding

## 6. Key Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Marketplace scraping breaks / gets blocked | Manual entry always available as fallback; diversify to multiple marketplace adapters early; consider official partnerships |
| AI hallucinated numbers erode trust | Two-layer scoring (deterministic + bounded AI adjustment), never let AI invent core numbers from scratch |
| Users don't trust a "no dealer relationship" business model | Make neutrality a visible brand pillar — publish calibration/accuracy data publicly over time |
| Cost per analysis too high at scale | Caching + batching from Day 1; plan the ML-model replacement path in architecture doc §7 |
| Cold-start: no comparable price data at launch | Seed initial market dataset via public listing aggregation in beachhead market before public launch |
