# SyncFit 🌸

> **Small Habits. Big Results.**

SyncFit is a cute, premium **fitness habit tracker** — a Play‑Store‑quality
experience delivered as an installable web app (PWA). Track water, workouts,
sleep, meditation and any custom habit, build forgiving streaks, unlock
achievements, and get gentle, personalized insights from your companion mascot,
**Blossom**.

> **Platform note.** The original brief targeted a native Kotlin/Jetpack Compose
> Android app. This repository implements the same product as a modern web
> application (the platform these tools build for). Every Android concept has a
> faithful web counterpart — see [Architecture](#architecture).

---

## ✨ Features

- **Home dashboard** — overall progress ring, current/consistency streaks, daily
  motivational quote, upcoming reminder, weekly summary and one‑tap habit logging.
- **Habit management** — create, edit, delete, duplicate, pause/resume and
  archive/restore. Rich fields: name, emoji, category, goal, unit, step,
  frequency and notes.
- **Trackers** — every habit gets a progress ring, 14‑day trend chart, recent
  activity heatmap and streak stats on its detail screen.
- **Streak system** — current & longest streaks with a **grace day** so a single
  slip doesn't reset your momentum.
- **Statistics** — weekly/monthly completion & consistency scores, per‑habit
  breakdown and completion charts (Recharts).
- **AI‑style insights** — rule‑based, offline coaching messages ("Monday is your
  strongest day", "You've completed 92% of your goals this month").
- **Achievements** — 12 unlockable badges with progress tracking, a detail modal
  and confetti celebrations.
- **Calendar heatmap** — month‑by‑month consistency at a glance.
- **Reminders** — per‑habit times, enable/disable toggles, a dedicated settings
  screen, and background **Web Push** delivery via a service worker.
- **Profile & settings** — personal details, daily goals, dark/light theme,
  archived‑habit restore, JSON export and data reset.
- **Delightful UI** — original pastel mascot art, rounded cards, soft shadows,
  gradients, a floating action button and smooth animations.

---

## 🏗 Architecture

SyncFit follows a clean, layered structure with a **single source of truth** and
clear separation between data, domain logic and presentation.

| Android concept (brief) | SyncFit web implementation |
| --- | --- |
| Kotlin + Jetpack Compose + Material 3 | React 19 + TanStack Start + Tailwind v4 + shadcn/ui |
| MVVM + Repository + SSOT | Typed hooks (`useHabits`, `useProfile`) as repositories over a local store |
| Room (offline‑first SSOT) | `localStorage`‑backed stores (cloud sync layer planned) |
| Hilt DI | Module composition via hooks and pure `lib/` functions |
| Coroutines / StateFlow / Flow | React state + `useMemo`/effects, pure derived selectors |
| WorkManager notifications | Service Worker + Web Push (`/api/public/hooks/send-reminders`) |
| Compose Charts | Recharts |
| Firebase Auth/Firestore/Storage | Lovable Cloud (Postgres + Auth) — sync layer planned |

**Domain logic is pure and unit‑tested** (`src/lib/streak.ts`,
`analytics.ts`, `achievements.ts`, `insights.ts`) so it's reusable and
framework‑agnostic.

---

## 📁 Folder structure

```text
src/
├── assets/mascot/         Original pastel mascot illustrations (Blossom)
├── components/            Reusable UI (AppShell, HabitCard, ProgressRing, Mascot, …)
│   └── ui/                shadcn/ui primitives
├── hooks/                 Stateful "repositories": useHabits, useProfile, useReminders, useTheme
├── lib/                   Pure domain logic: streak, analytics, achievements, insights, categories
├── routes/                File‑based routes (home, stats, calendar, achievements, profile, habit/*)
│   └── api/public/hooks/  Web Push send endpoint (cron‑invoked)
└── styles.css             "Soft Bloom" design system (tokens, gradients, shadows, animations)
```

---

## 🧰 Tech stack

- **Language:** TypeScript
- **Framework:** TanStack Start (React 19, SSR) + TanStack Router
- **Styling:** Tailwind CSS v4, shadcn/ui, custom design tokens (oklch)
- **Fonts:** Quicksand (display) + Nunito (body)
- **Charts:** Recharts · **Animation:** CSS + canvas‑confetti
- **State/Data:** typed hooks over `localStorage` (SSOT), TanStack Query ready
- **Backend (ready):** Lovable Cloud (Supabase) for auth & sync
- **Notifications:** Service Worker + Web Push (VAPID)
- **Testing:** Vitest

---

## 🚀 Installation

```bash
bun install
bun run dev        # start the dev server
bunx vitest run    # run unit tests
bun run build      # production build
```

Open the app, then use **Add to Home Screen** to install it like a native app.

---

## 📸 Screenshots

_Add screenshots of Home, Statistics, Achievements, Calendar and Profile here._

---

## 🔭 Future improvements

- Cloud auth (email + Google) and offline‑first Firestore/Postgres sync with
  last‑write‑wins conflict resolution.
- Dedicated tracker experiences (water cups, sleep hours, step import).
- Onboarding flow and animated splash screen.
- Real generative AI insights via the AI gateway.
- Data restore from exported backups and multi‑device sync.
