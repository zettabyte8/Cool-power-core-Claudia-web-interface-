# ⚡ Cool Power Core — OpenClaudia Web Interface (`v3.0`)

[![Zero Install](https://img.shields.io/badge/Setup-Zero%20Install%20HTML-f97316.svg)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Providers](https://img.shields.io/badge/Providers-Gemini%20%7C%20Claude%20%7C%20Grok%20%7C%20Venice%20%7C%20Mistral%20%7C%20Perplexity%20%7C%20Ollama-10b981.svg)](#editions-directory)

A zero-dependency, browser-native suite of web interfaces for **OpenClaudia** marketing workflows. Every edition is packaged as a single, self-contained `.html` file that runs offline or via GitHub Pages with no Node.js build step, backend server, or npm installation required.

---

## Quick Start

1. **Open the Portal:** Launch `index-v2.html` in any modern browser (or visit your GitHub Pages deployment) to test API keys and launch any edition.
2. **Choose an Edition:** Pick the flagship multi-provider studio (`openclaudia-power-core-v3.html`), a 100% free local setup (`openclaudia-ollama.html`), or a dedicated single-provider build.
3. **Run Skills:** Enter your API key (stored strictly in browser `localStorage`), fill in your persistent **Brand Profile**, choose a skill, and click **Run Skill**.

---

## Editions Directory

### Core Studios & Portals
| File | Description | Highlights |
| :--- | :--- | :--- |
| **`index-v2.html`** | GitHub Pages Portal & Diagnostics | Built-in live API key & Ollama connection tester + launcher cards |
| **`openclaudia-power-core-v3.html`** | Flagship Multi-Provider Studio | 20 skills, SSE token streaming, 3-step automated pipelines, JSON backup/restore |
| **`openclaudia-power-core-v2.html`** | Multi-Provider Studio (`v2`) | 18 skills, output chaining, Brand Profile, custom `SKILL.md` editor |
| **`openclaudia-studio.html`** | Studio Edition (`v1`) | 16 skills, Markdown table renderer, Dark/Light themes |
| **`openclaudia.html`** | Lite Edition | Minimalist single-screen starter interface |

### Dedicated Provider Editions
| File | Provider | Native Features |
| :--- | :--- | :--- |
| **`openclaudia-ollama.html`** | **Ollama (Local / 100% Free)** | Zero API key required, auto-detects local models via `/api/tags` |
| **`openclaudia-gemini.html`** | **Google Gemini** | Free-tier AI Studio key support, native **Google Search Grounding** toggle |
| **`openclaudia-claude.html`** | **Anthropic Claude** | Direct browser CORS support, **Extended Thinking** toggle |
| **`openclaudia-grok.html`** | **xAI Grok** | `grok-3` / `grok-3-mini` support, **Live Search** toggle |
| **`openclaudia-venice.html`** | **Venice.ai** | Zero-data-retention inference, **Web Search** & **Raw System Prompt** toggles |
| **`openclaudia-mistral.html`** | **Mistral AI** | `mistral-large` / `codestral` / `nemo` support + **Safe Prompt** toggle |
| **`openclaudia-perplexity.html`** | **Perplexity Sonar** | Live web research (`sonar-pro`, `sonar-deep-research`), recency filter & auto-citations |

### Documentation & CI/CD
* **`CHANGELOG-v3.md`** — Technical release notes for `v3.0` streaming, pipelines, and Ollama support.
* **`README-and-Agent-Guide.md`** — Full architectural specification and prompt history for AI coding agents.
* **`CONTRIBUTING.md`** — Single-file invariants and `localStorage` namespace conventions.
* **`deploy-pages.yml`** — GitHub Actions workflow for automated GitHub Pages hosting.

---

## Security & Privacy
* **Client-Side Only:** All API requests go directly from your browser (`fetch()`) to your chosen model provider.
* **Isolated Storage:** Each dedicated edition uses a unique `localStorage` prefix (`oc_gemini_`, `oc_claude_`, `oc_mistral_`, `oc_pplx_`, `oc_ollama_`, etc.) so keys and custom skills never collide.
