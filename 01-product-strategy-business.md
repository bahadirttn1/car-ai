# AI Car Decision Engine — Product Strategy & Business

## 1. Product Strategy

### 1.1 Positioning
We are not a marketplace. We are a **decision layer** that sits on top of every existing marketplace (Sahibinden, Arabam.com, AutoTrader, mobile.de, etc). The user pastes a listing URL from anywhere, and we tell them whether to buy it, at what price, and what it will cost them to own.

**One-line pitch:** *"Bloomberg terminal for used cars — paste any listing, get an instant buy/negotiate/walk-away verdict backed by data."*

**Category we're creating:** Vehicle Decision Intelligence (not "car search," not "car marketplace").

### 1.2 Why this wins
| Existing players | What they give you | What's missing |
|---|---|---|
| Marketplaces (Sahibinden, Arabam) | Listings, filters | No verdict, no ownership cost, no negotiation leverage |
| Carfax / VIN reports | Accident/service history | No price fairness, no AI recommendation |
| YouTube/forums | Anecdotal reliability info | Not personalized, not quantified, hours of research |
| Zillow Zestimate (analog) | Value estimate for real estate | Nothing equivalent exists for cars in most markets |

Our moat is the **aggregation + scoring layer**: we don't need inventory, we need data pipelines + a well-tuned scoring model + trust.

### 1.3 Target users (in priority order)
1. **First-time / infrequent buyers** — highest anxiety, highest willingness to pay for confidence.
2. **Budget-conscious upgraders** — want to avoid overpaying, want negotiation leverage.
3. **Car flippers / small dealers** — want speed and volume; natural Pro/Enterprise upsell.
4. **Enthusiast researchers** — will use it even without buying intent; good for top-of-funnel/SEO.

### 1.4 Core value proposition
> "Don't buy a car you'll regret. Paste the link, get the verdict in 30 seconds."

### 1.5 Product principles
- **One verdict, always.** Every analysis ends in 🟢/🟡/🔴 — never just raw data with no conclusion.
- **Show the math.** Every score has a "why" — users must be able to expand any number into its reasoning.
- **Confidence over false precision.** Every estimate ships with a confidence band, not a fake-precise single number.
- **Speed to insight.** First meaningful result (price verdict) in under 5 seconds; full report can stream in over ~20–30s.
- **Neutral by design.** We take no fee from sellers or dealers — trust depends on us having no incentive to say "buy."

---

## 2. Business Model

### 2.1 Revenue model: Freemium SaaS (B2C) + B2B data/API layer later
Primary revenue = subscriptions. Secondary (Year 2+) = B2B API access for dealers, insurers, lenders.

### 2.2 Subscription Tiers

| Tier | Price (target) | Analyses / mo | Key features |
|---|---|---|---|
| **Free** | $0 | 3 full analyses/mo | Fair value, Risk Score, basic recommendation, watermarked PDF |
| **Pro** | $9/mo or $79/yr | 30 analyses/mo | Full report (all 8 modules), negotiation assistant, price tracking (5 vehicles), PDF export, comparison tool |
| **Premium** | $19/mo or $159/yr | Unlimited | Everything in Pro + AI chat assistant, unlimited price tracking, alternative recommendations, priority AI (faster/better model), report sharing, multi-vehicle comparison (up to 5) |
| **Enterprise** | Custom (starts ~$499/mo) | Unlimited + API | API access, bulk analysis, white-label reports, dealer dashboard, team seats, SLA support |

### 2.3 Secondary revenue streams (later)
- **Affiliate/referral** (non-biasing): insurance quote referrals, financing calculator → lender referral, extended warranty referrals — always disclosed, never affects the verdict.
- **B2B API**: dealers use our Risk Score / pricing engine to price their own inventory.
- **Data licensing**: anonymized market trend data to insurers, fleet managers.
- **White-label**: banks/lenders embed "loan pre-check + car decision" widget.

### 2.4 Unit economics (illustrative, to validate)
- CAC target: <$15 (organic/SEO-led)
- LTV target (Pro, 12-mo avg retention): ~$70–90
- Gross margin: high (~80%+) once AI cost per report is optimized (cache market data, batch LLM calls)
- Primary cost driver: LLM inference + market data acquisition (scraping/partner APIs)

### 2.5 Trust & neutrality safeguards (business-critical)
- No commission from any dealer or seller.
- Clearly disclosed data sources and confidence levels.
- "We may be wrong — here's our confidence level" messaging baked into UI, not just legal fine print.

---

## 3. Go-To-Market Strategy

### 3.1 Phase 1 — Beachhead (Months 0–3)
- Launch in **one geography** (e.g., Turkey, given TRY pricing in the sample) with **one vehicle segment** (e.g., popular sedans/SUVs 2015–2023) to keep the data model tight and accurate.
- Seed content: "Is this BMW 320i a good deal?" style SEO posts, auto-generated from real analyzed listings (with permission/fair use of public listing data).
- Reddit/forum/YouTube seeding: respond authentically in car-buying communities with free analyses.

### 3.2 Phase 2 — Expansion (Months 4–9)
- Add geographies and price currencies.
- Launch Chrome extension: "Analyze this listing" button injected directly on marketplace pages.
- Partnerships with independent car inspection services (in-person PPI upsell).

### 3.3 Phase 3 — Platform (Months 10–18)
- Open API for dealers/lenders.
- Launch mobile apps (iOS/Android).
- Add financing + insurance comparison as revenue lines.

### 3.4 Acquisition channels ranked by expected efficiency
1. **SEO** (long-tail: "is [make model year] a good buy", "[model] common problems", "[model] total cost of ownership")
2. **Browser extension virality** (in-context installs while browsing marketplaces)
3. **Content/YouTube** partnerships with car reviewers using our reports on-air
4. **Paid search** (high-intent keywords only, once unit economics validated)
5. **Referral loop**: "Share this report" → recipient sees branded report → CTA to run their own

### 3.5 Retention mechanics
- Price Drop Alerts (bring users back passively)
- Saved Reports / History (utility lock-in)
- Watchlist digest emails
- "Your car's value changed" notifications for previously analyzed vehicles

---

## 4. SEO Strategy

### 4.1 Programmatic SEO surface area
Auto-generate indexable pages (with noindex-until-quality-bar-met logic) for:
- `/cars/{make}/{model}/{year}` — aggregate reliability, TCO, typical price range
- `/cars/{make}/{model}/{year}/common-problems`
- `/cars/{make}/{model}/{year}/total-cost-of-ownership`
- `/compare/{make-model-A}-vs-{make-model-B}`
- `/city/{city}/best-used-cars-under-{budget}`

### 4.2 Content strategy
- Every completed user analysis (anonymized) feeds a public aggregate data page over time ("2,340 BMW 320i listings analyzed — average Risk Score: 72").
- Editorial content: buying guides, "how our Risk Score works" transparency pages (also builds trust).
- Schema.org structured data (Vehicle, Review, FAQPage) on every generated page for rich snippets.

### 4.3 Technical SEO
- Next.js SSR/ISR for all programmatic pages (fast TTFB, crawlable).
- Core Web Vitals as a hard release gate.
- Canonical + hreflang from day one if multi-geo.

---

## 5. Feature Roadmap (Now → Later)

### Now (MVP — see execution plan doc for detail)
Fair Value, Risk Score, Recommendation, TCO estimate, basic Reliability, PDF export, Free/Pro tiers.

### Next (Months 4–9)
Negotiation Assistant, Resale Prediction, Alternatives Engine, AI Chat Assistant, Comparison tool, Price Tracking/Alerts, Browser Extension.

### Later (Months 10–18) — Future Roadmap
- VIN decoding integration
- Service history integration (where available via partner APIs)
- Recall alerts (NHTSA / local equivalents)
- Insurance comparison
- Financing calculator
- OBD-II integration (post-purchase companion app)
- Maintenance reminders
- Dealer dashboard (B2B)
- Native mobile apps (iOS/Android)
- Browser extension (if not already shipped in Phase 2)
- AI voice assistant ("Hey, should I buy this car?")

---

## 6. Success Metrics (North Star + supporting)

**North Star Metric:** Weekly "Verdicts Delivered" (completed analyses where user viewed the full recommendation).

Supporting metrics:
- Free → Pro conversion rate (target >5%)
- Report → Share rate (virality proxy)
- 7-day and 30-day retention
- Avg. time-to-first-verdict (latency)
- Prediction accuracy: track actual sale price vs. our fair-value estimate (calibration score) — this becomes a public trust metric over time.
