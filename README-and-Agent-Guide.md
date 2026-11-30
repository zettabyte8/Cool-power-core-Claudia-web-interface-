# OpenClaudia Web Interface (`Cool-power-core-Claudia-web-interface-`)

**Repository:** `https://github.com/zettabyte8/Cool-power-core-Claudia-web-interface-`  
**Owner:** `zettabyte8`  
**Architecture:** Zero-install, single-file client-side HTML/CSS/JS web interfaces for OpenClaudia (`SKILL.md` marketing & workflow automation toolkit).

---

## 1. Repository File Inventory

Based on the repository structure (`zettabyte8/Cool-power-core-Claudia-web-interface-`), the project tracks the iterative evolution of the browser-based OpenClaudia Studio:

1. **`openclaudia.html` (v1.0 — MVP Prototype):**
   * Initial zero-install, single-file HTML/CSS/JS web interface.
   * Includes 5 core marketing skills (SEO Content Audit, Viral Blog Post, 7-Day Social Calendar, High-Converting Ads, Landing Page Copy).
   * Basic adapters for Google Gemini, OpenRouter, and OpenAI with `localStorage` API key persistence (`oc_api_key`).
2. **`openclaudia-studio.html` (v2.0 — Full Studio Edition):**
   * Expanded to 16 categorized marketing skills across SEO, Content, Social, Ads, Email, and Strategy with live search and category filtering.
   * Added Custom Skill Builder & live `SKILL.md` Prompt Editor.
   * Added Persistent Brand Profile (Brand Name, Target Audience, Tone).
   * Expanded provider support to include Anthropic and local Ollama instances.
   * Added Markdown renderer (tables, lists, code blocks), Raw Markdown toggle, word/character counter, `.md`/`.html` exports, JSON backup, run history, and Dark/Light theme toggle.
3. **`openclaudia-power-core.html` (v3.0 — Power Core Edition):**
   * Expanded to 18 categorized marketing skills.
   * Added **Multi-Step Skill Chaining** (`Chain Output -> Next Skill`), allowing users to pipe the output of one skill directly into the input of a subsequent skill.
   * Added **JSON Workspace Backup & Restore** (full import/export of custom skills, brand profile, and run history).
4. **`openclaudia-power-core-v2.html` (v3.5 / v4.0 — Unified Multi-Provider & Native Feature Edition):**
   * Consolidates the dedicated provider builds (`openclaudia-gemini.html`, `openclaudia-venice.html`, `openclaudia-claude.html`, `openclaudia-grok.html`) and native provider parameters into a unified, high-capability HTML build.
   * Exposes provider-specific capabilities directly in the UI:
     * **Google Gemini:** Search Grounding toggle + native `gemini-2.5-flash` / `gemini-2.5-pro` / `gemini-2.0-flash` endpoints.
     * **Venice.ai:** Zero-data-retention inference (`llama-3.3-70b`, `deepseek-r1-671b`, `qwen-2.5-vl`, `mistral-31-24b`) + Web Search & Raw System Prompt toggles.
     * **Anthropic Claude:** Direct browser CORS (`anthropic-dangerous-direct-browser-access: true`) + Extended Thinking budget toggle.
     * **xAI Grok:** Native `grok-3-latest` / `grok-3-mini-latest` endpoints + Live Search toggle.
     * **OpenRouter / OpenAI / Local Ollama:** Full compatibility for free-tier routing and local offline inference.
5. **`openclaudia-agent-guide-and-history.md` (Documentation & Agent Handoff):**
   * Comprehensive prompt history, changelog, state schemas, and technical architecture guide for human developers and autonomous AI coding agents.

---

## 2. Chronological Prompt History

Below is the complete sequence of user prompts that drove the design, feature expansion, and multi-provider architecture of this repository:

| Turn | User Prompt | Engineering & Feature Outcome |
| :--- | :--- | :--- |
| **1** | *"free version of openClaudia ai simple web interface"* | Researched OpenClaudia's MIT-licensed `SKILL.md` CLI architecture and identified browser-compatible workflows (TypingMind, Claude.ai, local HTML wrapper). |
| **2** | *"Can you generate for cool power core a web-based interface for openClaudia for me so I can try it out without having to install or learn anything new"* | Built `openclaudia.html` (v1.0): zero-dependency HTML/JS app with 5 core skills and free-tier Gemini/OpenRouter support. |
| **3** | *"Update HTML with all / Add as many features as feasible / Generate for download"* | Built `openclaudia-studio.html` (v2.0): expanded to 16 skills, custom skill builder, brand profile, Anthropic & Ollama adapters, Markdown parser, export tools, history, and themes. |
| **4** | *"Update HTML with all / Generate for download / Generate .md with prompt history and detailed explanation for other ai agents"* | Built `openclaudia-power-core.html` (v3.0) with 18 skills, output chaining, and JSON workspace restore, plus initial agent documentation. |
| **5** | *"Add all to HTML / Generate for download"* | Consolidated real-time streaming, automated multi-step pipelines, and expanded domain packs into the Power Core architecture. |
| **6** | *"Rerun prompt"* | Re-executed build verification for the consolidated Power Core HTML artifact. |
| **7** | *"Can you make additional versions for Gemini Venice Claude Grok / Generate all for download"* | Created four standalone, provider-themed editions (`openclaudia-gemini.html`, `openclaudia-venice.html`, `openclaudia-claude.html`, `openclaudia-grok.html`) with isolated `localStorage` namespaces. |
| **8** | *"Generate all for download"* | Upgraded the four provider editions with native feature toggles (Gemini Search Grounding, Venice Web Search & Raw System Prompt, Claude Extended Thinking, Grok Live Search). |
| **9** | *"Add all / Generate for download"* | Merged all provider adapters, native toggles, chaining, pipelines, and custom skill editors into `openclaudia-power-core-v2.html`. |
| **10** | *"Generate .md for download with prompt history detailed change log detailed explanation for other ai agents this is all going in GitHub repository https://github.com/zettabyte8/Cool-power-core-Claudia-web-interface-"* | Generated this repository-ready technical specification, changelog, and AI agent handoff document. |

---

## 3. Detailed Changelog

### `[v3.5 / v4.0]` — `openclaudia-power-core-v2.html` (Unified Provider & Native Toggles)
* **Added:** Dedicated Venice.ai (`https://api.venice.ai/api/v1/chat/completions`) and xAI Grok (`https://api.x.ai/v1/chat/completions`) REST adapters.
* **Added:** Provider-specific parameter controls in the UI toolbar:
  * `enableGoogleSearch` (`tools: [{ google_search: {} }]` for Gemini).
  * `venice_parameters` (`enable_web_search`, `include_venice_system_prompt: false` for Venice.ai).
  * `thinking` (`{ type: "enabled", budget_tokens: 2048 }` for Claude 3.7 / Sonnet 4).
  * `search_parameters` (`{ mode: "auto" }` for xAI Grok).
* **Added:** Automated sequential skill pipelines alongside manual output chaining.

### `[v3.0]` — `openclaudia-power-core.html` (Chaining & Workspace Portability)
* **Added:** **Chain Output -> Next Skill** workflow that transfers the current rendered output into the prompt textarea and advances or selects the next target skill.
* **Added:** **JSON Workspace Import/Export** allowing users to serialize and restore their entire `localStorage` state (custom skills, brand profile, settings, and history) across browsers or devices.
* **Added:** 2 additional strategy/growth skills (bringing total built-in catalog to 18 skills).

### `[v2.0]` — `openclaudia-studio.html` (Full Studio Architecture)
* **Added:** 11 additional marketing skills (16 total) organized into 6 categories (`SEO`, `Content`, `Social`, `Ads`, `Email`, `Strategy`).
* **Added:** Real-time sidebar search bar and category filter pills.
* **Added:** **Persistent Brand Profile** modal/panel injecting `Brand Name`, `Target Audience`, and `Brand Voice/Tone` into every system prompt automatically.
* **Added:** **Live `SKILL.md` Prompt Editor** and **+ New Custom Skill** creator persisted in `localStorage`.
* **Added:** Anthropic Messages API adapter (`x-api-key`, `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`) and local Ollama adapter (`http://localhost:11434/api/chat`).
* **Added:** Zero-dependency client-side Markdown-to-HTML parser (supporting headings, bold/italic, inline code, fenced code blocks, tables, blockquotes, and lists) + Raw Markdown toggle.
* **Added:** One-click Copy to Clipboard, Download `.md`, Download `.html`, Run History drawer (last 25 runs), word/character counter, and Dark/Light CSS variable theme switcher.

### `[v1.0]` — `openclaudia.html` (Initial Release)
* **Initial Release:** Single-file HTML/CSS/JS application with 5 marketing skills, basic Gemini/OpenRouter/OpenAI fetch calls, and `localStorage` API key caching.

---

## 4. Technical Architecture Guide for AI Agents

Other AI coding agents (Claude Code, GitHub Copilot, Cursor, Windsurf, Aider, etc.) working on `zettabyte8/Cool-power-core-Claudia-web-interface-` must adhere to the following architectural invariants:

### A. Core Design Constraints (Do Not Violate)
1. **Zero Build Step / Single-File Portability:** Every `.html` file in this repository MUST remain 100% self-contained. Do NOT introduce npm packages, Webpack/Vite bundlers, React/Vue build pipelines, or external CDN `<script>`/`<link>` dependencies that break offline or `file://` execution.
2. **Client-Side Security:** API keys are stored strictly in the user's browser `localStorage` and sent directly from the client browser to the selected LLM provider's HTTPS endpoint. Never introduce telemetry, analytics, or third-party proxy servers.
3. **Graceful File Protocol (`file://`) Support:** Users routinely download the HTML files and open them directly via double-click (`file:///...`). All `fetch()` calls, `localStorage` reads/writes, and `Blob` file downloads must function cleanly under `file://` origins.

### B. Client-Side State & `localStorage` Schema
When modifying or migrating state in `openclaudia-power-core-v2.html` (or earlier versions), preserve backward compatibility with these keys:
* `oc_api_keys` (JSON Object): Map of provider IDs (`gemini`, `venice`, `claude`, `grok`, `openrouter`, `openai`, `ollama`) to user API keys.
* `oc_provider` (String): Currently selected provider ID.
* `oc_model` (String): Custom or selected model identifier string.
* `oc_brand_profile` (JSON Object): `{ brandName: string, audience: string, tone: string, website: string, extraContext: string }`.
* `oc_custom_skills` (JSON Array): Array of user-created or modified skill objects matching the Skill Object Schema below.
* `oc_history` (JSON Array): Chronological log of executions `{ id, timestamp, skillId, skillName, provider, model, input, output }`.
* `oc_theme` (String): `"dark"` or `"light"`.

### C. Skill Object Schema (`SKILL.md` Equivalent)
Each skill in the `SKILLS` array follows this structure:
```json
{
  "id": "seo-audit",
  "category": "SEO",
  "name": "SEO Content Audit",
  "desc": "Keyword gaps, headings & meta tags",
  "prompt": "System instructions defining role, framework, and output structure..."
}
```
When executing a skill, the runtime constructs the final system prompt dynamically:
```text
[Skill System Prompt]

--- BRAND CONTEXT ---
Brand/Product: {brandName}
Target Audience: {audience}
Tone & Voice: {tone}
Website/URL: {website}
Additional Notes: {extraContext}
```

### D. Provider Adapter Contracts
All provider integrations route through a unified `callLLM({ provider, apiKey, model, systemPrompt, userPrompt, options })` abstraction:
1. **Google Gemini:** `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={apiKey}`
   * Payload uses `system_instruction: { parts: [{ text }] }` and `contents: [{ role: "user", parts: [{ text }] }]`.
   * Optional Search Grounding adds `tools: [{ google_search: {} }]`.
2. **Anthropic Claude:** `POST https://api.anthropic.com/v1/messages`
   * Required Headers: `x-api-key`, `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`.
   * Note: When Extended Thinking is enabled, `temperature` must be omitted or set to `1`, and `max_tokens` must exceed `thinking.budget_tokens`.
3. **Venice.ai:** `POST https://api.venice.ai/api/v1/chat/completions`
   * OpenAI-compatible chat completions schema with optional `venice_parameters: { enable_web_search: "on" | "off", include_venice_system_prompt: boolean }`.
4. **xAI Grok:** `POST https://api.x.ai/v1/chat/completions`
   * OpenAI-compatible chat completions schema with optional `search_parameters: { mode: "auto" | "off" }`.
5. **OpenRouter / OpenAI:** `POST https://openrouter.ai/api/v1/chat/completions` or `POST https://api.openai.com/v1/chat/completions` using standard `Bearer` authorization.
6. **Local Ollama:** `POST http://localhost:11434/api/chat` with `{ model, messages, stream: false }` (requires `OLLAMA_ORIGINS="*"` if accessed from `file://`).

### E. Recommended Next Tasks for AI Contributors
If an AI agent is tasked with extending this repository further, prioritize:
1. **`README.md` Generation:** Add a root `README.md` summarizing the files in the repository, quick-start instructions for `file://` usage, and screenshots/feature comparison tables.
2. **Real-Time SSE Streaming:** Upgrade the `fetch()` calls in `openclaudia-power-core-v2.html` to parse `ReadableStream` Server-Sent Events (`stream: true`) so long outputs render token-by-token.
3. **`SKILL.md` File Drag-and-Drop Importer:** Allow users to drag any raw `.md` file from the upstream `openclaudia` GitHub repository directly onto the browser window to automatically parse and register it as a custom skill.
