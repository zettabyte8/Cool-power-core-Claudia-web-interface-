# Contributing & AI Agent Guidelines

Thank you for contributing to **Cool-power-core-Claudia-web-interface-**! Because this project is designed around **zero-install portability**, all contributions must preserve the single-file browser architecture.

---

## Architectural Invariants (Must Follow)

1. **Zero Build Step:** Never introduce `package.json`, Webpack, Vite, React build pipelines, or external `node_modules`. Every `.html` file must work when opened directly via `file://` or static hosting (GitHub Pages).
2. **Self-Contained Assets:** All CSS (`<style>`) and JavaScript (`<script>`) must remain inline inside each `.html` file. Avoid external CDN links that could break offline usage or trigger strict CSP errors.
3. **Browser-Safe API Calls:**
   * Anthropic requests must include `'anthropic-dangerous-direct-browser-access': 'true'`.
   * Local Ollama requests target `http://localhost:11434/api/chat` (users must enable `OLLAMA_ORIGINS="*"` if running from `file://`).
4. **Isolated `localStorage` Keys:** Use distinct key prefixes per edition (e.g., `oc_pc2_`, `oc_gemini_`, `oc_venice_`, `oc_claude_`, `oc_grok_`) so settings and API keys never collide across tabs.

---

## How to Add a New Marketing Skill

Locate the `DEFAULT_SKILLS` array inside the `<script>` tag of any HTML file and append an object matching this schema:

```javascript
{
  id: "unique-kebab-id",
  cat: "SEO | Content | Social | Ads | Email | Strategy",
  name: "Emoji + Short Title",
  desc: "One-line summary shown in the sidebar",
  prompt: "Detailed system instruction defining role, structure, and output format."
}
```

---

## Pull Request Checklist

* [ ] Tested opening the modified `.html` file directly in a browser (`file://` protocol) with zero console errors.
* [ ] Verified Dark/Light theme contrast (if theme toggle is present).
* [ ] Verified Markdown export and clipboard copy work cleanly.
* [ ] Updated `README-and-Agent-Guide.md` if new files or storage keys were added.
