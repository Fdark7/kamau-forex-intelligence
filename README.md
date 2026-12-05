# Kamau Forex Intelligence (KFI Terminal)

**Personal Forex Market Intelligence & Analysis Platform** for Francis Kamau.

A professional research terminal that aggregates live and historical financial data, provides technical & fundamental analysis, economic calendar, AI-powered market analysis, trading journal, and risk tools.

> Built as a real functional application (not a prototype) using modern web technologies and real data sources.

## Vision

Help the user understand:
- What is happening in the forex market
- Why currencies are strengthening or weakening
- Key economic events and central bank actions
- Interaction between fundamental and technical factors
- Important market structure and liquidity levels
- Bullish / bearish / neutral scenarios with invalidation conditions
- Historical market reactions
- Personal trading performance and risk management

## Tech Stack (Recommended)

- **Frontend**: React + TypeScript + Vite + Tailwind CSS + shadcn/ui
- **Charts**: TradingView Lightweight Charts / Recharts
- **Backend**: Supabase (Auth, PostgreSQL, Edge Functions, RLS, Realtime)
- **State**: TanStack Query + Zustand
- **AI**: Secure edge-function proxy to LLM (OpenAI / Anthropic / Grok)
- **Deployment**: Lovable / Vercel + Supabase

## Features (Phased)

### Phase 1 – Foundation
- Authentication (Supabase Auth)
- Secure API key management
- Live/delayed forex dashboard
- Currency strength meter
- Upcoming high-impact economic events

### Phase 2 – Charts & Technical Analysis
- Multi-timeframe interactive charts
- Market structure, BOS, CHoCH, FVGs, liquidity, order blocks
- Drawing tools and indicators

### Phase 3 – Fundamentals & Calendar
- Full economic calendar with historical reactions
- Interest rate differentials & central bank tracking
- Macro dashboards per currency

### Phase 4 – AI Forex Analyst
- Evidence-based analysis using only retrieved data
- Multi-timeframe + news + post-release analysis
- Scenario generation with clear invalidation levels

### Phase 5 – Journal & Tools
- Trading journal + performance analytics
- Position sizing, R:R, risk calculators
- Historical event research & simple backtesting

## Getting Started

This repository is the source of truth for the platform.

1. Clone the repo
2. Install dependencies (`npm install` or `pnpm install`)
3. Set up environment variables (see `.env.example`)
4. Run locally (`npm run dev`)

> **Note**: The full application is primarily developed in Lovable. This repo hosts the code, CI, and documentation.

## GitHub Actions CI

This repository includes a modern CI pipeline that runs on every push and pull request to `main` and `develop`:

- Code checkout
- Node.js setup with caching
- Dependency installation
- Linting
- TypeScript type checking
- Production build
- (Placeholder for unit tests)

See [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Security

- All external API keys are handled exclusively via Supabase Edge Functions or secure environment secrets
- Row Level Security (RLS) enforced on all user data
- No secrets committed to the repository

## License

Private / Personal use by Francis Kamau.

---

**Status**: Foundation + CI ready  
**Owner**: Francis Kamau (@Fdark7)
