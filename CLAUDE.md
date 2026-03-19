# CLAUDE.md

## Project Overview

This is a static personal website — a birth announcement and introduction page for Alistair Rong (阿哩 / 戎泩林), born 1 September 2025 in Sydney, Australia. The site is bilingual (English and Chinese).

**Author**: Chenxuan Rong (maker@rongchenxuan.com)

---

## Repository Structure

```
ali-rong/
├── index.html   # The entire website (single HTML file, ~111 lines)
├── snake.png    # Favicon (64×64 PNG, used as <link rel="icon">)
└── CLAUDE.md    # This file
```

There is no build system, package manager, or test framework. The project is pure static HTML.

---

## Technology Stack

- **Language**: HTML5 with embedded CSS (no JavaScript)
- **Fonts**: Google Fonts (loaded via `<link>` tags)
  - `Caveat` — cursive English text body
  - `Long Cang` — cursive Chinese text body
  - `LXGW WenKai Mono TC` — monospace Chinese name display
  - `Noto Sans` — fallback
- **Dependencies**: None (no npm, no build tools)

---

## Development Workflow

Since there is no build process, development is straightforward:

1. Edit `index.html` directly.
2. Open `index.html` in a browser to preview changes.
3. Commit and push when satisfied.

There are no linting, formatting, or test commands to run.

---

## Code Conventions

### HTML Structure

- All CSS lives in a `<style>` block in `<head>` — no external stylesheets.
- No JavaScript is used anywhere.
- Layout is text-centered (`text-align: center`) with consistent margins.
- The page has two parallel content sections: English and Chinese.

### CSS Class Naming

| Class            | Purpose                                        |
|------------------|------------------------------------------------|
| `.chinese-body`  | Chinese-language body text (uses Long Cang)    |
| `.chinese-name`  | Chinese proper names (bold, LXGW WenKai Mono)  |
| `.english-name`  | English proper names (bold, Caveat)            |

### Link Styling

Links follow a three-state color convention:
- `:link` — blue, no underline
- `:hover` — green, underline
- `:active` — yellow, underline

### Bilingual Content

Content is presented in parallel English and Chinese sections. Both sections should be kept in sync when content changes. Chinese names use the `.chinese-name` class; English names use `.english-name`.

---

## Git Workflow

- Default branch: `main`
- Development branch convention: `claude/<description>-<id>`
- Commit messages have been short and descriptive (e.g., `init`, `styling`, `naming`, `update`)

To push changes:

```bash
git push -u origin <branch-name>
```

---

## Deployment

The site is a single static HTML file and can be deployed to any static hosting provider (GitHub Pages, Netlify, Vercel, etc.) without any build step. Just serve `index.html` from the repository root.
