# CLAUDE.md — Happ

This file describes the codebase, conventions, and workflows for AI assistants working on this project.

---

## Project Overview

**Happ** is a personal wellness and productivity single-page application (SPA) built with React, TypeScript, and Vite. It is fully client-side — no backend, no database, no authentication. All data is persisted in the browser's `localStorage`.

**Features:**
- Mood Tracker (calendar view with emoji/sticker packs)
- Routine Scheduler (habit tracking with heatmap progress)
- Reminders (priority-based task reminders)
- Bullet Journal (entries with tags, mood, and search)
- Pomodoro Timer (focus sessions with browser notifications)
- Theme Selector (free and premium visual themes)

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | React 18 |
| Language | TypeScript 5.5 (strict mode) |
| Build tool | Vite 5 |
| Styling | Tailwind CSS 3 + PostCSS |
| Icons | lucide-react |
| Linting | ESLint 9 + typescript-eslint |
| Persistence | Browser `localStorage` only |
| Deployment | Static hosting (e.g. Cloudflare Pages) |

---

## Repository Structure

```
Happ/
├── src/
│   ├── components/          # One file per feature component
│   │   ├── Sidebar.tsx
│   │   ├── Dashboard.tsx
│   │   ├── MoodTracker.tsx
│   │   ├── RoutineScheduler.tsx
│   │   ├── Reminders.tsx
│   │   ├── BulletJournal.tsx
│   │   ├── PomodoroTimer.tsx
│   │   └── ThemeSelector.tsx
│   ├── types/
│   │   └── theme.ts         # Theme interface and predefined themes
│   ├── App.tsx              # Root: routing, sidebar, theme state
│   ├── main.tsx             # React entry point
│   ├── index.css            # Global styles (Tailwind base)
│   └── vite-env.d.ts        # Vite type shims
├── index.html               # HTML entry point
├── package.json
├── vite.config.ts
├── tsconfig.json            # Base TS config (references app + node)
├── tsconfig.app.json        # App TS config (strict, ESNext, bundler)
├── tsconfig.node.json       # TS config for Vite config file
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
└── .bolt/prompt             # Bolt.new template guidelines (do not delete)
```

---

## Development Workflow

### Install dependencies
```bash
npm install
```

### Start dev server
```bash
npm run dev
# Vite serves at http://localhost:5173 (default)
```

### Build for production
```bash
npm run build
# Output in dist/
```

### Preview production build
```bash
npm run preview
```

### Lint
```bash
npm run lint
```

> There are **no tests**. If adding tests, use Vitest (already compatible with Vite) and place test files alongside source files as `*.test.ts` / `*.test.tsx`.

---

## Architecture Conventions

### State management
- **No state management library.** Use React `useState` and `useEffect` only.
- All persistent state is stored in `localStorage` as JSON strings.
- Each component manages its own data independently (no shared store).

### localStorage keys
| Key | Owner component | Content |
|---|---|---|
| `moods` | MoodTracker | `Record<string, string>` — date → emoji/sticker |
| `reminders` | Reminders | `Reminder[]` |
| `journalEntries` | BulletJournal | `JournalEntry[]` |
| `routines` | RoutineScheduler | `Routine[]` |
| `purchasedThemes` | ThemeSelector | `string[]` — theme names |
| `purchasedStickers` | ThemeSelector | `string[]` — pack names |
| `notesAppTheme` | App | `string` — current theme name |

### Theming
- Active theme is passed as a prop from `App.tsx` down to all components.
- Theme object is defined in `src/types/theme.ts` (the `Theme` interface).
- Apply theme styles via **inline styles** (`style={{ background: theme.background }}`).
- Use Tailwind only for layout, spacing, and non-theme utilities.
- Premium themes and sticker packs have simulated purchase logic; no real payment.

### Component patterns
- Functional components with hooks only — no class components.
- Keep feature logic inside its own component file.
- Use `useRef` for DOM manipulation (e.g. touch events, timers).
- Browser Notifications API is used in `PomodoroTimer.tsx`; request permission before use.

### Responsive design
- Mobile-first. Sidebar is collapsible on mobile, always visible on desktop.
- Use Tailwind responsive prefixes (`sm:`, `md:`, `lg:`).
- Touch swipe gestures are implemented via `onTouchStart` / `onTouchEnd` in `App.tsx`.

### TypeScript
- Strict mode is enabled — avoid `any`.
- Define types/interfaces in `src/types/` for shared shapes; inline types for component-local shapes.
- JSX transform is `react-jsx`; no need to import React in every file.

### Styling priorities
1. Tailwind utility classes for layout and structure.
2. Inline `style` props for dynamic theme colors.
3. `index.css` for global resets only — do not add component-specific CSS here.

---

## Key Patterns to Follow

- **No backend calls.** Do not add `fetch`, `axios`, or any HTTP client without introducing an API.
- **No routing library.** Navigation is tab-based, controlled by `activeTab` state in `App.tsx`.
- **Purchase simulation only.** `purchasedThemes` / `purchasedStickers` are stored in localStorage; there is no payment integration.
- **Icon imports.** Always import icons from `lucide-react`, not other icon libraries.
- **Lint before committing.** Run `npm run lint` and fix all errors before creating a commit.

---

## Deployment

The app builds to a static `dist/` folder and can be deployed to any static host.

```bash
npm run build
# Upload dist/ to Cloudflare Pages, Vercel, Netlify, etc.
```

No environment variables are required. No server-side rendering.

---

## Out of Scope (Do Not Add Without Discussion)

- Backend / server-side API
- Authentication or user accounts
- Real payment processing
- Database (IndexedDB, SQLite, etc.)
- Global state management library (Redux, Zustand, Jotai)
- React Router or other routing libraries
- CSS-in-JS libraries (styled-components, emotion)
