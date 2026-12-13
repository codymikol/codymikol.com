# Headliner dossier

Research for [#25](https://github.com/codymikol/codymikol.com/issues/25), part of map [#24](https://github.com/codymikol/codymikol.com/issues/24).
Gathered 2026-12-13 from GitHub (`gh repo view`, `gh api`), the npm registry and downloads API, LuaRocks, live HTTP checks, and this repo's `assets/ogs/`.
Numbers are a snapshot taken on that date.

> **Scope note:** this dossier covers public repositories and public websites only. Private repositories are deliberately excluded.

## TL;DR

| Headliner | What it is | Strongest proof | Showable now | Status |
|---|---|---|---|---|
| **karma-webpack** | Webpack preprocessor for Karma | ~557k npm downloads/week, ~25.9M/year; 826★; repo transferred from `webpack-contrib` to Cody | npm/star stats | Mature, quiet; Karma itself is deprecated |
| **git-down** | Cross-platform GitUp rewrite (Kotlin + Compose Desktop) | 389 commits, 132 merged PRs, 31★, active daily | 2 screenshots in `docs/` | Pre-release, very active (GitUp-style Map view underway) |
| **neotest-kotlin** | neotest adapter for Kotlin/Kotest in Neovim | Listed in neotest's official adapter table; v1.0.0; 12★ / 12 forks | Icon SVG, roadmap checklist | v1.0.0 shipped (Jul 2025); co-maintained, mostly by NickHackman |
| **multiverse.nvim** | Neovim project/session switcher ("Universes") | 346 commits, 3 named releases, rich README | Nothing visual (no screenshots/GIFs) | Active (Oct 2026); 3★ |
| **Nix setup** | Public Nix/Neovim configuration artifacts plus the GCS deploy action | kotlin-lsp-flake, nvim flake, gcp-deploy | Nothing visual yet | Thin public footprint |

## Headliners

### karma-webpack

- **What it is:** "Use webpack to preprocess files in karma", the standard bridge between the Karma test runner and webpack. ([README](https://github.com/codymikol/karma-webpack))
- **Why it matters:** It is a load-bearing piece of the JS ecosystem. npm reports **556,680 downloads in the week of 2026-12-06 to 12-12**, **2,346,248 in the last month**, and **25,863,790 from 2025-12-13 to 2026-12-12** (`api.npmjs.org/downloads/point/...`). The repo has **826 stars and 209 forks**. It was created in 2014 (package first published 2014-01-19) under webpack-contrib. `github.com/webpack-contrib/karma-webpack` now redirects to `codymikol/karma-webpack`, so ownership of the repo moved to Cody.
- **Cody's role:** He is the top contributor by commit count: **codymikol 40**, then sokra 37, joshwiens 37, MikaAK 25 (`/contributors`). His commits span 2021-01-14 to 2024-02-13. He led the v5 rewrite: integration tests, GitHub CI, and the `v5.0.0-alpha.4` (Dec 2020) through `v5.0.0` (2021-02-02) releases, then `v5.0.1` (2024-02-01, latest).
- **Most showable:** The download number ("~half a million installs a week"), the 826★, and the "took over a webpack-contrib project" story. There are no visual assets beyond the README's karma and webpack logos.
- **Status:** Mature and quiet. The last push was 2024-08-31 and 7 issues are open. **Caveat:** Karma itself is deprecated ("Karma is deprecated and is not accepting new features or general bug fixes", per the karma-runner/karma README). The downloads come from legacy/Angular installs, so present it as "maintained critical infra at scale", not as a growing project. The npm `maintainers` list still shows webpack folks (evilebottnawi, sokra, jhnns, koaty) and the package's `repository` field still points at webpack-contrib.

### git-down

- **What it is:** "A rewrite from the ground up of the popular GitUp library available on Mac", built in Kotlin + JetBrains Compose Desktop to run on Mac, Linux, and Windows. It has a CLI for opening a repo directly (`docs/CLI.md`). MIT licensed. ([README](https://github.com/codymikol/git-down))
- **Why it matters:** It is Cody's flagship current work. It is a real desktop app, cross-platform, and fills a gap (GitUp is Mac-only). It is also the most visible example of his agent-assisted workflow. Issues carry labels like `agent-complete`, `agent-failed`, and `agent-in-progress`, the repo has a `prompts/` dir, and there are wayfinder maps such as #322 "Wayfinder: GitUp-style Map view".
- **Stats:** 31★, 3 forks, **389 commits**, **132 merged PRs**, 9 open issues. Created 2021-12-01; last push 2026-12-12. No releases.
- **Most showable:** `docs/splash_demo.png` (file selection view) and `docs/example.png` (commit view) are linked in the README. The in-progress **Map view** (commit graph, lanes, branch titles; Aug 2026 commits) would make the best GIF once stable. Issue #327 plans GitUp reference screenshots.
- **Status:** Pre-release and very active. The README warns: "I wouldn't recommend trying to use this for any real world projects until I have a stable release published." A deploy pipeline (#182) is open, so there is no downloadable build to link to yet.

### neotest-kotlin

- **What it is:** An adapter for [neotest](https://github.com/nvim-neotest/neotest) that lets Neovim discover, run, and report Kotlin tests. It supports Gradle and most Kotest specs (Describe, Fun, Annotation, Free, String, Word, Should, Expect, Feature). Not yet supported: Maven, BehaviorSpec, JUnit, kotlin.test. ([README](https://github.com/codymikol/neotest-kotlin))
- **Why it matters:** It is the official answer for Kotlin in neotest. neotest's own README lists it in the adapter table (row "kotlin"; that link points at `codymikol/neotest-kotlin.nvim`, which redirects). It has a community: a neotest Discord channel and a CONTRIBUTING guide.
- **Stats:** 12★, **12 forks**, 154 commits, 29 open issues. Release **v1.0.0 (2025-07-09)** is also published to LuaRocks (luarocks.org shows 53 downloads).
- **Cody's role:** He created it (2024-05-05) and cut v1.0.0, but **NickHackman has 99 commits to Cody's 28**. On the site, credit it as co-maintained.
- **Most showable:** `assets/icon-neotest-kotlin.svg` (the icon, added by meetyingying) and the support-matrix checklist. `assets/` also has two dev screenshots (`neovim-edit-query-command.png`, `neovim-inspect-tree-command.png`), but these show Treesitter tooling, not the plugin running. There is no demo GIF.
- **Status:** Stable 1.x. Last push was 2026-10-04.

### multiverse.nvim

- **What it is:** "Hop between projects, preserving the state of your open tabpages, windows, and buffers." It has a *Universe*/*Multiverse* vocabulary, a Telescope picker, `:MultiverseAlternate` (like `<C-^>` for projects), and a per-universe floating Zellij terminal. ([README](https://github.com/codymikol/multiverse.nvim))
- **Why it matters:** It is Cody's daily-driver tool, and its themed naming is charming: the releases are "0.0.1 – The Big Bang", "0.0.2 – Quiet Quasar", "0.0.3 – Sun Spots". It is also heavily agent-maintained, with issues labeled `agent-butler-finding` and `agent-review-finding`.
- **Stats:** 3★, 1 fork, **346 commits**, 86 open issues (mostly agent-filed chores). Created 2024-01-15; last push 2026-10-25. The last release (0.0.3) was 2024-04-13, so recent work (Zellij terminal, keymaps, title sync) is unreleased.
- **Most showable:** Nothing visual exists. It needs a screen recording of switching universes. The space metaphor is the hook.
- **Status:** Active but **weak on public proof**. It has the lowest stars of the five, no visuals, and stale releases.

### Cody's Nix setup

- **What it is (public pieces only):**
  - `kotlin-lsp-flake`. A Nix flake packaging JetBrains' official kotlin-lsp.
  - `nvim`. LazyVim-based dotfiles with a `flake.nix`.
  - `gcp-deploy`. A reusable GitHub Action workflow that rsyncs a static dir to a GCS bucket; this site deploys with it.
  - `nix`. A **one-day stub** (created and last pushed 2024-10-14, a single `nixos/` dir).
- **Why it matters:** It is the "reproducible everything" story, and the very site you are on is deployed by it.
- **Most showable:** Nothing public tells the story yet. The best asset would be made for the site: a diagram of how the site gets from a push to the browser.
- **Status:** **Thin public footprint.** As a Headliner it needs either a cleaned-up public repo or a write-up/diagram on the site itself.

## Archive inventory

Liveness was checked by HTTP request on 2026-12-13. OG images are in `assets/ogs/` (all 1200×630). Dates and credits come from the current site's `projects` array in `index.html`. Only items that appear on the current public site or in public repos are listed.

| Item | One-liner | Alive? | OG image |
|---|---|---|---|
| **Badger** | Self-service name-badge printer (Go, vanilla JS), Jan 2020, with Kostas & YingYing | **Dead**: badger.ink doesn't resolve | `og-badger.png` |
| **My WiFi Sign** | Printable sign with your WiFi credentials and QR (NestJS), Jan 2020 | **Alive**: mywifisign.com → `/en`, 200 | `og-my-wifi-sign.png` |
| **JSON.link** | Author, document, share, and consume JSON (React, Node), Feb 2020 | **Partly alive**: json.link serves a 2020 shell; API unverified | `og-json-link.png` |
| **Mind Your Banners** | Beautiful cover photos for social profiles (Svelte, Ruby), Feb 2020, with Kostas, Shu & YingYing | **Dead**: domain is now a for-sale page | `og-mind-your-banners.png` |
| **BURN.link** | Secure self-destructing messages (Svelte, OpenPGP, Twilio), Feb 2020, 4 makers | **Alive (shell)**: burn.link serves 200; end-to-end not verified | `og-burn-link.png` |
| **Orderly Menus** | Mobile menus that don't suck (Vue), Aug 2020 | **Repurposed**: order.ly serves a different menu app | `og-orderly.png` |
| **JustShipped** | The maker collective behind all of the above | **Alive**: justshipped.io 200 | `og-just-shipped.png` |
| **LINK** (link-two) | JS13K 2018 multiplayer top-down bullet-hell shooter | **Dead**: Heroku app 404 | `README_IMAGES/link-title.png` in repo |
| **game-kiln** | Simple, extensible web game engine | Repo only | ASCII-art README |

## Surprises and recommendations

1. **karma-webpack is the true Headliner.** Its reach is orders of magnitude beyond the others (~26M downloads/year, 826★). Lead with it, but frame it honestly as stewarding legacy infra, since Karma is deprecated.
2. **The Nix setup is the weakest Headliner as things stand.** Its public footprint is small and the public `nix` repo is a stub. It can only headline if the site itself tells the story, for example with a live diagram of how the site deploys. Otherwise demote it or merge it into an "About my setup" section.
3. **multiverse.nvim is weak on proof** (3★, no visuals, releases stale since 2024). It is fine as a Headliner only if someone records a demo.
4. **neotest-kotlin is mostly NickHackman's code** (99 vs 28 commits). Its standout credential is being listed in neotest's official adapter table. Credit it as co-maintained.
5. **Candidates not in the list:**
   - **LINK / link-two** (JS13K 2018, 6★) is game-jam work that would suit an interactive site.
   - **kotlin-lsp-flake** is a small public artifact that strengthens the Nix story.
6. **Agent-driven development is a cross-cutting story.** git-down and multiverse.nvim (and this very wayfinder process) show Cody running AI agents as a dev team. That could be a theme or Headliner in its own right.
7. **Seven OG images already exist** for the 2020 Archive items. LINK would need a new one.
