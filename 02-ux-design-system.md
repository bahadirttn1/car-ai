# AI Car Decision Engine — UX, Information Architecture & Design System

## 1. Information Architecture

```
/ (Home / Landing + "Paste a listing" entry point)
├── /analyze                      → New analysis flow (URL or manual entry)
├── /report/[reportId]             → Full vehicle report (shareable)
├── /compare                       → Compare up to 5 vehicles side-by-side
├── /dashboard                     → Authenticated home
│   ├── /dashboard/favorites
│   ├── /dashboard/price-tracking
│   ├── /dashboard/saved-reports
│   ├── /dashboard/history
│   ├── /dashboard/notifications
│   ├── /dashboard/chat            → AI Chat Assistant (context-aware, per-vehicle or general)
│   ├── /dashboard/profile
│   └── /dashboard/settings
│       ├── /settings/subscription
│       ├── /settings/notifications
│       └── /settings/appearance   → Dark/Light mode, density
├── /pricing                       → Plans page
└── /cars/[make]/[model]/[year]    → Public SEO aggregate pages
```

## 2. Primary User Flows

### 2.1 Flow A — New user, paste a URL
1. Land on Home → paste listing URL into hero input → click "Analyze"
2. System scrapes/parses listing → shows extracted fields for confirmation (editable) — *never analyze silently on unconfirmed data*
3. Loading state (streamed): "Pulling market data…" → "Scoring reliability…" → "Calculating risk…" (progressive reveal, not a blank spinner)
4. Report renders top-down: **Verdict first** (🟢/🟡/🔴), then Fair Value, then the rest of the 8 modules below the fold
5. CTA: "Save this report" → soft paywall if free-tier limit hit → sign-up modal

### 2.2 Flow B — Manual entry
1. "Enter manually" tab on /analyze → structured form (make, model, year, mileage, price, transmission, fuel, city, condition notes)
2. Same report flow as 2.1 from step 3

### 2.3 Flow C — Comparison
1. From a report, "Add to Compare" → sticky comparison tray (bottom bar, shows up to 5 avatars/thumbnails)
2. Navigate to /compare → side-by-side table: Verdict, Fair Value, Risk Score, TCO (5yr), Reliability, Resale
3. AI narrative summary at top: "Of these 3, the 2021 Corolla offers the best 5-year value despite a higher upfront price."

### 2.4 Flow D — Returning user / price tracking
1. Dashboard home shows: recent reports, price-drop alerts, watchlist changes
2. Notification bell → "The 2022 320i you tracked dropped 8% — now rated 🟢 BUY (was 🟡)"

### 2.5 Flow E — AI Chat Assistant
1. From any report, "Ask AI" opens a side panel pre-loaded with that vehicle's full analysis as context
2. User can ask: "What if I negotiate 100k off?" → chat recalculates risk/verdict inline
3. General (non-vehicle-specific) chat also available from dashboard for open research ("What's a good family SUV under 1.5M TRY?")

## 3. Wireframe Descriptions (key screens)

### 3.1 Home / Landing
- Full-bleed hero, large serif-adjacent display type headline: "Should you buy this car?"
- Single prominent input: paste URL (with a small "or enter manually" link below)
- Below fold: 3-step "how it works" strip, trust logos (data sources), live counter ("128,402 cars analyzed"), sample report preview card with blurred/teaser data

### 3.2 Report Page (the core screen)
Layout, top to bottom:
1. **Verdict Banner** — full-width colored band (green/amber/red), vehicle photo thumbnail, title, one-sentence explanation, Risk Score badge (0–100 dial)
2. **Fair Market Value** card — price vs. estimated range, visual gauge/slider showing where the ask falls, confidence badge (High/Medium/Low), price trend sparkline
3. **Negotiation Assistant** card — suggested offer, "chance seller accepts" meter, avg. days-on-market for comparable listings
4. **Total Cost of Ownership** — tabbed 1yr/3yr/5yr, stacked bar chart (fuel, insurance, tax, maintenance, tires, repairs, depreciation)
5. **Reliability** — common issues list (icon + short description + est. repair cost), reliability score dial
6. **Resale Prediction** — line chart projecting value over 5 years, liquidity score
7. **Similar Alternatives** — horizontal scroll of 3–4 alternative cards, each with a 1-line "why this instead" reasoning
8. **Full AI Recommendation** — expandable detailed narrative explaining the verdict, referencing every module above
9. Sticky action bar (mobile: bottom; desktop: right rail): Save, Compare, Export PDF, Share, Ask AI

### 3.3 Dashboard Home
- Left sidebar nav (collapsible), top bar with search + notifications + avatar
- Grid of cards: Recent Reports, Price Alerts, Favorites preview, "Continue researching" (resume in-progress comparisons)

### 3.4 Compare View
- Sticky left column with vehicle thumbnails/names
- Horizontally scrollable metric rows, color-coded best-in-row highlighting
- AI summary banner pinned at top

## 4. UI/UX System

### 4.1 Design Principles
- **Apple-level restraint**: generous whitespace, no more than one accent color per screen region, no gratuitous gradients.
- **Every number tells a story**: no raw stat without a one-line interpretation next to it.
- **Progressive disclosure**: summary first, detail on demand (accordions/expandables, not walls of text).
- **Motion with purpose**: micro-animations only for state changes (score reveal, verdict banner entrance) — no decorative animation.

### 4.2 Color Palette

| Role | Color | Hex (reference) | Usage |
|---|---|---|---|
| Base — White | `#FFFFFF` | Light mode background |
| Base — Black | `#0A0A0B` | Dark mode background, primary text (light mode) |
| Primary — Electric Blue | `#2563FF` | Primary actions, links, active states |
| Neutral — Gray scale | `#F5F6F8`→`#6B7280`→`#1F2937` | Surfaces, borders, secondary text |
| Success — Emerald | `#10B981` | 🟢 BUY verdict, positive deltas |
| Warning — Orange | `#F59E0B` | 🟡 NEGOTIATE verdict, medium confidence |
| Danger — Red | `#EF4444` | 🔴 DO NOT BUY verdict, high risk flags |

Rule: **verdict colors are reserved exclusively for verdicts and risk states** — never used decoratively elsewhere, so they retain meaning at a glance.

### 4.3 Typography
- Primary UI font: **Inter** (variable) — body, UI chrome
- Display font: **Geist** (or SF Pro Display where licensing allows) for hero headlines and verdict banners
- Scale: 12 / 14 / 16 / 18 / 24 / 32 / 48 / 64px, 1.5 base line-height, tighter (1.1–1.2) for display sizes
- Numerals: tabular-nums for all financial figures so tables align

### 4.4 Component Library (shadcn/ui-based, extended)

Core components to build/extend:
- `VerdictBanner` (green/amber/red, animated score dial)
- `ScoreGauge` (circular, 0–100, used for Risk/Reliability/Confidence)
- `PriceRangeSlider` (read-only visual showing ask price positioned within estimated fair range)
- `TCOStackedChart` (Recharts wrapper, tabbed by year)
- `AlternativeCard` (thumbnail, key stats, "why" tooltip)
- `ComparisonTable` (sticky-column, responsive → stacks on mobile)
- `ConfidenceBadge` (High/Medium/Low, always paired with any estimate)
- `ReportActionBar` (save/compare/export/share/ask-AI)
- `ChatPanel` (slide-over, streaming responses, vehicle-context chip at top)
- `AlertCard` (price drop / status change notifications)

### 4.5 Dark Mode / Light Mode
- True dark (`#0A0A0B`) not gray-900-only, to feel premium (OLED-friendly)
- Verdict colors slightly desaturated in dark mode to avoid vibration against black
- Charts must re-theme via CSS variables, not hardcoded fills

### 4.6 Accessibility
- WCAG 2.1 AA minimum: color is never the only signal (verdict banners always paired with icon + text label)
- Full keyboard navigation on comparison table and chat panel
- Reduced-motion setting respected for all score/gauge animations

### 4.7 Mobile Responsiveness
- Report page modules stack vertically, sticky action bar collapses to icon-only bottom bar
- Comparison table becomes horizontally swipeable card carousel below 768px
- Chat panel becomes full-screen modal on mobile instead of side panel
