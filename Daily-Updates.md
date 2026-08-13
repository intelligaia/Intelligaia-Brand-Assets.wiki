# Daily Updates

Day-by-day log of what changed, what was committed, and what's planned for the Intelligaia Brand Assets project.

---

## Thursday, 13 August 2026

### What happened today
- **Portal home page redesign (in progress, uncommitted)** — replaced the old CSS-drawn collage cutouts (cream-mounted photos, paper-edge filters, sticky notes) with five new PNG banner assets (`website/assets/Website banner assets/`). The new hero uses alpha-aware `drop-shadow` instead of `box-shadow`, arranged as a story diagonal following the site's IA order: foundations (swatches, type) → brand assets (characters) → construction (lighthouse) → shipped artifact (capability statement). Both dark and light home pages updated (~145 lines changed each).
- **5 new banner assets added** (untracked): Lighthouse, Characters, Swatches, Typo, Capability Statement.

### Commits pushed today (Aug 12–13)

| Commit | Author | What |
|---|---|---|
| `e2ed4f5` | Yogesh Singh | Add Intelligaia Whitepaper Skill module — one-click `.skill` zip with SKILL.md, design-system, workflow, dos/don'ts, section prompts, profiles, intake protocol, sync matrix, naming convention, placeholder system, shell HTML, logo |
| `32a199a` | Neeraj | Expand CPQ Insight skill — capabilities, integrations, journeys, UX modules |
| `3ce3e21` | Neeraj | Add Intelligaia Landing Page skill (Agentic Pages v11 system) under Intelligaia Skills/ — SKILL.md, 4 level files (L0–L3), 5 reference files, .skill package |
| `d805589` | Aryan | v1 (Google Doc Skill placeholder) |
| `2f406e4` | Neeraj | Add Smart Driving Test case study (V2) + poster (V1) |
| `1fa76ec` | Neeraj | Add CPQ Insight skill (v0.4) — full knowledge package |
| `f5b43f2` | Yogesh Singh | Add Intelligaia Landing Page skill module (.skill + SKILL.md, levels, reference assets) |
| `737904e` | Yogesh Singh | Branding wordmark, Assets nav label, whitepapers split back out |
| `c418790` | Yogesh Singh | Catalog: fixed A4 stage, golden-ratio grid toggle, hero spacing |
| `6a8effc` | Yogesh Singh | Navigation rebuild: spectrum wordmark, merged publications, resources bar |
| `03c7a85` | Neeraj | Group Intelligaia skills under 'Intelligaia Skills/' parent folder |
| `8e89d7c` | Yogesh Singh | Add whitepaper HTML files: Intelligaia Case Study AI-EAM 2026 + AgentVine case study |
| `3b85521` | Yogesh Singh | Fix stale repo URLs after rename; register modules in index.json |
| `76efdb6` | Yogesh Singh | Diagrams: documented gallery of all seven published diagrams |

### Uncommitted local changes
- `website/dark/00 Home.html` — hero collage redesign (CSS cutouts → PNG banner assets)
- `website/light/00 Home.html` — same hero redesign for light theme
- `website/assets/Website banner assets/` — 5 new PNG files (Lighthouse, Characters, Swatches, Typo, Capability Statement)

### Tasks for tomorrow
- [ ] Commit and push the home page hero redesign + new banner assets
- [ ] _Add more tasks here_

---

## Wednesday, 12 August 2026

### What happened
- **Repo renamed** from `Intelligaia-Illustration-Library-` to `Intelligaia-Brand-Assets`
- **Local folder renamed** to match
- **Portal restructured** — moved `light/`, `dark/`, `assets/`, `index.html`, `START HERE.html`, `index.json` into `website/` subfolder
- **GitHub Pages switched** from legacy builder to GitHub Actions workflow (`.github/workflows/pages.yml`)
- **Root `index.html` redirect** changed from `START HERE.html` to `dark/00 Home.html` (dark theme is the landing page)
- **`index.json` updated** — fixed all URLs for new repo name + `website/` paths
- **AGENTS.md + README.md updated** — all folder references reflect new structure
- **Multiple skills added** — Whitepaper Skill, Landing Page skill, CPQ Insight skill, Google Doc Skill placeholder
- **Nucleux Base Components** module added by Prabhjit
- **Readout Tracker Project Status** module added by Rajiv

### Key commits
- `ee18afc` Restructure: move portal into website/ subfolder, add GitHub Actions Pages workflow
- `f6bca80` Root redirect → dark/00 Home.html (dark theme landing page)
- `82e5d58` (Rajiv) Add Readout Tracker Project Status module — 10-slide template deck
- `e113bd3` (Prabhjit) nucleux-base-components-skill