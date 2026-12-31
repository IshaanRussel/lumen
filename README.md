<p align="center">
  <img src="logo.png" width="150" alt="Lumen logo — an open book whose spine is a beam of light over the sea">
</p>

<h1 align="center">Lumen</h1>

<p align="center"><strong>One HTML file. Every book format. Fully offline.</strong><br>
Your quiet corner for reading — comics, books and PDFs stay on your device. Nothing is uploaded, ever.</p>

<p align="center">
  <a href="#license"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Current release" src="https://img.shields.io/badge/release-v0.2.7-7be8f6.svg">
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
  - [Settings, on its own page](#settings-on-its-own-page)
  - [Themes & typography](#themes--typography)
  - [The offline dictionary](#the-offline-dictionary)
- [Under the hood: the biome architecture](#under-the-hood-the-biome-architecture)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Privacy: what is stored, and where](#privacy-what-is-stored-and-where)
- [Browser support](#browser-support)
- [Android app readiness](#android-app-readiness)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Screenshots

*Captured live from `lumen.html` v0.2.7 — the sea, the shelf, the reader and the settings page, exactly as the single file renders them.*

| Home (Moonlit Cyan — a whale shark crosses) | Home (Azure Noon — dolphins arc) | Library over the sea |
| :---: | :---: | :---: |
| <img src="screenshots/home-night.png" width="372" alt="Lumen home screen at night over a moonlit ASCII ocean — a whale shark's pale checkerboard bulk crosses the waves behind glass tiles"> | <img src="screenshots/home-day.png" width="372" alt="Lumen home screen in the Azure Noon day palette, dolphins mid-leap over a bright ASCII sea"> | <img src="screenshots/library.png" width="372" alt="Lumen library shelf — book cards float glass-like over the animated ocean"> |

| Reading an EPUB over the sea | Comics, paged | Settings, its own page |
| :---: | :---: | :---: |
| <img src="screenshots/reader-text.png" width="372" alt="Lumen reading an EPUB in paged mode, the dimmed ocean running behind the page"> | <img src="screenshots/reader-comic.png" width="372" alt="Lumen reading a CBZ comic in paged mode over the sea"> | <img src="screenshots/settings.png" width="372" alt="Lumen settings page — a section rail on the left (Appearance, Reading, Library & storage, Danger zone) with glass cards on the right, over the animated ocean"> |

| Import page | First-run wizard | Mobile (390 px) |
| :---: | :---: | :---: |
| <img src="screenshots/import.png" width="372" alt="Lumen import page — cards for files, comic volumes, directories, Gutenberg and free catalog links, over the sea"> | <img src="screenshots/first-run.png" width="372" alt="The Lumen first-run wizard, step one: pick a look from the ocean palette bar"> | <img src="screenshots/mobile.png" width="186" alt="Lumen home screen on a phone-sized viewport with stacked glass tiles over the ocean"> |

## Highlights

- **One file, zero dependencies.** The whole app — PDF engine, dictionary, fonts, ocean — is inlined in `lumen.html` (≈ 5.2 MB). No CDNs, no imports, no service worker. Works from `file://`.
- **Reads every common format.** EPUB · PDF · MOBI/AZW/AZW3/PRC · FB2 · DOCX · Markdown · TXT · CBZ/CBR — including comic *volumes* (a folder or ZIP of CBZ chapters treated as one book with a chapter list).
- **Read-in-place storage.** Lumen never copies your books into the browser. It holds a *handle* to the original file and reads it on demand; progress, bookmarks and highlights persist separately. If a file moves or is deleted, your progress is kept and a one-click **Relink** re-attaches it.
- **Real reading ergonomics.** Paged and scroll modes; **Natural** page turns by default — the paper-feel lift that stays Natural even under rapid fire — with **Slide** and **Snap** alongside; two-page spreads and zoom for PDFs; autoscroll; adjustable fonts, sizes, line-height and margins.
- **Selection toolkit.** Highlight any text (per-book, survives reflow and reload), look words up in a **fully offline 82,000-word dictionary**, or copy — in every format, PDFs included.
- **A home screen that breathes.** An ASCII-rendered ocean — 62 species from two oceans, always at maximum activity — rolls behind the glass tiles. Ten palettes from *Azure Noon* to *Monochrome*, or switch the sea off entirely.
- **Settings on its own page** — glass section cards floating over the same sea, one back-button away from wherever you were.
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

- **Paged & scroll (flow) modes** for prose; page-turn styles are **Natural** (default — a page-lift with perspective settle), **Slide** (the page pushes out laterally while the next slides in — a buttery viewport-compositor animation, v0.2.7) and **Snap** (instant). Rapid paging never degrades: an in-flight turn is superseded cleanly and *every press still advances exactly one page*. Comics and PDFs share the same three turns — their spine-hinged 3D flip runs ~850 ms with a cast shadow, honouring `prefers-reduced-motion`. The default for new books is a setting on the Settings page.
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

### Your library, read-in-place (with a warm cache)

The library is where Lumen is different by design: **your books never leave your device.**

- Importing a book records its **title, format and source reference**. Where the browser offers durable access (Chromium's File System Access API, linked folders), reading opens the original file straight from disk on demand.
- **The warm read cache (v0.2.4):** books added without a durable handle — dropped, picked via the classic input, fetched, or saved from a peek — have their bytes kept **locally in IndexedDB**, so every book opens every time, reload after reload (that's the fix for the v0.2.2 "missing book" trap). Nothing is ever uploaded; Library → Settings shows the cache size and clears it in one tap. Relinking via a durable picker frees the cached copy; removing a book deletes its copy with it.
- **Progress, bookmarks, highlights and preferences** persist (in IndexedDB, on your device).
- A book that was **moved, renamed or deleted** opens a clear modal: *Keep it / Remove from library / Relink*. Relink re-picks the file or folder, rebuilds volume chapters if needed, and drops you back at your saved progress — and since v0.2.4, relinking actually sticks.
- **Covers** are generated at add time and kept in the warm cache, so the shelf keeps its covers across reloads (a cover you pick yourself in Book Info persists too — it's your image, not book content).
- "Erase everything" clears library records, folder links, the read cache and preferences — it's all local, so it's all erasable.

### Import from anywhere

- **From files** — pick one (it opens straight into the reader) or many (they land on the shelf). Drag-and-drop works everywhere.
- **Add a directory** — link your books folder: nothing is copied or cached; every supported book inside (up to 5 levels deep) joins the shelf and is read from disk on demand.
- **Project Gutenberg** — browse 70,000+ free classics from the built-in catalog (this one needs the network, as marked).
- **Paste a book link** — fetch a direct `.epub`/`.pdf`/… URL and open it; hosts that block cross-origin reads fall back to a plain download.
- **Open Library, Unglue.it, Random Book, Articles.sk** — quick links to free catalog sites.

### The ocean home screen

The home screen (and, if you like, the library, the import page — even your books) floats over **a living ASCII ocean**:

- Waves that respond to what swims through them — 62 species from two oceans. The North Atlantic cast (orcas, gray whales, beaked whales, vaquitas, dolphin pods, seals, sea lions, sharks, reef fish, an octopus, lobsters, crabs, nudibranchs, urchins, sea stars…) now shares the water with ocean_sim_v3's **Indo-Pacific pack**: dugongs that breathe and tail-slap, checkerboard whale sharks, breaching reef mantas, ocean sunfish that flop at the surface, cresting giant oarfish, jaw-snapping goblin sharks, serpentine frilled sharks, mimic octopuses, flashing blue-ringed octopuses, peacock mantis shrimps, mandarin dragonets, leafy seadragons, pygmy seahorses, flamboyant cuttlefish, glowing bobtail squids, chambered nautiluses, lionfish, stonefish, clown anemonefish, giant clams, spider crabs, coconut crabs, horseshoe crabs, banded sea kraits, ribbon eels, harlequin shrimps and sea pens — plus gulls, albatrosses, pelicans and tern squadrons in the sky. Tap or drag the water to make splashes.
- **The sea is always at full activity** — sightings roll in at the maximum rate, so the water is never empty for long.
- **Ten palettes** — Azure Noon, Turquoise Reef, Golden Hour, Nordic Mist, Silver Daylight, Moonlit Cyan (default), Abyssal Indigo, Phosphor Teal, Amber Tide, Monochrome — each with its own typeface, exactly like the reader presets.
- **Ocean integration** in Settings and the first-run setup — three modes, each its own option card: **Full** (default) — the sea runs on home, library, import *and settings*, and behind the reader, dimmed day / darkened night just enough to keep text comfortable (the sea is a backdrop there — it doesn't steal your taps); **Medium** — sea on home, library, import & settings, with the reader on its plain preset; **None** — no ocean anywhere, just the nine reader presets.
- Curious what just swam past? **`ocean-species-map.md`** in the repo shows every creature as the engine actually renders it.
- Everything above the waterline is glass: translucent tinted tiles with backdrop-blur, readable in day and night palettes. Zero network — the sea is drawn on a canvas at ~30 fps by code in the same file, paused whenever it isn't on screen and `prefers-reduced-motion` is respected.

### Settings, on its own page

Settings moved out of the bottom sheet and onto a **dedicated page** — a sibling of Import, with the sea running behind it and a back button that returns you exactly where you came from (home, library or import):

- **Appearance** — theme, and Ocean integration as three option cards.
- **Reading defaults** — default mode for text books, the default **page turn** (Natural / Slide / Snap, per-book overridable), the comics default, and control auto-hide.
- **Library & storage** — the books folder link, the storage readout, and the warm read cache with its size and one-tap clear.
- **Danger zone** — Erase everything, kept apart on purpose.
- Glass section cards over the animated backdrop — the same design language as the rest of the app, readable day and night.

### Themes & typography

- Nine **reader presets** modelled after popular readers — Kindle, Play Books, Sepia, Parchment, Sage, Slate, Graphite, Night, OLED — each pairing a palette with a typeface: Literata, Lora, EB Garamond, Lexend, Inter (all embedded; JetBrains Mono for code).
- The font picker defaults to **Auto — follow the preset**; picking a font manually pins it, so switching presets never stomps a deliberate choice.
- Custom color overrides stay in the reader — shell surfaces use a **shell palette** tied to the theme preset, so buttons and chips keep contrast no matter what you set the page colors to.

### The offline dictionary

Select a word anywhere — including PDFs — and hit **Look up**:

- **82,298 words and 20,760 phrases** from Princeton WordNet 3.1, embedded in the file (~2.4 MB, LZMA-compressed, decoded on first lookup in under a second by a bundled BSD-licensed decoder).
- Senses with part of speech, definition and usage examples; inflected forms resolve through a light stemmer; multi-word selections fall back to phrase → longest known word.
- Attribution to WordNet's permissive license is noted in the panel.

## Under the hood: the biome architecture

The animated backdrop is a **pluggable biome** (v0.2.6). Everything the app knows about "the ocean" lives in one registration; everything else talks to a facade:

```
Biomes.registry.ocean = {
  id, name,                 // 'ocean' — body classes, storage keys
  engine:   OceanBG,        // boot · start · stop · palette(k) · setPalette(k) · isLive()
  presets:  OCEAN_PRESETS,  // the theme bar's palette family
  css:      { on: 'ocean', full: 'ocean-full', run: 'ocean-run', veilVar: '--ocean-veil' },
  views:    { medium: ['home','library','import','settings'], reader: true },
  shell(preset, livePalette) → { day, vars, veil }   // derives every glass/line/accent var
}
        ↓ registered once
Backdrop.sync()  ← showView(), Theme.apply(), boot      (the run/pause decision)
Backdrop.palette / setPalette / boot / isLive          (engine access)
Theme.apply()    ← biome.shell() for shell vars + the reader veil
```

- **The app never names the engine.** `showView`, `Theme`, the boot sequence and the settings page all go through `window.Backdrop` / `window.Biomes.active`, so swapping the world behind Lumen touches exactly one line (`Biomes.active`).
- **A future biome registers itself the same way**: build an engine with the OceanBG contract (an ASCII savannah, arctic or forest with its own species, its own 10-palette family, its own shell derivation), define its presets, register it — and the theme popover, the glass, the reading veil, the run/pause decisions and the storage keys all follow.
- **The run/pause decision** (`Backdrop.sync()`) reads the biome's `views` table against Ocean integration — home, library, import and settings in Medium; the reader additionally in Full — so the canvas paints only where it's visible, at a 30 fps render cap with physics decoupled, DPR capped at 2.5.
- **The shell rides the biome's live palette**: `shell()` turns one preset into every glass, line and accent variable (day and night variants), which is also how Full mode's reader veil keeps text comfortable over moving water.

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
| Your book files | **On your device only.** Durable handles read straight from disk on demand; books without one (dropped / classic-picked / fetched) keep their bytes in a local read cache — never uploaded, clearable from settings |
| Reading progress, bookmarks, highlights | IndexedDB, on your device |
| Preferences (theme, modes, folder links) | IndexedDB, on your device |
| Covers | Generated at add time, kept in the local read cache (your own picked covers persist too) |
| Network traffic at runtime | None (the optional Gutenberg catalog is the only online feature, and it's marked) |

## Browser support

- **Chromium-based browsers and Edge** — the full experience, including durable file handles (read-in-place across sessions) and linked folders.
- **Firefox and Safari (incl. iOS)** — everything works; without the File System Access API, books are read from the local warm cache (v0.2.4) instead of durable handles, so they still open across sessions. (This is also why the Android packaging path matters — see below.)
- Runs from `file://`, localhost, or any static host.

## Android app readiness

Lumen is being packaged as an Android app; the file is already WebView-ready:

- The **hardware back button** peels off panels one at a time (dictionary → drawer → sheets → reader → exit) instead of exiting.
- **Safe-area insets** for notches and gesture nav; no pull-to-refresh or overscroll glow; no long-press "save image" menu on rendered pages.
- Wake Lock keeps the screen on while you read; `document.title` follows the open book; theme-color and viewport-fit are wired.
- Reading ergonomics are settings, not constants: **Tap zones** (Off / Narrow / Normal / Wide) sizes the page-edge turn zones, and **Controls fade** (Short / Standard / Long) tunes the inactivity hide — both on the Settings page (Reading), with the reader's quick-actions gaining an **Ocean** chip to flip Full / Medium / None without leaving the book.

## FAQ

**"Does Lumen upload my books anywhere?"** No. There is no backend, no analytics, no account. The app is one HTML file that runs locally; your books are read from disk and never leave the device.

**"So where *are* my books?"** Wherever you keep them — a folder you linked, a file you picked. Lumen stores handles and progress; books without a durable handle live in the local read cache on your own device. Either way, nothing is ever uploaded.

**"Why is the file ≈ 5.2 MB for a 'single file' app?"** Because everything is inside it: the PDF engine (pdf.js), a full offline dictionary, six embedded typefaces, and the ocean — all inlined so it works with no network at all.

**"What happens if I move or delete a book?"** Its library entry stays with your progress, and opening it explains the situation with **Keep / Remove / Relink**.

**"Can I use it completely offline?"** Yes — offline is the default. The only online nicety is the optional Project Gutenberg catalog import.

**"Is there a mobile app?"** The UI is mobile-first and the file is Android-WebView-ready; packaging is on the roadmap. Until then, it runs great in any mobile browser.

## Changelog

A condensed history — every release is a single self-contained HTML file.

### v0.2.7 — Slide, redone; Settings, railed
- **Slide is rebuilt from scratch** — smooth as butter. Two earlier implementations both janked beside the ocean: native smooth-scroll repaints the whole multi-column host on the main thread every frame, and translating the prose layer forces the entire book through the compositor as one enormous texture. The new Slide uses the machinery that was already proven smooth: **viewport-sized compositor animations on the scroll box itself** — the outgoing page pushes out laterally, the page beneath slides in from the far side, with exactly one instant scroll commit between them (Snap's cost). Rapid presses still chain one page per press.
- **Settings page overhauled** — a **contents rail on the left** navigates the sections (click to jump, the active section highlights as you scroll); on phones it becomes a sticky chip strip under the header.
- **Fixed the buried section titles** — the cards' negative margin overlapped the headings; every title now sits clearly above its card.
- **Global reading ergonomics moved into Settings** — Tap zones and Controls fade join the Reading section (they're global, not per-book; the reader's own sheet keeps the per-book options).
- Version numbering: the previous release is **v0.2.6** (it briefly went out labelled v0.3).

### v0.2.6 — Settings page, Natural turns, pluggable biomes
- **Settings is a page now** — like Import: glass section cards (Appearance · Reading defaults · Library & storage · Danger zone) floating over the running sea, with a back button that returns you where you came from and Esc doing the same. The old bottom sheet is gone.
- **Natural is the default page turn**, and it finally behaves under rapid fire: paging quickly used to degrade into the Slide animation (an in-flight turn tripped the fallback); now every press stays Natural, every press advances exactly one page, and a new turn supersedes the one in flight — text, comics and PDFs alike.
- **Slide moves off native smooth-scrolling**, which repainted the whole column host on the main thread every frame — the animated backdrop starved it into choppiness. (The replacement pan shipped one release later in v0.2.7, rebuilt on the viewport compositor.)
- **Rapid external jumps** (ToC, seek, restore) cancel an in-flight turn instead of being reverted by it.
- **The biome architecture** — the backdrop is pluggable. One registration describes the ocean (engine, presets, CSS hooks, per-mode views, shell derivation); the rest of the app talks to the `Backdrop` facade, never to the engine. A future ASCII savannah / arctic / forest plugs into the same seams. (Documented above, [Under the hood](#under-the-hood-the-biome-architecture).)
- **Wildlife is always at maximum activity** — the activity dial was removed; the sea ships at its busiest 8×.
- A **Page turn** default joins Reading defaults in Settings (Natural / Slide / Snap for new books; per-book choice still wins).
- Full offline verification: zero network requests at runtime (only inline `data:` URIs), no console errors across a clean boot, the wizard, all three engines, all three turn styles, and the mode × view matrix.

### v0.2.5 — ocean_sim_v3, the Indo-Pacific pack
- **The backdrop ocean is now ocean_sim_v3.** All 30 Indo-Pacific species join the 32 Atlantic locals — 62 swimmers plus a four-species sky (gulls, albatrosses, pelicans, terns). New anatomy, new surface theatre: breaching reef mantas, dugong breaths and tail-slaps, whale-shark checkerboards, ocean-sunfish flops, cresting oarfish, goblin-shark jaw snaps, mantis-shrimp strike flashes, blue-ringed octopus warnings, sea-pen glow pulses.
- **Wildlife activity** — a 1×–8× dial (settings → Library) for sighting frequency. Defaults to a busy **8×**; changes apply immediately, even to a wait that's already counting down.
- Softer creature water-tint, bow-wave wakes, retina cap raised to 2.5× DPR.
- **Ocean-only retired** — the zen 4th mode is gone; back to the three modes (Full / Medium / None). Readers who had it set come home to Full.
- **Setup's ocean options rebuilt** — the three modes are now equal option cards in a 3-up grid (with one-line hints), so None is never squeezed off the pill or pushed out of view; no side-scrolling, down to 320px screens.
- **Topbar fixed** — hiding the home brand collapsed the flex row and shoved the theme & settings buttons over the "My other projects" dropdown (which became unpressable). The brand now keeps its slot invisibly, so the two buttons stay on the **top-right**, and the topbar strip no longer swallows clicks aimed at the projects button beneath it.
- `ocean-species-map.md` grown to two parts — North Atlantic + Indo-Pacific, 62 species + gulls, every crop rendered live by the engine.

### v0.2.4 — the warm read cache, Ocean-only zen
- **Every book opens, every time.** v0.2.2's read-in-place had a trap: books added without a durable handle (drag-drop, the classic file picker, URL fetches, Gutenberg downloads, kept peeks — and relinks) turned into "This book is missing" the moment you clicked them on the shelf, even in the same session. v0.2.4 adds a **warm read cache**: those books keep their bytes locally (IndexedDB, this device only, never uploaded), so reading works across reloads. Comic volumes cache their zip or chapters the same way; relinking via a durable picker frees the cached copy; removing a book deletes it with the book; the storage sheet shows the size and clears it in one tap.
- **Covers survive reloads** — generated at add time and kept in the cache, painted back onto the shelf lazily. Even covers that were never cached get regenerated from the cached bytes.
- **Ocean-only**, a 4th Ocean integration mode: a zen home that peels away every bit of UI and leaves just the sea, with the palette button (and an exit — Esc works too) tucked in a corner.
- The home top-left corner now belongs to the **"My other projects"** dropdown — the logo + LUMEN wordmark stays in the centre of the page only.
- `ocean-species-map.md` — a reference map of every creature in the sea, each rendered live from the engine's own character grid.

### v0.2.3 — 32 species, Ocean integration, mobile ergonomics
- The ocean gains **27 new species** (orcas, gray whales, beaked whales, vaquitas, seals, sea lions, sharks, reef fish, an octopus, lobsters, crabs, prawns, nudibranchs, urchins, sea stars…), all high-resolution ASCII anatomy, all pushing wakes through the waves.
- **Ocean integration** replaces the two ocean toggles: **Full** (default — sea everywhere, dimmed behind the reader, no interaction while reading) · **Medium** (sea on home, library & import; the reader stays on its preset) · **None** (presets only). v0.2.2 settings migrate automatically; the theme picker shows the ocean palette and the reader preset side by side.
- Home tiles rework: centered glass cards on phones (icon over text), lighter tint and thinner blur so the sea reads through.
- Mobile pass: **Tap zones** and **Controls fade** settings; double-tap-zoom neutralized on controls; contained overscroll on the long lists; a taller-friendly theme popover; the *Hide controls* toggle (dead in v0.2.2) now actually works; quick actions gain an Ocean chip.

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
