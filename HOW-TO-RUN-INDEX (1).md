---

# FILE 5 → `FILENAME-MAP.md` + rename script

The 11 space/paren filenames are the reason nothing links to them. `git mv` them:

```bash
#!/usr/bin/env bash
set -euo pipefail
git mv "index (1).html"          "index-legacy-1.html"
git mv "index (2).html"          "index-legacy-2.html"
git mv "index-v2 (1).html"       "index-v2-legacy.html"
git mv "openclaudia-claude (1).html"   "openclaudia-claude-v1.html"
git mv "openclaudia-claude (2).html"   "openclaudia-claude-v1b.html"
git mv "openclaudia-gemini (1).html"   "openclaudia-gemini-v1.html"
git mv "openclaudia-gemini (2).html"   "openclaudia-gemini-v1b.html"
git mv "openclaudia-grok (1).html"     "openclaudia-grok-v1.html"
git mv "openclaudia-grok (2).html"     "openclaudia-grok-v1b.html"
git mv "openclaudia-venice (1).html"   "openclaudia-venice-v1.html"
git mv "openclaudia-venice (2).html"   "openclaudia-venice-v1b.html"
echo "Renamed. Now update any links."