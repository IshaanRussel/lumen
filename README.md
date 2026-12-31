<p align="center">
  <img src="logo.png" width="150" alt="Lumen logo — an open book whose spine is a beam of light over the sea">
</p>

<h1 align="center">Lumen</h1>

<p align="center"><strong>One HTML file. Every book format. Fully offline.</strong><br>
Your quiet corner for reading — comics, books and PDFs stay on your device. Nothing is uploaded, ever.</p>

<p align="center">
  <a href="#license"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Current release" src="https://img.shields.io/badge/release-v0.2.2-7be8f6.svg">
  <img alt="Single file" src="https://img.shields.io/badge/one%20file-lumen.html-8b93ff.svg">
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-none-success.svg">
  <img alt="Network" src="https://img.shields.io/badge/network-never%20required-9aa3af.svg">
</p>

---

**Lumen** is a comic & book reader that lives in a single, self-contained HTML file. EPUBs, PDFs, MOBI novels, FB2, DOCX, Markdown, plain text and CBZ/CBR comics — open them, read them comfortably, and Lumen never copies, caches or uploads your books anywhere. It reads files **in place** straight from your disk, keeps only your progress and preferences, and works with the network cable unplugged.

No install. No build step. No server. No account. No telemetry. Download `lumen.html`, double-click it, done.

## Table of contents

- [Screenshots](#screenshots)
- [Highlights](#highlights)
- [Supported formats](#supported-formats)
- [Quick start](#quick-start)
- [Feature tour](#feature-tour)
  - [The reader](#the-reader)
  - [Comics & manga](#comics--manga)
  - [PDFs](#pdfs)
  - [Your library, read-in-place](#your-library-read-in-place)
  - [Import from anywhere](#import-from-anywhere)
  - [The ocean home screen](#the-ocean-home-screen)
  - [Themes & typography](#themes--typography)
  - [The offline dictionary](#the-offline-dictionary)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Privacy: what is stored, and where](#privacy-what-is-stored-and-where)
- [Browser support](#browser-support)
- [Android app readiness](#android-app-readiness)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Screenshots

| Home, over the sea | Reading (EPUB, night) | Library, glass over the sea |
| :---: | :---: | :---: |
| <img src="screenshots/home.png" width="372" alt="Lumen home screen at night — an ASCII ocean with waves, fish and moonlight behind glass tiles for Library, Open a file and Import books"> | <img src="screenshots/reader.png" width="372" alt="Lumen reading an EPUB in dark mode with page chrome and a progress slider"> | <img src="screenshots/library.png" width="372" alt="Lumen library shelf with five book cards floating glass-like over the animated ocean"> |

| First-run setup wizard | Mobile (390 px) |
| :---: | :---: |
| <img src="screenshots/first-run.png" width="372" alt="The Lumen first-run wizard, step one: pick a look from the ocean palette bar"> | <img src="screenshots/mobile.png" width="186" alt="Lumen home screen on a phone-sized viewport with stacked glass tiles over the ocean"> |

## Highlights

- **One file, zero dependencies.** The whole app — PDF engine, dictionary, fonts, ocean — is inlined in `lumen.html` (≈ 4.8 MB). No CDNs, no imports, no service worker. Works from `file://`.
- **Reads every common format.** EPUB · PDF · MOBI/AZW/AZW3/PRC · FB2 · DOCX · Markdown · TXT · CBZ/CBR — including comic *volumes* (a folder or ZIP of CBZ chapters treated as one book with a chapter list).
- **Read-in-place storage.** Lumen never copies your books into the browser. It holds a *handle* to the original file and reads it on demand; progress, bookmarks and highlights persist separately. If a file moves or is deleted, your progress is kept and a one-click **Relink** re-attaches it.
- **Real reading ergonomics.** Paged and scroll modes; **Slide / Snap / Natural** page-turn animations (including a spine-hinged 3D flip); two-page spreads and zoom for PDFs; autoscroll; adjustable fonts, sizes, line-height and margins.
- **Selection toolkit.** Highlight any text (per-book, survives reflow and reload), look words up in a **fully offline 82,000-word dictionary**, or copy — in every format, PDFs included.
- **A home screen that breathes.** An ASCII-rendered ocean — waves, fish schools, a whale, turtles, dolphins, gulls — rolls behind the glass tiles. Ten ocean palettes from *Azure Noon* to *Monochrome*, or switch it off entirely.
- **Themes with taste.** Nine reader presets (Kindle, Sepia, Parchment, Sage, Slate, Night, OLED…) where each preset carries its own embedded typeface; override anything manually.
- **Import from anywhere.** Local files & folders, linked directories, Project Gutenberg, Open Library, Unglue.it, or paste a direct book URL.
- **Android-ready.** Hardware back-button handling, safe-area insets, no pull-to-refresh, wake lock — built to wrap into a WebView app as-is.

## Supported formats

| Format | Reading modes | Extras |
| --- | --- | --- |
| **EPUB** | Paged · Scroll | ToC, resume, highlights, dictionary lookups |
| **PDF** | Paged · Strip | Two-page spreads, zoom, selectable text layer, force-dark |
| **MOBI / AZW / AZW3 / PRC** | Paged · Scroll | PalmDOC + KF8-style rendering, images, ToC |
| **FB2** | Paged · Scroll | Titles, notes, images, structure |
| **DOCX** | Paged · Scroll | Word documents as comfortable prose |
| **Markdown / TXT** | Paged · Scroll | CommonMark rendering, code, quotes |
| **CBZ / CBR** | Seamless (default) · Paged · Strip | Lazy rendering, fit modes, volumes with chapters |
| **Comic volumes** | Seamless · Paged · Strip | A folder *or* a ZIP of CBZs becomes one book: chapter arrows, sortable ToC |

## Quick start

1. **Get the file** — download `lumen.html` from this repository (or clone it).
2. **Open it** — double-click, or `File → Open` in any modern browser. That's the install.
3. **First run** — a three-step wizard asks for a look, your default reading modes, and (optionally) the folder your books live in.
4. **Read** — import from files, link a folder, pull a classic from Gutenberg, or just peek at a single file. Everything stays on your machine.

Works from `file://`, from a local web server, or from a hosted page — with zero network requests at runtime.

## Feature tour

### The reader

Every format gets a real reading experience, not a scroll dump:

- **Paged & scroll (flow) modes** for prose; page-turn styles are **Slide** (gentle slide), **Snap** (instant) and **Natural** — a spine-hinged 3D page lift with cast shadow, ~850 ms, honouring `prefers-reduced-motion`.
- **Autoscroll** for hands-free reading (`A`), with adjustable speed.
- **Zoom, font size, line-height and margins**; fonts are rendered exactly — PDF and comic pages are crisp canvases, prose is reflowed text.
- **Progress & resume** per book; the location readout and slider keep you oriented; bookmarks (`B`) and their list (`Shift+B`).
- **Selection popup** — select any text for **Highlight · Look up · Copy**; PDFs have an invisible text layer so this works there too.
- **Highlights tab** (`Shift+H`) lists your quotes with position and date, jumps back to the text, and unhighlighting is one tap. Prose highlights are fuzzy-anchored to their surrounding text, so they survive font and layout changes; PDF highlights are zoom-proof overlays.
- **ToC drawer** with a jump list; comic volumes add a **chapter list with 1→n / n→1 sort**.

### Comics & manga

- **Seamless mode by default** — the webtoon/long-strip reading experience — with **Paged** and **Strip** modes one tap away, per book.
- **Comic volumes**: point Lumen at a *folder of CBZs* or a *ZIP of CBZ chapters* and it becomes a single book with chapters; prev/next arrows hop chapters (visible on mobile too, compact 36 px), and chapters stream out of the archive one at a time in RAM.
- **Peek chip** — opening a file manually shows a small "add to library?" chip that asks for confirmation, offers undo, and can be swiped away in any direction. Bulk imports never show it.

### PDFs

- **Paged mode** with instant page turns and a pre-rendered neighbour cache, or **strip mode** for continuous reading; the two modes map each other's position when you switch.
- **Two-page spread** with a gutter — spreads render per-half, selection and highlights work per half, and the mode survives reload.
- **Zoom** with instant fit plus a debounced crisp re-render; zoomed pages pan.
- **Selectable text** over the canvas — highlight and dictionary lookups included — plus **force-dark** for scanned pages.

### Your library, read-in-place

The library is where Lumen is different by design: **your books are never copied into the browser's storage.**

- Importing a book records its **title, format and source reference** — never the file payload. Reading opens the original file straight from disk via the File System Access API; a linked folder keeps handles in IndexedDB.
- **Progress, bookmarks, highlights and preferences** are the only things persisted (in IndexedDB, on your device).
- A book that was **moved, renamed or deleted** opens a clear modal: *Keep it / Remove from library / Relink*. Relink re-picks the file or folder, rebuilds volume chapters if needed, and drops you back at your saved progress. Browsers without the File System Access API relink for the session via a file picker.
- **Covers are generated in RAM** for the current session; after a reload the styled title tiles stand in until the source is linked again. A cover you pick yourself in Book Info persists — it's your image, not book content.
- "Erase everything" clears library records, folder links and preferences — it's all local, so it's all erasable.

### Import from anywhere

- **From files** — pick one (it opens straight into the reader) or many (they land on the shelf). Drag-and-drop works everywhere.
- **Add a directory** — link your books folder: nothing is copied or cached; every supported book inside (up to 5 levels deep) joins the shelf and is read from disk on demand.
- **Project Gutenberg** — browse 70,000+ free classics from the built-in catalog (this one needs the network, as marked).
- **Paste a book link** — fetch a direct `.epub`/`.pdf`/… URL and open it; hosts that block cross-origin reads fall back to a plain download.
- **Open Library, Unglue.it, Random Book, Articles.sk** — quick links to free catalog sites.

### The ocean home screen

The home screen (and, if you like, the library) floats over **a living ASCII ocean**:

- Waves that respond to what swims through them; fish schools, a whale, a stingray, a turtle, a dolphin pod and gulls going about their day; tap or drag the water to make splashes.
- **Ten palettes** — Azure Noon, Turquoise Reef, Golden Hour, Nordic Mist, Silver Daylight, Moonlit Cyan (default), Abyssal Indigo, Phosphor Teal, Amber Tide, Monochrome — each with its own typeface, exactly like the reader presets.
- **Ocean backdrop On/Off** in settings (a separate **Ocean behind library** toggle); the ocean pauses whenever you enter the reader or the app is hidden, and `prefers-reduced-motion` is respected.
- Everything above the waterline is glass: translucent tinted tiles with backdrop-blur, readable in day and night palettes. Zero network — the sea is drawn on a canvas at ~30 fps by code in the same file.

### Themes & typography

- Nine **reader presets** modelled after popular readers — Kindle, Play Books, Sepia, Parchment, Sage, Slate, Graphite, Night, OLED — each pairing a palette with a typeface: Literata, Lora, EB Garamond, Lexend, Inter (all embedded; JetBrains Mono for code).
- The font picker defaults to **Auto — follow the preset**; picking a font manually pins it, so switching presets never stomps a deliberate choice.
- Custom color overrides stay in the reader — shell surfaces use a **shell palette** tied to the theme preset, so buttons and chips keep contrast no matter what you set the page colors to.

### The offline dictionary

Select a word anywhere — including PDFs — and hit **Look up**:

- **82,298 words and 20,760 phrases** from Princeton WordNet 3.1, embedded in the file (~2.4 MB, LZMA-compressed, decoded on first lookup in under a second by a bundled BSD-licensed decoder).
- Senses with part of speech, definition and usage examples; inflected forms resolve through a light stemmer; multi-word selections fall back to phrase → longest known word.
- Attribution to WordNet's permissive license is noted in the panel.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `←` / `→` | Page back / forward |
| `A` | Autoscroll |
| `M` | Cycle reading mode |
| `F` | Fullscreen |
| `T` | Table of contents |
| `B` | Bookmark · `Shift+B` bookmark list |
| `Shift+H` | Highlights |
| `Esc` | Exit / close panel |
| *select text* | Highlight · Look up · Copy |

## Privacy: what is stored, and where

| Data | Where it lives |
| --- | --- |
| Your book files | **Nowhere.** Read in place from disk on demand; never copied, cached or uploaded |
| Reading progress, bookmarks, highlights | IndexedDB, on your device |
| Preferences (theme, modes, folder links) | IndexedDB, on your device |
| Covers | RAM for the session (your own picked covers persist) |
| Network traffic at runtime | None (the optional Gutenberg catalog is the only online feature, and it's marked) |

## Browser support

- **Chromium-based browsers and Edge** — the full experience, including durable file handles (read-in-place across sessions) and linked folders.
- **Firefox and Safari (incl. iOS)** — everything works, but without the File System Access API books picked via the file input are session-scoped, and relinks/linked folders fall back to a picker. (This is also why the Android packaging path matters — see below.)
- Runs from `file://`, localhost, or any static host.

## Android app readiness

Lumen is being packaged as an Android app; the file is already WebView-ready:

- The **hardware back button** peels off panels one at a time (dictionary → drawer → sheets → reader → exit) instead of exiting.
- **Safe-area insets** for notches and gesture nav; no pull-to-refresh or overscroll glow; no long-press "save image" menu on rendered pages.
- Wake Lock keeps the screen on while you read; `document.title` follows the open book; theme-color and viewport-fit are wired.

## FAQ

**"Does Lumen upload my books anywhere?"** No. There is no backend, no analytics, no account. The app is one HTML file that runs locally; your books are read from disk and never leave the device.

**"So where *are* my books?"** Wherever you keep them — a folder you linked, a file you picked. Lumen stores handles and progress, not content.

**"Why is the file ≈ 4.8 MB for a 'single file' app?"** Because everything is inside it: the PDF engine (pdf.js), a full offline dictionary, six embedded typefaces, and the ocean — all inlined so it works with no network at all.

**"What happens if I move or delete a book?"** Its library entry stays with your progress, and opening it explains the situation with **Keep / Remove / Relink**.

**"Can I use it completely offline?"** Yes — offline is the default. The only online nicety is the optional Project Gutenberg catalog import.

**"Is there a mobile app?"** The UI is mobile-first and the file is Android-WebView-ready; packaging is on the roadmap. Until then, it runs great in any mobile browser.

## Changelog

A condensed history — every release is a single self-contained HTML file.

### v0.2.2 — The ocean home & read-in-place library
- The ASCII ocean becomes the home backdrop: 10 palettes, On/Off + optional sea behind the library, glass tiles, DPR-capped 30 fps canvas.
- **Read-in-place**: no file payloads stored, ever; durable file handles & linked folders; missing-book modal with **Relink**; a v0.2.2 migration strips payloads from older libraries.
- First-run setup wizard (look → modes → books folder).
- Comics open in **Seamless** by default; mobile chapter arrows; ToC sort toggle; peek chip reworked (confirm + undo + swipe-away).

### v0.2.1 — Desktop home, fonts that follow presets, linked folders
- Full-bleed, vertically-centered desktop home (no more side bars or cramped buttons); "other projects" moved to a corner pill.
- Every preset carries its own typeface (EB Garamond & Lexend embedded); font picker gains "Auto — follow the preset".
- **Add a directory**: link a folder of books — scanned, shelved, read from disk on demand, nothing copied.

### v0.2.0 — One-view home, preset bar, book info
- Single home view with tiles; theme preset bar (Kindle→OLED); Book Info sheet; chapter scrubber for volumes; true erase.

### v0.1.9 — Comic volumes & EPUB resume
- Autoscroll pill unblocked; real EPUB resume; comic volumes — a folder or ZIP of CBZs as one book with chapters.

### v0.1.8 — Home & Import pages, history fixes
- Dedicated Home and Import pages; popup/ToC `history.back()` cascade fixed (no more ejection to home); Last-read floating card; shell palette split from reader overrides.

### v0.1.7 — PDF paged-mode rewrite
- Paged-PDF gray pages eliminated structurally (canvas cache architecture); two-page spreads; Slide/Snap/Natural turn modes for PDFs; strip-mode selection restored.

### v0.1.6 — PDF viewer remake, hybrid-APK prep
- Dedicated PDF paged viewer classes; zoom with crisp re-render; selectable PDF text layer; Android WebView groundwork (back button, safe areas, no overscroll).

### v0.1.5 — Highlights, dictionary, offline fonts
- PDF paged mode + zoom + selection; highlights everywhere with a Highlights tab; the offline WordNet dictionary; Literata/Lora/Inter/JetBrains Mono embedded; fully CDN-free.

## Acknowledgments

Lumen stands on generous open-source work, inlined with gratitude:

- **pdf.js** (Apache-2.0) — the PDF engine, embedded with its worker.
- **Princeton WordNet 3.1** — the dictionary data (82,298 words + 20,760 phrases).
- **LZMA decoder** (BSD-licensed) — unpacking the dictionary on first lookup.
- **Literata, Lora, EB Garamond, Lexend, Inter, JetBrains Mono** (SIL Open Font License) — the embedded typefaces.

## License

Released under the **MIT License** — see [LICENSE](LICENSE). You are free to use, study, modify and redistribute Lumen; the bundled components above keep their respective licenses.

<p align="center">
  <img src="logo.png" width="60" alt="Lumen mark">
</p>
<p align="center"><em>Made by Ishaan Russel</em></p>
