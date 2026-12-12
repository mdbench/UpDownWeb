# UpDownWeb

A self-contained, single-file, offline-first Markdown editor, live previewer, syntax checker, readability auditor, and local/cloud document workspace.

---

![UpDownWeb](https://raw.githubusercontent.com/mdbench/UpDownWeb/master/demo.png)

---

## Overview

UpDownWeb runs locally in the browser with no external scripts or CDNs required for Markdown rendering, syntax checking, or readability scoring. Documents and pending cloud uploads are stored in browser **IndexedDB** (`UpDownWebDB`), while theme settings, AI generator settings, and cloud connection profiles are saved in **`localStorage`**.

## Key Features

### 1. Local Markdown Rendering & Preview
- **Built-In Markdown Renderer:** Renders ATX headings (`#`–`######`), setext headings (`===` / `---`), fenced code blocks (`` ``` `` / ``~~~``), pipe tables with column alignment, blockquotes, task lists (`- [ ]` / `- [x]`), flat ordered and unordered lists, inline code, bold, italic, strikethrough, inline links, images, ``<https://...>` autolinks, and horizontal rules.
- **Preview Tab:** Renders your formatted Markdown in a dedicated scrollable preview pane, pre-seeded with a *Welcome to UpDownWeb* guide on first launch.

### 2. Editor, Line Highlights & Syntax Checker
- **Editor Workspace:** Displays the active document title, live `Ln, Col` cursor position, active cloud save destination, line numbers, active-line highlighting, and issue-line highlighting.
- **Live Syntax Checker:** Flags common Markdown formatting mistakes as you type and displays clickable issue chips that jump directly to the affected line with diagnostic tooltips:
  - `MD018`: Missing space after heading `#`
  - `MD001`: Skipped heading levels (e.g., `H1` → `H3`)
  - `MD004`: Missing space after unordered list marker (`-`, `*`, `+`)
  - `MD042`: Empty link URL `(...)`
  - `MD010`: Leading tab indentation
  - `MD037`: Unclosed bold (`**`) markers
  - `MD038`: Unclosed strikethrough (`~~`) markers
  - `MD040`: Unclosed fenced code blocks (`` ``` ``)
- **One-Click Auto-Fix:** Automatically repairs supported syntax issues via **Fix Syntax** in the main editor or **Auto-Fix Syntax** in the split view.

### 3. Fullscreen Realtime Split Viewer & Medium Audit
- **Synchronized Split View:** Opens a fullscreen side-by-side Markdown editor and live rendered preview synchronized by cursor line and scroll position.
- **Medium Suitability & Readability Audit:** Evaluates your draft in real time across:
  - **Overall Medium Fitness Score (0–100)** with word and line counts.
  - **Medium Scores:** *README / Open Source*, *Technical / API Spec*, *Article / Blog Post*, and *User Guide / Docs*.
  - **Readability Metrics:** *Flesch Reading Ease*, *Flesch-Kincaid Grade*, *Gunning Fog Index*, and *SMOG Readability Grade*.
  - **Audit Notes:** Flags missing top-level headings, sparse subheadings, missing code fences, or unresolved syntax warnings.

### 4. File Manager, Tags & JSON Backup
- **IndexedDB Document Library:** Create, edit, preview, download (`.md`), and delete documents stored locally in the browser.
- **Search, Tagging, Sorting & Layouts:** Search by title, tag, or content; filter by tag (`+ Tag` to add or edit tags); sort by *Date Modified* (newest/oldest), *Alphabetical* (A→Z / Z→A), or *Date Created* (newest); and toggle between **Grid** and **List** views.
- **Single-File Import & JSON Backup:** Import `.md`, `.txt`, or `.markdown` files into your library, or export and restore full backups via `updownweb_files.json`.

### 5. AI README Generator (`Free AI` & `AI Subscription`)
- **Free AI Mode:** Generates a structured `README.md` draft locally from a project prompt with no API key required.
- **AI Subscription Mode:** Connects to a configurable Chat Completions endpoint URL, model name (default `gpt-4o-mini`), and Bearer API key to generate a `README.md` from your prompt and load it directly into the editor tagged with `readme` and `ai`.

### 6. Cloud Targets & Offline Sync Queue
- **Save Destinations:** Save to **Local Only (IndexedDB)**, **Google Drive** (account email, optional OAuth access token for Google Drive v3 multipart upload, and target folder ID), or **Dropbox** (account email, optional access token for `/2/files/upload`, and target folder path).
- **Offline Queue & Reconnect Sync:** Tracks online/offline state via the header status badge, queues cloud uploads in IndexedDB while offline, and automatically uploads queued files on reconnect (or manually via **Sync Queue Now**).

## Getting Started

1. Open `UpDownWeb_3.html` directly in any modern web browser.
2. Write or paste Markdown in the **Editor** tab, inspect formatting and readability in **Preview** or **Realtime Split**, and click **Save** to store your file in IndexedDB (and sync or queue to your selected cloud destination).
3. Use **Settings** to toggle **Dark Mode**, generate a `README.md` with **Free AI** or **AI Subscription**, export/import `updownweb_files.json`, or configure **Google Drive** and **Dropbox** sync.

## Storage & Privacy Notes

- **Local Persistence:** Documents and queued cloud uploads live in browser IndexedDB (`UpDownWebDB`). Export a backup via **Export All Files (.json)** before clearing browser site data.
- **Browser Storage Credentials:** AI subscription settings (`updown_ai_cfg`) and cloud integration configs (`updown_cloud_cfg`, including any entered tokens or API keys) are stored in `localStorage` for the current origin.

## Due-Outs
- Expand UI customizability and theme controls

## Want to contribute?
Send a pull request.