# CLAUDE.md — Happ Codebase Guide

## Project Overview

**Happ** is a client-side personal productivity and wellness web application built with React, TypeScript, Vite, and Tailwind CSS. It provides mood tracking, routine scheduling, reminders, bullet journaling, and a Pomodoro timer — all with zero backend dependencies, persisting data exclusively via browser `localStorage`.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | React 18.3.1 |
| Language | TypeScript 5.5.3 |
| Build Tool | Vite 5.4.2 |
| Styling | Tailwind CSS 3.4.1 |
| Icons | Lucide React 0.344.0 |
| Linting | ESLint 9.9.1 (flat config) |

---

## Repository Structure

```
Happ/
├── src/
│   ├── components/          # Feature components (one file per feature)
│   │   ├── BulletJournal.tsx
│   │   ├── Dashboard.tsx
│   │   ├── MoodTracker.tsx
│   │   ├── PomodoroTimer.tsx
│   │   ├── Reminders.tsx
│   │   ├── RoutineScheduler.tsx
│   │   ├── Sidebar.tsx
│   │   └── ThemeSelector.tsx
│   ├── types/
│   │   └── theme.ts         # Theme type definitions and 7 pre-built themes
│   ├── App.tsx              # Root component — orchestrates all features
│   ├── main.tsx             # Entry point, renders App into #root
│   ├── index.css            # Global CSS (Tailwind directives)
│   └── vite-env.d.ts        # Vite client type declarations
├── index.html               # SPA HTML shell
├── vite.config.ts           # Vite config (React plugin, lucide-react exclusion)
├── tailwind.config.js       # Tailwind content paths
├── tsconfig.json            # Root TS config (project references)
├── tsconfig.app.json        # App TS config (strict, ES2020, react-jsx)
├── tsconfig.node.json       # Node TS config (ES2022, for build tools)
├── eslint.config.js         # ESLint flat config
├── postcss.config.js        # PostCSS with Tailwind + Autoprefixer
└── package.json             # Project metadata and npm scripts
```

---

## Development Workflows

### Commands

```bash
npm run dev       # Start Vite dev server (hot reload)
npm run build     # Production build → dist/
npm run preview   # Preview production build locally
npm run lint      # Run ESLint across entire project
```

### Development Server

Vite serves the app with HMR. No environment variables or external services are required — the app is fully self-contained.

### No Testing Framework

There are currently no tests in this project. When adding tests, choose a framework compatible with Vite (e.g., Vitest) and configure it in `vite.config.ts`.

---

## Architecture & Key Conventions

### Component Architecture

- All components are **functional components** using React hooks (`useState`, `useEffect`, `useRef`).
- Props interfaces are defined **above** each component in the same file.
- The **theme** object is passed as a prop throughout the component tree — there is no context or global state store.
- Parent-child communication uses **callback props** (e.g., `onThemeChange`, `onTabChange`).

### State Management

- **No Redux, Zustand, or React Context** — all state is local to each component via `useState`.
- `localStorage` is the sole persistence layer. Data is read on component mount (`useEffect`) and written on every mutation.

### localStorage Keys

| Key | Type | Purpose |
|---|---|---|
| `moods` | `Record<string, string>` | Maps date strings to mood IDs |
| `reminders` | `Reminder[]` | Array of reminder objects |
| `journalEntries` | `JournalEntry[]` | Array of journal entry objects |
| `routines` | `Routine[]` | Array of routine objects |
| `purchasedThemes` | `string[]` | IDs of purchased premium themes |
| `purchasedStickers` | `string[]` | IDs of purchased sticker packs |
| `notesAppTheme` | `string` | Currently selected theme name |

### ID Generation

IDs are generated with `Date.now().toString()`. This is sufficient for the single-user, localStorage-only model.

### Styling Conventions

- **Tailwind CSS utility classes** are the primary styling mechanism.
- **Dynamic theme colors** are applied via inline `style` props (e.g., `style={{ background: theme.primary }}`).
- Responsive breakpoints: `md:` (768px) and `lg:` (1024px).
- Layout: card-based UI with `rounded-*` and `shadow-*` classes.
- Spacing: consistent use of `p-4`, `p-6`, `gap-4`, `gap-6`.

### Theme System

Themes are defined in `src/types/theme.ts`. Each theme has 10 color properties:

```typescript
interface Theme {
  name: string;
  primary: string;
  secondary: string;
  accent: string;
  background: string;
  surface: string;
  text: string;
  textSecondary: string;
  border: string;
  navBg: string;
  navText: string;
}
```

7 themes are pre-defined: Ocean Breeze, Sunset Glow, Forest Dream, Midnight Sky, Lavender Fields, Red Checkerboard, Blue Argyle. The first 4 are free; the last 3 are "premium" (gated in `ThemeSelector.tsx`).

### TypeScript Strictness

`tsconfig.app.json` enables:
- `"strict": true`
- `"noUnusedLocals": true`
- `"noUnusedParameters": true`

All code must satisfy these constraints. Do not disable or loosen these flags.

---

## Feature Components Reference

| Component | Responsibility |
|---|---|
| `App.tsx` | Root layout, tab navigation, theme/localStorage init |
| `Sidebar.tsx` | Navigation with active state; mobile toggle support |
| `Dashboard.tsx` | Today's summary: mood, reminders, journal entries, weekly stats |
| `MoodTracker.tsx` | Calendar mood logging with 4 emoji pack options |
| `RoutineScheduler.tsx` | CRUD routines with category tags, day selection, heatmap modal |
| `Reminders.tsx` | CRUD reminders with priority levels (low/medium/high) and scheduling |
| `BulletJournal.tsx` | Journal entries with tag filtering, mood association, full-text search |
| `PomodoroTimer.tsx` | Pomodoro timer (25/15/5 min), progress ring, browser Notification API |
| `ThemeSelector.tsx` | Theme marketplace: 4 free + 3 premium themes, sticker pack store |

---

## Adding New Features

1. Create a new component file in `src/components/`.
2. Define a `Props` interface at the top of the file including `theme: Theme`.
3. Use `useState` for local state; persist to `localStorage` using `useEffect` on mount and explicit write calls on mutations.
4. Wire up the new tab in `App.tsx` alongside the existing navigation items.
5. Pass the `theme` prop from `App.tsx` into the new component.
6. Style exclusively with Tailwind utilities and inline `style` props for theme-dynamic colors.

---

## Common Patterns

### Loading from localStorage

```typescript
const [items, setItems] = useState<Item[]>(() => {
  const saved = localStorage.getItem('items');
  return saved ? JSON.parse(saved) : [];
});
```

### Saving to localStorage

```typescript
const addItem = (item: Item) => {
  const updated = [...items, item];
  setItems(updated);
  localStorage.setItem('items', JSON.stringify(updated));
};
```

### Form reset helper

```typescript
const resetForm = () => {
  setTitle('');
  setDescription('');
  setIsAdding(false);
};
```

---

## What This Project Does NOT Have

- No backend or API server
- No authentication or user accounts
- No database (localStorage only)
- No testing framework (yet)
- No environment variables required
- No CI/CD pipeline configured
- No SSR or server components

---

## Git Workflow

- The main branch is `master`.
- Feature work by AI assistants is done on branches prefixed with `claude/`.
- Commit messages should be concise and descriptive.
- Do not force-push to `master`.
