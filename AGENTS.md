# AGENTS.md

Slidev presentation for **fwdays AI Summit 2026** — keynote
"Agent Skills Superpowers — суперсили AI-агентів" by В'ячеслав Колдовський
(SoftServe).

## Environment & commands

- Node 20+, npm
- `npm run dev` — dev server
- `npm run build` — production build (writes to `dist/`)
- `npm run export` — PDF export

## Hard requirements

- **Aspect ratio**: 16:9 (Slidev default — do NOT override).
- **Background**: WHITE (`#ffffff`) on every slide. Never use dark covers
  (no `background: https://cover.sli.dev`, no dark gradient layouts).
- **Language**: Ukrainian only. Key English terms in parentheses on first mention.
- **No emoji** in slide content (per user preference).
- **Brand accent**: teal `#1aa39a` (matches AI Summit logo).

## Repo structure

- `slides.md` — entry point, imports modules via `src:`
- `pages/00-intro.md` — speaker, Matrix hook, skill definition, agenda
- `pages/01-anatomy.md` — Agent Skill anatomy and ecosystem
- `pages/02-dev-cases.md` — developer-oriented skill cases
- `pages/03-non-dev-cases.md` — non-developer skill cases and platforms
- `pages/04-operations-demo.md` — Conference Operations Agent demo storyline
- `pages/99-outro.md` — wrap-up + thanks
- `public/` — static assets (logo, title bg, speaker photo, QR)
- `components/` — reusable Vue components (e.g. `AiSummitLogo.vue`)
- `layouts/` — custom layouts

## Slide conventions

- Use `<v-clicks>` for progressive reveal; **the last item must end with a
  period**, other items have no period.
- Mermaid: use `<br/>` (NOT `\n`) for line breaks; add explicit `direction LR`
  inside subgraphs when parent is `graph LR`.
- Quote node labels with parentheses/colons: `A["Step (one)"]`.
- Reference assets from `public/` as `/file.ext`.

## Source material

This deck reuses the visual and infrastructure setup from
`c:/Projects/pm/2026-fwdays-ai-summit-agentic-brownfield/` and condenses
research about Agent Skills, ready-made skill ecosystems, and demo cases for
fwdays AI Summit 2026.
