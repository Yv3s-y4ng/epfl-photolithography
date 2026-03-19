# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static documentation project — a bilingual (English/Chinese) knowledge base of EPFL CMi photolithography documentation. There is no build system, package manager, or test suite. All content is self-contained HTML + CSS + vanilla JavaScript with zero external dependencies.

## Key Files

- `index.html` — **Current primary deliverable**. 9-chapter bilingual HTML with images, sidebar navigation, and i18n switching. Open directly in a browser.
- `images/` — 43 scraped images (38 JPG + 5 PNG, 1.9 MB total). Referenced via relative paths `images/{filename}` from the HTML files.
- `pages_data/` — Raw scraped JSON data from 9 EPFL CMi pages. Each file contains `{title, url, images[], content}`.
- `pages_manifest.json` — Canonical list of all 9 source page URLs and titles.

## Architecture

### i18n Implementation

Language switching uses two parallel content divs (`#content-en` and `#content-zh`) toggled via CSS `display:none`/`block` through the `switchLanguage()` JS function. The `.content.active` class controls visibility. Both language versions contain identical image references with localized `alt` text.

### HTML Structure Pattern

```
.wrapper (flex)
├── .sidebar (sticky left nav, 280px)
│   └── nav links with onclick → navigateTo()
└── .main-content (scrollable)
    ├── header (title + lang-toggle buttons)
    ├── #content-en.content.active
    │   └── .chapter#ch1..ch9 (each has h2, paragraphs, images)
    └── #content-zh.content
        └── .chapter#ch1-zh..ch9-zh (mirrored structure)
```

### Image References

All images use relative paths: `<img src="images/{filename}" loading="lazy">`. The same images appear in both English and Chinese sections. Images are also mirrored on GitHub at `https://raw.githubusercontent.com/Yv3s-y4ng/photolithography-images/main/images/{filename}`.

### External Integrations

- **GitHub CDN**: Repository `Yv3s-y4ng/photolithography-images` hosts all images for Notion embedding.
- **Notion page**: `https://www.notion.so/3286ea04998681828459e84ccedbc6e8` (private, uses GitHub raw URLs for images since Notion API doesn't accept local file uploads).

## Working with This Project

To preview: `open index.html` in any browser. No server needed.

To re-scrape content: Use Chrome DevTools MCP to navigate EPFL CMi pages listed in `pages_manifest.json`, expand collapsed sections (toggle `aria-expanded`), and extract `.entry-content` text + `<img>` tags.

When editing HTML: both `#content-en` and `#content-zh` sections must be updated in parallel to keep languages in sync.
