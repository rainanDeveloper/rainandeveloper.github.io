# sync-translations

Sync all locale versions of the personal page with the main `index.html`.

## What this command does

The source of truth is `index.html` at the project root. There are three translated versions:
- `en/index.html` — English
- `pt/index.html` — Portuguese (pt-BR)
- `es/index.html` — Spanish

When content in the root `index.html` changes (new project added, bio updated, stats changed, etc.) run this command to propagate those changes to all three locale files with correct translations.

## Steps

1. Read `index.html` to understand the current full content and structure.

2. Read all three locale files: `en/index.html`, `pt/index.html`, `es/index.html`.

3. Compare the root file against each locale file and identify what changed or was added. Focus on visible user-facing content:
   - Hero section: greeting, name, title, bio paragraph, badge labels, meta items
   - About section: heading, body paragraphs, stat card numbers and labels
   - Skills section: heading, skill group titles, individual skill tags
   - Projects section: heading, project names, project description paragraphs, language labels
   - Contact section: heading, body paragraph, CTA button text
   - Footer text
   - `<meta name="description">` content
   - `<html lang>` attribute (keep language-specific: `en`, `pt-BR`, `es`)

4. Structural/non-translatable elements that must stay identical across all files (do NOT translate these):
   - All SVG markup
   - CSS class names and HTML attributes
   - `href` URLs and `src` URLs
   - `<link rel="stylesheet" href="../style.css" />` (locale files use `../style.css`, root uses `style.css`)
   - Tech names used as skill tags: Node.js, NestJS, Go, TypeScript, React, Docker, Git, Linux, Arch Linux, GitHub, PostgreSQL, MySQL, SQLite, WebSockets, REST APIs, GLSL, Systemd, OCR, Nostr, Bitcoin/Bech32, AI Agents, C, C#, HTML/CSS, JavaScript ES6+, Next.js
   - Project repo names (e.g. `content-creator-agent`, `agora-market`)
   - Programming language labels next to lang-dot spans (Go, TypeScript, C, HTML)
   - The `rainan.dev` nav logo
   - Section anchor IDs: `#about`, `#skills`, `#projects`, `#contact`
   - Social handle text: `@rainanDeveloper`, `rainanmjesus`, `@rainanmjesus`
   - The year `2026` in the footer

5. Apply updates to each locale file:
   - `en/index.html`: apply any new/changed English content directly (it mirrors the root, just referencing `../style.css`)
   - `pt/index.html`: translate new/changed content into Brazilian Portuguese; preserve all existing correct translations that haven't changed
   - `es/index.html`: translate new/changed content into Spanish; preserve all existing correct translations that haven't changed

6. After all edits are done, report a summary:
   - List each file updated and what changed in it
   - If all locale files were already in sync with the root, say so explicitly — no edits needed
