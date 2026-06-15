# GATE CSE 2027 — Elite Prep Ecosystem

An AI-powered, gamified study operating system for GATE CSE 2027. Built per the master blueprint: **8 pages · 12 domains · gamified retention · SM-2 spaced repetition · score/AIR prediction · 10-key Gemini integration.**

> 🎯 Target: 90+ marks · Study window: Jun 20 – Dec 20, 2026

## Quick start
```bash
npm install
npm run dev      # open http://localhost:5173
npm run build    # production build → dist/
npm run preview  # preview the build
```

> Want an **instant look** without building? Open `../gate-elite-preview.html` directly in any browser — it's a self-contained single-file demo of the cockpit.

## What's built
| Page | Route | Highlights |
|---|---|---|
| Mission Control | `/` | Score gauge, AIR estimate, completion ring, streak heatmap, 3D-style globe, burnout alert, today's mission |
| Daily Study Engine | `/study` | 4-session loop, study queue, confidence, inline notes, AI doubt tracker, complete (+XP) |
| Syllabus Map | `/syllabus` | "Galaxy" of 12 orbiting domains, star topics, study-card modal |
| Revision Engine | `/revision` | GATE-tuned SM-2, due-today queue, recall challenge, revision radar |
| Test & Mock Center | `/tests` | 7 test modes, result logging, instant AI mock analysis |
| Analytics | `/analytics` | Score trend + forecast, domain radar, study-hours area, mistake bars, strength/weakness map |
| Motivation & XP | `/motivation` | 10 levels, evolving mascot, streak fire, subject kingdom, 10 badges |
| Settings & AI Coach | `/settings` | AI Coach chat, dark mode, JSON export/import, 10 Gemini key slots |

## Architecture
- **React + Vite + Tailwind** (dark mode default), `react-router`, `recharts`.
- **`src/engine/`** — pure, testable logic: `sm2.js` (spaced repetition), `predict.js` (score + AIR), `gamify.js` (XP/levels/badges).
- **`src/store/store.jsx`** — single context store with **localStorage** persistence (offline-first).
- **`src/ai/gemini.js`** — 10-key round-robin client with failover; falls back to smart demo responses until you add real keys.
- **`src/data/syllabus.js`** — the 12 domains and all listed topics; `TOTAL_TOPICS` is derived dynamically.

## Connecting Gemini (optional)
1. Get free keys at https://aistudio.google.com (model: `gemini-2.0-flash`).
2. Go to **Settings → Gemini API Keys** and paste up to 10 keys (one per module slot).
3. Keys are stored only in your browser's localStorage.
> **Security:** never commit real keys. For production, proxy calls through a serverless function (see the master prompt's "AI Systems" section) so keys never reach the client.

## Note on topic count
The original blueprint headlines "183 topics", but the per-domain numbers it lists sum to **123**. This app stays faithful to the *actually listed* topics and counts them dynamically (`TOTAL_TOPICS`), so all progress %, predictions, and rings stay correct. Add topics to `src/data/syllabus.js` anytime and everything updates automatically.

## Roadmap (next stages)
- Three.js real 3D galaxy/globe/mascot (currently rich CSS stand-ins).
- Supabase backend for cross-device sync (schema in master prompt).
- Auto-generated 184-day calendar plan + leave-day recalculation.
- PWA service worker for full offline + installable app.
# GATEEXAM
