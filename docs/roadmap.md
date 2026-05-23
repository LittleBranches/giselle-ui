# @alexrebula/giselle-ui — Roadmap

Standalone React + TypeScript UI component library. Independent theming via CSS Custom Properties. No MUI.

See [`styling-roadmap.md`](./styling-roadmap.md) for the full styling strategy and Phase A/B details.

Status legend: ✅ Done · 🔄 In progress · ⬜ Planned · ⏸ Blocked

---

## Current state — May 2026

Baseline component set shipped (`Button`, `ThemeProvider`, `useTheme`, `cn()`). CSS Custom Properties theming in place with light/dark mode support. Phase A (CSS Modules) is next.

---

## Phase A — CSS Modules ⬜

| Item                                                        | Status |
| ----------------------------------------------------------- | ------ |
| Enable `cssModules: true` in `tsup.config.ts`               | ⬜     |
| Add `button.module.css` alongside `button.tsx`              | ⬜     |
| Keep `styles.css` for global `--giselle-*` token definitions | ⬜     |
| Storybook story: verify scoped class in DOM, `className` override works | ⬜ |

---

## Phase B — Component Expansion ⬜

| Item                                                        | Status |
| ----------------------------------------------------------- | ------ |
| Additional primitive components (Input, Card, Badge)        | ⬜     |
| Each component ships with Storybook story + Vitest tests    | ⬜     |
| `asChild` / `@radix-ui/react-slot` pattern where polymorphism is needed | ⬜ |

---

## Phase C — Tailwind v4 (conditional) ⬜

Evaluate when Phase B reaches 8+ components. Decision gate documented in `styling-roadmap.md`.

| Item                                                        | Status |
| ----------------------------------------------------------- | ------ |
| Evaluate Tailwind v4 vs CSS Modules at Phase B completion   | ⬜     |
| Decision documented in `styling-roadmap.md`                 | ⬜     |
