# BrainBandwidth (`brainwidth`)

React, Express, and SQLite cognitive load planner using Gemini to schedule tasks around daily mental energy.

## What It Does

- Generates AI-backed daily insights from your task load using Gemini (`@google/genai`, `src/services/ai.ts`) with optional personal `GEMINI_API_KEY` support.
- Tracks and visualizes cognitive bandwidth across day, week, month, and year views (`BandwidthChart.tsx`, `BrainStatus.tsx`, `recharts`).
- Supports calendar scheduling, recurring tasks, focus timer sessions, local task import/export, and waitlist signups (`CalendarView.tsx`, `TaskCard.tsx`, `TaskForm.tsx`, `FocusTimer.tsx`, `WaitlistModal.tsx`).
- Runs an Express (`server.ts`) and `better-sqlite3` (`usage.db`) backend proxy for AI calls and rate limiting.
- Includes Netlify deployment configuration (`netlify.toml` with security headers and SPA fallback) and SEO/social metadata configured for `https://brainwidth.757tech.pro`.

## Tech Stack & Structure

- **Frontend**: React `19.0.0`, TypeScript `~5.8.2`, Vite `6.2.0`, Tailwind CSS `4.1.14`, `recharts` `^3.8.0`, `date-fns` `^4.1.0`, `motion`, `lucide-react`
- **Backend & Storage**: `express` `^4.21.2`, `better-sqlite3` `^12.4.1` (`usage.db`), `@google/genai` `^1.29.0`, `dotenv`, `tsx`

| Path | Purpose |
| --- | --- |
| `server.ts`, `usage.db` | Express API proxy and SQLite usage/rate-limit database |
| `src/App.tsx`, `src/types.ts`, `src/lib/utils.ts` | Core planner state, types, and utility helpers |
| `src/services/ai.ts` | Gemini API client integration |
| `src/components/` | `BandwidthChart`, `BrainStatus`, `CalendarView`, `FocusTimer`, `TaskCard`, `TaskForm`, `WaitlistModal` |
| `public/`, `index.html`, `netlify.toml` | Icons, `robots.txt`, `sitemap.xml`, `og-image.png`, and Netlify config |
| `.env.example` | Environment variable template for `GEMINI_API_KEY` |

## Quickstart

1. Clone the repository and install dependencies (Node.js 20+ and npm 10+):

```bash
git clone https://github.com/1nc0gn30/brainwidth.git
cd brainwidth
npm install
```

2. Create `.env.local` from `.env.example` and configure `GEMINI_API_KEY`:

```bash
cp .env.example .env.local
```

3. Start the Express + Vite development server (`tsx server.ts`), or lint, build (`dist/`), and preview:

```bash
npm run dev
npm run lint
npm run build
npm run preview
```

---

Engineered by Neal Frazier Tech ([@1nc0gn30](https://github.com/1nc0gn30)) • [NullAI Platform](https://nullai.tech)
