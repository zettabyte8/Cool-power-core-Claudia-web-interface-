# ⚡ OpenClaudia Web Interface — Cool Power Core

[![Zero Install](https://img.shields.io/badge/Setup-Zero%20Install-f97316.svg)](#quick-start)
[![Architecture](https://img.shields.io/badge/Architecture-Single--File%20HTML5-0ea5e9.svg)](#repository-structure)
[![Providers](https://img.shields.io/badge/AI%20Providers-Gemini%20%7C%20Venice%20%7C%20Claude%20%7C%20Grok%20%7C%20Ollama-10b981.svg)](#supported-providers)
[![License](https://img.shields.io/badge/License-MIT-64748b.svg)](#license)

A zero-install, browser-native web interface for **OpenClaudia** marketing workflows. Every build in this repository is a self-contained HTML5/CSS3/ES6+ file that runs directly in any modern browser with no Node.js, bundlers, or backend servers required.

---

## Quick Start

* language packs available in zip archives - archive index i18n-INDEX.md

1. **Download or Clone** this repository—or open any single `.html` file directly.
2. **Double-click** `openclaudia-power-core-v2.html` (recommended all-in-one build) or any dedicated provider build (`openclaudia-gemini.html`, `openclaudia-venice.html`, `openclaudia-claude.html`, `openclaudia-grok.html`).
3. **Enter an API Key** (or select **Ollama** for 100% local execution with no key). Keys are stored exclusively in your browser's `localStorage`.
4. **Select a Skill**, enter your product or topic, and click **Run Skill**.

---

## Supported Providers

| Edition / Adapter | Endpoint | Native Toggles & Features | Free Tier Available? |
| :--- | :--- | :--- | :--- |
| **Google Gemini** (`openclaudia-gemini.html`) | `generativelanguage.googleapis.com` | Search Grounding (`google_search`), `gemini-2.5-flash` / `pro` | Yes (Google AI Studio) |
| **Venice.ai** (`openclaudia-venice.html`) | `api.venice.ai` | Zero-data-retention privacy, Web Search, Raw System Prompt toggle | Paid / Credits |
| **Anthropic Claude** (`openclaudia-claude.html`) | `api.anthropic.com` | Direct browser CORS header, Extended Thinking (`budget_tokens`) | Paid / Console Credits |
| **xAI Grok** (`openclaudia-grok.html`) | `api.x.ai` | Live Search (`search_parameters`), `grok-3` / `grok-3-mini` | Paid / xAI Console |
| **OpenRouter** (in Power Core) | `openrouter.ai` | Access to `openrouter/free` and 100+ hosted models | Yes (Free Models) |
| **Local Ollama** (in Power Core) | `localhost:11434` | 100% offline local inference (`llama3.2`, `mistral`, etc.) | 100% Free & Local |

---

## Core Features

* **12–18 Built-in Marketing Skills:** Categorized workflows for SEO Audits, Blog Posts, Social Calendars, Ad Copy, Landing Pages, Cold Outreach, Email Sequences, Competitor Analysis, and Go-To-Market Strategy.
* **Multi-Step Output Chaining:** Click **Chain Output -> Next Skill** to feed the output of one workflow (e.g., an SEO Audit) directly as context into the next workflow (e.g., Viral Blog Post).
* **Live `SKILL.md` Prompt Editor & Custom Skills:** Inspect, customize, or create new reusable marketing skills saved locally in your browser.
* **Persistent Brand Profile:** Define your Brand Name, Target Audience, and Brand Voice once to automatically inject context into every prompt.
* **Rich Markdown & Export Suite:** Built-in Markdown renderer, raw text toggle, word/character counter, clipboard copy, `.md` export, and JSON workspace backup/restore.

---

## Repository Structure

* `openclaudia-power-core-v2.html` — All-in-one multi-provider flagship edition (Gemini, Venice, Claude, Grok, OpenRouter, OpenAI, Ollama).
* `openclaudia-power-core.html` — Multi-provider build with skill chaining and JSON workspace backup/restore.
* `openclaudia-studio.html` — Expanded studio build with 16 skills, Brand Profile, and custom skill builder.
* `openclaudia.html` — Minimalist v1 starter interface.
* `openclaudia-gemini.html` — Dedicated Google Gemini edition with Search Grounding toggle.
* `openclaudia-venice.html` — Dedicated Venice.ai edition with Web Search and Raw System Prompt toggles.
* `openclaudia-claude.html` — Dedicated Anthropic Claude edition with Extended Thinking toggle.
* `openclaudia-grok.html` — Dedicated xAI Grok edition with Live Search toggle.
* `README-and-Agent-Guide.md` — Full prompt history, changelog, and architectural handoff guide for AI agents.

---

## Security & Privacy

* **Zero Backend:** All requests go directly from your browser to your selected AI provider's official REST API.
* **Local Storage Only:** API keys, custom skills, Brand Profiles, and run history remain strictly inside your browser's `localStorage`.

---

## License

MIT License — free to use, modify, and distribute.
