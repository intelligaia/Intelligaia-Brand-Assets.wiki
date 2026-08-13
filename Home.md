# Intelligaia Brand Assets — Project Wiki

The single source of truth for how Intelligaia work looks and reads. This wiki tracks project structure, planning, and daily progress.

---

## Quick links

| What | Link |
|---|---|
| **Live site** | https://intelligaia.github.io/Intelligaia-Brand-Assets/ |
| **Repo** | https://github.com/intelligaia/Intelligaia-Brand-Assets |
| **Dark theme landing** | https://intelligaia.github.io/Intelligaia-Brand-Assets/dark/00%20Home.html |
| **AGENTS.md** (agent entry point) | https://github.com/intelligaia/Intelligaia-Brand-Assets/blob/main/AGENTS.md |
| **Figma source** | _Pending — link to be added_ |

---

## What this project is

A brand portal + asset library for Intelligaia. Two audiences, one source:

- **Humans** browse the HTML portal (`website/light/` and `website/dark/`)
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
│   ├── index.html                 redirect → dark/00 Home.html
│   ├── START HERE.html            theme-switcher portal
│   ├── index.json                 machine-readable repo map
│   ├── assets/                    279+ shared assets (illustrations, icons, tokens, marketing)
│   │   ├── manifest.json          every asset indexed
│   │   ├── tokens/                design tokens (W3C, CSS, SCSS, JSON)
│   │   ├── illustrations/         characters, devices, nature, objects
│   │   ├── marketing/             banners, sections, people, lettering
│   │   └── icons/ waves/ letters/ brand/ diagrams/ service-catalog/
│   ├── light/                     21 pages (full system)
│   └── dark/                      12 pages (home, foundations, playbooks, collateral)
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
- Portal is live on GitHub Pages (GitHub Actions workflow build)
- Dark theme: 12 pages (home, foundations, playbooks, collateral, social)
- Light theme: 21 pages (full system including illustration library, asset detail)
- 5 Claude skills under `Intelligaia Skills/`
- 2 additional modules: Nucleux Base Components, Readout Tracker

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

- [[Daily Updates]] — day-by-day log of what changed, committed, and planned