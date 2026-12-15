<div align="center">

# 🏀 82-0 Helper

**Real-time Classic mode draft advisor for `82-0.com` — right inside your browser.**

*Manifest V3 Chromium extension · Historical NBA stats scoring · Reroll probabilities · 100% local & zero telemetry.*

<br />

[![CI](https://github.com/Boblebol/82-0-helper/actions/workflows/ci.yml/badge.svg)](https://github.com/Boblebol/82-0-helper/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Boblebol/82-0-helper?style=flat-square&color=f59e0b)](https://github.com/Boblebol/82-0-helper/releases)
[![Manifest V3](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-0ea5e9?style=flat-square)](#install-from-a-release)
[![Zero Telemetry](https://img.shields.io/badge/telemetry-zero_%7C_local--only-22c55e?style=flat-square)](#privacy-and-permissions)
[![License: MIT](https://img.shields.io/badge/license-MIT-6366f1?style=flat-square)](./LICENSE)

<br />

**[🌐 Landing Page](https://82-0-helper.alexandre-enouf.fr/)** · **[✨ Why 82-0 Helper?](#-why-82-0-helper)** · **[📦 Install](#-install-from-a-release)** · **[⚡ Quickstart](#-quickstart-under-30-seconds)** · **[🏗️ Architecture](#-architecture)**

</div>

---

## ✨ Why 82-0 Helper?

Drafting the highest-scoring historical NBA roster on [`82-0.com`](https://www.82-0.com/) means cross-referencing decades, franchises, and career peaks on the fly. **82-0 Helper** adds a clean French right-side advisor panel directly on the page — reading the visible game state, comparing the current roll against bundled player data, and recommending the optimal pick **without automating gameplay**.

| Pillar | What you get |
| :--- | :--- |
| **🎯 Classic Mode Draft Advisor** | Instant pick recommendations for the active team and decade roll, with estimated game-score impact for each candidate. |
| **🎲 Smart Reroll Probabilities** | Quantifies the probability of rolling a better pick and tracks your 1 team reroll and 1 era reroll per game. |
| **🛠️ Manual Roster Fallback** | Editable roster controls when the visible page state is incomplete, plus contextual French help tooltips. |
| **🔒 Zero Automation & Zero Telemetry** | Manifest V3 content script for Chrome, Edge, and Brave. Never clicks buttons, submits drafts, or sends data outside your browser. |

> [!NOTE]
> **UI Language & Scope:** The extension sidebar UI is in **French**. It assists Classic mode analysis only and never modifies game state or automates user actions on `82-0.com`.

---

## 📦 Install From A Release

1. Download the latest zip from the [**GitHub Releases page**](https://github.com/Boblebol/82-0-helper/releases).
2. Unzip it locally.
3. Open `chrome://extensions` in Chrome, Edge, or Brave.
4. Enable **Developer mode** and click **Load unpacked**.
5. Select the unzipped extension folder.
6. Open [`https://www.82-0.com/`](https://www.82-0.com/) and start a Classic mode game.

After upgrading, click **Reload** for the extension in `chrome://extensions`, then refresh `82-0.com`.

---

## ⚡ Quickstart (Under 30 Seconds)

**Requires:** Node.js `18.18+` and `npm`.

```bash
# 1. Clone and install dependencies
git clone https://github.com/Boblebol/82-0-helper.git
cd 82-0-helper
npm install

# 2. Run quality gate (Vitest + TypeScript + Extension build)
npm test && npm run typecheck && npm run build

# 3. Load dist/ as an unpacked extension in chrome://extensions
```

| Script | Purpose |
| :--- | :--- |
| `npm test` | Runs Vitest unit and DOM fixture test suite |
| `npm run typecheck` | Runs strict TypeScript checks (`tsc --noEmit`) |
| `npm run build` | Builds the Manifest V3 extension bundle into `dist/` |
| `npm run dev:landing` | Starts the marketing landing page dev server (`landing/`) |
| `npm run build:landing` | Builds the Netlify landing page into `landing/dist/` |
| `npm run generate:changelog` | Regenerates `CHANGELOG.md` from `releases.json` |

### Release Packaging & Versioning

Release metadata lives in `releases.json` so the Netlify landing page (`landing/dist`) and `CHANGELOG.md` stay aligned:

```bash
npm run generate:changelog
npm run build
cd dist && zip -r ../release/82-0-helper-vX.Y.Z.zip .
```

The zip must contain `manifest.json`, `content.js`, and `content.js.map` at the archive root.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    DOM["82-0.com Page DOM<br/>(Team, Decade, Roster)"] --> Content["Content Script<br/>(src/content + src/styles)"]
    Data["Bundled NBA Dataset<br/>(src/data)"] --> Scoring["Scoring & Reroll Engine<br/>(src/scoring + src/domain)"]
    Content --> Scoring
    Scoring --> Panel["French Advisor Sidebar<br/>(Pick Impact & Reroll Odds)"]
    Content <--> Storage["chrome.storage.local<br/>(src/storage)"]
```

```text
src/content/      DOM detection and sidebar rendering
src/data/         Bundled historical NBA player data
src/domain/       Shared domain types
src/scoring/      Recommendation and projection logic
src/storage/      Manual state persisted with chrome.storage
src/styles/       Sidebar CSS
landing/          Marketing landing page (Vite + Netlify)
tests/            Unit and DOM fixture tests
```

---

## 🔒 Privacy And Permissions

82-0 Helper requests only:

- **`storage`** — remembers manual roster edits and reroll state locally.
- **`https://www.82-0.com/*`** — injects the advisor sidebar on the game site.

No background service worker, no external API calls, and no telemetry.

---

## 📖 Documentation

- **[`CHANGELOG.md`](./CHANGELOG.md)** — Full version history generated from `releases.json`.
- **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** — Local workflow, checks, and pull request guidelines.
- **[`SECURITY.md`](./SECURITY.md)** — Vulnerability reporting policy.
- **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)** — Community standards.

---

## 🏆 Contributors

<!-- CONTRIBDEX:START -->
<p align="center">
  <a href="https://github.com/Boblebol"><img src="./.contribdex/chibi/boblebol.svg" width="84" alt="Boblebol (PRISM · 174 pts)" /></a>
</p>
<p align="center"><sub><a href="https://github.com/Boblebol">@Boblebol</a></sub></p>
<!-- CONTRIBDEX:END -->

---

## ⚖️ License & Credits

- **License:** Released under the [**MIT License**](./LICENSE).
- **Disclaimer:** This project is not affiliated with, endorsed by, or sponsored by `82-0.com`. It is an independent helper extension for personal gameplay analysis.
- **Author:** Built by [Alexandre Enouf (`@Boblebol`)](https://github.com/Boblebol) · [Portfolio](https://alexandre-enouf.fr).
