# Intelligaia Brand Assets — Project Wiki

The single source of truth for how Intelligaia work looks and reads. This wiki tracks project structure, planning, and daily progress.

---

## Quick links

| What | Link |
|---|---|
| **Live site (v2 — current)** | https://intelligaia.github.io/Intelligaia-Brand-Assets/ |
| **v2 landing page** | https://intelligaia.github.io/Intelligaia-Brand-Assets/v2/00%20Home.html |
| **v2 design system** | https://intelligaia.github.io/Intelligaia-Brand-Assets/v2/ds/00%20Start.html |
| **v2 marketing** | https://intelligaia.github.io/Intelligaia-Brand-Assets/v2/mk/00%20Start.html |
| **v1 dark theme (archived)** | https://intelligaia.github.io/Intelligaia-Brand-Assets/dark/00%20Home.html |
| **v1 light theme (archived)** | https://intelligaia.github.io/Intelligaia-Brand-Assets/light/00%20Home.html |
| **Repo** | https://github.com/intelligaia/Intelligaia-Brand-Assets |
| **AGENTS.md** (agent entry point) | https://github.com/intelligaia/Intelligaia-Brand-Assets/blob/main/AGENTS.md |
| **Figma source** | _Pending — link to be added_ |

---

## What this project is

A brand portal + asset library for Intelligaia. Two audiences, one source:

- **Humans** browse the HTML portal (`website/v2/` — current version, `website/dark/` + `website/light/` — v1 archived)
- **Agents** parse `website/index.json`, `website/assets/manifest.json`, and the `page-spec` JSON block embedded in every playbook page

The repo is organised as **modules** — self-contained brand deliverables that share this root.

---

## Repository structure

```
Intelligaia Brand Assets/
├── AGENTS.md                      agent entry point (also CLAUDE.md)
├── README.md                      human overview
├── .github/workflows/             GitHub Actions — Pages deploy
├── docs/                          setup notes
│
├── website/                       ── the brand portal (GitHub Pages)
│   ├── index.html                 redirect → v2/00 Home.html (current version)
│   ├── START HERE.html            v1 theme-switcher portal (archived)
│   ├── index.json                 machine-readable repo map
│   ├── assets/                    shared by all versions — 279+ files
│   │   ├── manifest.json          every asset indexed
│   │   ├── tokens/                design tokens (W3C, CSS, SCSS, JSON)
│   │   ├── illustrations/         characters, devices, nature, objects
│   │   ├── marketing/             banners, sections, people, lettering
│   │   └── icons/ waves/ letters/ brand/ diagrams/ service-catalog/
│   │
│   ├── v2/                        ── CURRENT VERSION (live)
│   │   ├── 00 Home.html           landing page
│   │   ├── ds/                     design system (Foundations, Asset Library, Category, Asset Detail, Construction, Tokens)
│   │   └── mk/                     marketing (Service Catalog, Case Studies, Whitepapers, Landing Pages, Diagrams, Social, Skills)
│   │
│   ├── dark/                      ── v1 (archived, still accessible)
│   └── light/                     ── v1 (archived, still accessible)
│
├── Intelligaia Skills/            ── Claude skills (grouped)
│   ├── Intelligaia Slide Deck Skill/     on-brand decks (Montserrat, #FFD700)
│   ├── Intelligaia Landing Page skill/   agentic pages v11 system (Oswald/Geist, dark)
│   ├── Intelligaia CPQ Skill/            CPQ / Quote-to-Cash knowledge
│   ├── Intelligaia Whitepaper Skill/    whitepaper builder (.skill zip)
│   └── Intelligaia Google Doc Skill/    planned (placeholder)
│
├── Nucleux Base Components/       ── Nucleux UI component skill
└── Readout Tracker Project Status/ ── project readout & status slide templates
```

---

## Site versions

| Version | Status | Path | Landing page |
|---|---|---|---|
| **v2** | ✅ Current (live) | `website/v2/` | `v2/00 Home.html` |
| **v1 dark** | Archived (still accessible) | `website/dark/` | `dark/00 Home.html` |
| **v1 light** | Archived (still accessible) | `website/light/` | `light/00 Home.html` |

The root `index.html` redirects to `v2/00 Home.html`. v1 pages remain live at their direct URLs but are no longer the default landing.

---

## Two typography systems

| Surface | Display / headings | Body | Signature colour |
|---|---|---|---|
| **Web & digital** (`website/`) | Oswald 400/500 | Geist 400 | `#FFC800` |
| **Presentations** (Slide Deck Skill) | Montserrat Bold/ExtraBold/Black | Montserrat Medium 12pt | `#FFD700` |

**Status: intentional divergence, pending unification.** Do not mix within one artifact.

---

## Branches

| Branch | Contains | Use |
|---|---|---|
| `main` | Full repo — portal, assets, skills, docs | Cloning, contributing |
| `assets` | Assets at root, nothing else | Direct URL consumption |

---

## Planning & management

### Current state
- **v2 is live** — new site version with `ds/` (design system) and `mk/` (marketing) sub-sections
- v1 dark + light themes archived but still accessible
- 5 Claude skills under `Intelligaia Skills/`
- 2 additional modules: Nucleux Base Components, Readout Tracker
- GitHub Actions auto-deploys on push to `main`

### How we manage this repo
1. **All changes go through `main`** — no long-lived feature branches
2. **Commit messages are descriptive** — list what changed and why
3. **Wiki tracks daily progress** — see [[Daily Updates]]
4. **Pages auto-deploys** on push to `main` (GitHub Actions workflow at `.github/workflows/pages.yml`)
5. **Figma is the design source of truth** — repo is the published mirror; when they disagree, Figma wins

### Team
- **Yogesh Singh** (@Yogesh370) — repo admin, portal development
- **Aryan** — portal development
- **Neeraj** (@NeerajDevGit) — skills (CPQ, Landing Page)
- **Prabhjit Singh** — Nucleux Base Components
- **Rajiv Kaul** — Readout Tracker Project Status

---

## Pages

- [Daily Updates](https://github.com/intelligaia/Intelligaia-Brand-Assets/wiki/Daily-Updates) — day-by-day log of what changed, committed, and planned
- [Design Log](https://github.com/intelligaia/Intelligaia-Brand-Assets/wiki/Design-Log) — standing reference: the brief, the goal, the structure, the jobs-to-be-done framework, standing rules, defects register
- [Inspiration Links](https://github.com/intelligaia/Intelligaia-Brand-Assets/wiki/Inspiration-Links) — shared design-inspiration list: layouts, galleries, animation