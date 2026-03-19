# GitHub Pages Deployment Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Fix 6 missing images, then deploy the bilingual photolithography guide to GitHub Pages.

**Architecture:** Download missing images from EPFL (2024/08 upload path), verify all 30 image refs resolve, init git repo, push to GitHub, enable Pages.

**Tech Stack:** curl, git, gh CLI

---

### Task 1: Download 6 Missing Images

**Files:**
- Create: `images/Wafer_3mmEdge-1024x996.jpg`
- Create: `images/AlignmentMarks_MaskSimple.jpg`
- Create: `images/Vernier_1-1024x430.jpg`
- Create: `images/Vernier_2-1024x425.jpg`
- Create: `images/Mask_Fabrication.jpg`
- Create: `images/Layout_Boolean-1024x747.jpg`

**Step 1: Scrape real image URLs from EPFL layout-design page**

Use Chrome DevTools MCP to navigate to `https://www.epfl.ch/research/facilities/cmi/process/photolithography/layout-design/` and extract all `<img>` src URLs containing these 6 filenames.

Known pattern: images are under `wp-content/uploads/2024/08/` (not `2019/03/`).

**Step 2: Download each image with curl**

```bash
cd /Users/rei/yves/epfl/images
curl -sL -o <filename> <real_url>
```

**Step 3: Verify downloads are real images (not 404 HTML)**

```bash
file images/*.jpg images/*.png | grep -v "image"
```

Expected: no output (all files are valid images).

**Step 4: Verify all 30 HTML image refs now resolve**

Open `complete_photolithography_bilingual.html` in Chrome, run JS to check `naturalWidth > 0` for all `<img>` tags.

Expected: 88/88 loaded (30 unique files x EN/ZH sections).

---

### Task 2: Clean Up Repo for Deployment

**Step 1: Remove non-essential files**

- `images/UPLOAD_GUIDE.md` — no longer needed (was for Notion manual upload)
- `BUILD_REPORT.txt` — build artifact
- `preview_full.png` — screenshot artifact
- `pages_data/SCRAPING_REPORT.txt`, `SCRAPING_SUMMARY.txt`, `FINAL_REPORT.txt` — build artifacts
- `.cdp-tools/` — local dev config

**Step 2: Decide what to keep**

Keep:
- `complete_photolithography_bilingual.html` (rename to `index.html` for Pages)
- `images/` (all 30+ image files)
- `pages_data/` (raw JSON data, useful as reference)
- `pages_manifest.json`
- `README.md`
- `CLAUDE.md`

---

### Task 3: Rename HTML to index.html

**Files:**
- Rename: `complete_photolithography_bilingual.html` -> `index.html`

```bash
mv complete_photolithography_bilingual.html index.html
```

Update `CLAUDE.md` and `README.md` references accordingly.

---

### Task 4: Init Git Repo and Push

**Step 1: Init and first commit**

```bash
cd /Users/rei/yves/epfl
git init
git add index.html images/ pages_data/ pages_manifest.json README.md CLAUDE.md
git commit -m "feat: complete bilingual photolithography guide with 30 images"
```

**Step 2: Create GitHub repo and push**

```bash
gh repo create epfl-photolithography --public --source=. --push
```

**Step 3: Verify push**

```bash
git log --oneline
gh repo view --web
```

---

### Task 5: Enable GitHub Pages

**Step 1: Enable Pages from main branch**

```bash
gh api repos/{owner}/epfl-photolithography/pages -X POST -f source.branch=main -f source.path=/
```

**Step 2: Verify deployment**

```bash
gh api repos/{owner}/epfl-photolithography/pages --jq '.html_url'
```

Open the URL in browser and verify both EN/ZH versions with all images load correctly.

---

## Execution Order

1 -> 2 -> 3 -> 4 -> 5 (strictly sequential, each depends on previous)
