# OpenClaudia Web Studio — Prompt History & Multi-Agent Architecture Guide

## 1. Purpose of This Document
This Markdown file serves two functions:
1. **Complete Session Prompt History:** A chronological log of the user's requests and design evolution leading to the standalone **OpenClaudia Web Studio (Power Core Edition)**.
2. **Technical & Architectural Handoff for Other AI Agents:** Comprehensive documentation of the system prompts (`SKILL.md` equivalents), client-side state schemas, API adapter contracts, and extension hooks so any downstream AI coding agent or multi-agent orchestrator can inspect, modify, or integrate with this application without reverse-engineering the HTML source.

---

## 2. Chronological Session Prompt History

### Turn 1 — Initial Discovery
* **User Prompt:** `"free version of openClaudia ai simple web interface"`
* **Intent:** Identify free ways to access OpenClaudia (an open-source CLI marketing skill toolkit built for Claude Code) through a simple browser interface rather than a terminal.
* **Key Resolution:** Clarified that OpenClaudia's skills are portable Markdown instructions (`SKILL.md`) that can be executed via free-tier LLM APIs (Google Gemini, OpenRouter) inside browser UIs.

### Turn 2 — Zero-Install Prototype Request
* **User Prompt:** `"Can you generate for cool power core a web-based interface for openClaudia for me so I can try it out without having to install or learn anything new"`
* **Intent:** Build a zero-dependency, single-file HTML/CSS/JS web interface (`openclaudia.html`) that runs directly when double-clicked in any modern browser.
* **Key Resolution:** Delivered a self-contained single-file web studio featuring a dark UI, 5 core marketing skills, `localStorage` API key persistence, and direct browser `fetch()` adapters for Google Gemini, OpenRouter, and OpenAI.

### Turn 3 — Feature-Maximalist Upgrade
* **User Prompt:** `"Update HTML with all / Add as many features as feasible / Generate for download"`
* **Intent:** Expand the prototype into a comprehensive browser workstation (`openclaudia-studio.html`) with an expanded skill library, persistent brand context, custom skill authoring, Markdown rendering, and export tools.

### Turn 4 — Full Power Core Release & Agent Handoff
* **User Prompt:** `"Update HTML with all / Generate for download / Generate .md with prompt history and detailed explanation for other ai agents"`
* **Intent:** Produce the upgraded single-file web application (`openclaudia-power-core.html`) incorporating **multi-step skill chaining**, **JSON workspace restore/import**, **18 specialized marketing skills**, **Anthropic & local Ollama support**, and this structured `.md` handoff specification.

---

## 3. Architecture Overview for AI Agents

### 3.1 Single-File Constraint & Runtime Environment
* **File:** `openclaudia-power-core.html`
* **Dependencies:** **Zero external CDNs, scripts, or stylesheets.** All CSS, SVG/Emoji iconography, Markdown parsing, state persistence, and LLM provider fetch adapters are encapsulated inside one UTF-8 HTML file.
* **Execution Context:** Designed to run via `file://` protocol or static HTTP hosting with client-side `fetch()`.

### 3.2 Client-Side State Schema (`localStorage`)
AI agents modifying or extending persistence must preserve these keys:

| Key | Type | Description |
| :--- | :--- | :--- |
| `oc_skills_v2` | `JSON Array<Skill>` | Active catalog of built-in and user-created skills. |
| `oc_brand_v2` | `JSON Object` | Persistent brand profile (`{ name, audience, tone, offer }`) injected into every system prompt. |
| `oc_history_v2` | `JSON Array<HistoryItem>` | Rolling buffer (max 40 items) of executed runs (`{ id, time, skill, prompt, output }`). |
| `oc_provider` | `String` | Selected LLM backend (`gemini`, `openrouter`, `openai`, `anthropic`, `ollama`). |
| `oc_key_<provider>` | `String` | Per-provider API key stored locally in the user's browser. |
| `oc_model_<provider>` | `String` | Per-provider custom model identifier override. |
| `oc_theme` | `String` | UI color theme (`dark` or `light`). |

### 3.3 Skill Object Data Structure
Each skill in `DEFAULT_SKILLS` and `oc_skills_v2` conforms to:
```json
{
  "id": "seo-audit",
  "cat": "SEO",
  "name": "🔍 SEO Content Audit",
  "desc": "Keyword gaps, headings, meta tags & schema",
  "prompt": "System prompt instructions..."
}
```

### 3.4 Prompt Assembly & Skill-Chaining Pipeline
When `runSkill()` executes, the runtime constructs two payloads:
1. **System Instruction (`systemPrompt`):**
   * Base `activeSkill.prompt`
   * Appends `[BRAND PROFILE CONTEXT]` block if any Brand Profile field (`brandName`, `brandAudience`, `brandTone`, `brandOffer`) is populated.
2. **User Message (`finalUserPrompt`):**
   * If **Skill Chaining** (`chainedContext`) is active, prepends `[PREVIOUS SKILL OUTPUT CONTEXT]` followed by `[NEW TASK INSTRUCTIONS]`.
   * Otherwise, passes raw `userInput`.

### 3.5 Multi-Provider API Adapter Matrix

| Provider ID | Endpoint | Auth Header / Mechanism | Default Model |
| :--- | :--- | :--- | :--- |
| `gemini` | `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={apiKey}` | Query Parameter (`key`) | `gemini-2.5-flash` |
| `openrouter` | `https://openrouter.ai/api/v1/chat/completions` | `Authorization: Bearer {apiKey}` | `openrouter/free` |
| `openai` | `https://api.openai.com/v1/chat/completions` | `Authorization: Bearer {apiKey}` | `gpt-4o-mini` |
| `anthropic` | `https://api.anthropic.com/v1/messages` | `x-api-key` + `anthropic-dangerous-direct-browser-access: true` | `claude-3-5-sonnet-latest` |
| `ollama` | `http://localhost:11434/v1/chat/completions` | None (Localhost) | `llama3.2` |

---

## 4. Complete Catalog of Built-In System Prompts (`DEFAULT_SKILLS`)

AI agents can reuse or synchronize these exact prompts across external agent frameworks (e.g., Claude Code, LangGraph, CrewAI, AutoGen, or OpenClaw):

1. **`seo-audit` (SEO — 🔍 SEO Content Audit):** Generates Primary & Long-Tail Keyword Table, Title Tag (<=60 chars), Meta Description (<=155 chars), H1-H3 outline, and internal linking recommendations.
2. **`programmatic-seo` (SEO — 🗂️ Programmatic SEO Matrix):** Builds a 3x3 head-term + modifier matrix, dynamic URL slug pattern, template blocks, and thin-content mitigation rules.
3. **`competitor-gap` (SEO — 🕵️ Competitor Content Gap):** Identifies underserved high-intent topics, link-bait data/tool angles, and a 5-article pillar-and-cluster battle plan.
4. **`blog-writer` (Content — ✍️ Viral Pillar Blog Post):** Produces a long-form skimmable article with a pattern-interrupt hook, H2/H3 structure, examples, summary table, and CTA.
5. **`case-study` (Content — 🏆 Customer Case Study):** Formats notes into a quantified headline, metrics box, Challenge -> Solution -> Results narrative, and pull-quote testimonial.
6. **`lead-magnet` (Content — 🧲 Irresistible Lead Magnet):** Generates a complete checklist/framework/swipe-file lead magnet with opt-in copy and quick-win steps.
7. **`social-calendar` (Social — 📅 7-Day Social Calendar):** Outputs a 7-day multi-platform Markdown schedule plus full copy for LinkedIn, X, and Instagram/Reels.
8. **`viral-threads` (Social — 🧵 X / LinkedIn Viral Thread):** Creates 5 scroll-stopping hooks, a 7-part X thread, and a matching LinkedIn authority post.
9. **`youtube-script` (Social — 🎬 YouTube / Short-Form Script):** Delivers 3 Thumbnail/Title pairs, a 30-second retention hook, chaptered body with `[Visual/B-Roll Cues]`, and end-screen CTA.
10. **`ad-copy` (Ads — 🎯 High-Converting Ad Pack):** Produces 3 direct-response ad variations (Pain-Agitate-Solve, Benefit-Driven, Curiosity/Social Proof) with creative briefs.
11. **`landing-page` (Ads — 🚀 High-CRO Landing Page):** Generates complete wireframe copy (Hero, Problem vs. Solution table, 3 Feature-to-Benefit blocks, FAQ, and risk-reversal CTA).
12. **`retargeting-ads` (Ads — 🔁 Retargeting Ad Funnel):** Creates a 3-stage warm-visitor retargeting sequence (Days 1-3, Days 4-7, Days 8-14).
13. **`welcome-sequence` (Email — ✉️ 5-Day Welcome Sequence):** Writes a 5-email onboarding and conversion sequence with subject lines, preview text, and CTAs.
14. **`cold-outreach` (Email — 🤝 B2B Cold Email Sequence):** Builds a 3-touch outbound B2B sequence under 100 words per email.
15. **`launch-email` (Email — 🔥 Product Launch Blast):** Generates a 3-email promotional launch arc (Cart Open, Deep-Dive + FAQ, 4-Hour Last Call).
16. **`gtm-strategy` (Strategy — 🧭 Go-To-Market Plan):** Outlines ICP, positioning statement, top 3 acquisition channels, offer packaging, and a 30-day weekly checklist.
17. **`brand-voice` (Strategy — 🎭 Brand Voice & Messaging):** Produces 5 taglines, 15s/30s elevator pitches, 3 messaging pillars, and a Do/Don't voice table.
18. **`pricing-page` (Strategy — 💎 Pricing Tier Architecture):** Designs a 3-tier Good-Better-Best pricing matrix with behavioral anchoring and objection-handling FAQs.

---

## 5. Extension Guidelines for Downstream AI Agents
If another AI agent is tasked with upgrading `openclaudia-power-core.html`:
* **Maintain Single-File Portability:** Do not introduce build steps (`npm`, `webpack`, `vite`) or external CDN dependencies unless explicitly requested by the user.
* **Streaming Responses:** Current adapters await full JSON responses. Upgrading `runSkill()` to parse Server-Sent Events (`text/event-stream`) will enable real-time token streaming while keeping the same `setOutput()` renderer.
* **Automated Multi-Agent Pipelines:** Agents can extend `chainOutputToInput()` into an automated batch runner by iterating over an array of skill IDs (`["seo-audit", "blog-writer", "social-calendar"]`) and passing `rawMarkdownText` sequentially between calls.
