# Magicprinc for EdgeViewer

Magicprinc is a light/dark reading theme and a set of format previews for the
Total Commander EdgeViewer lister plugin (WLX). It keeps the plugin architecture
untouched: everything lives in the plugin's `assets` folder and in optional
third-party libraries installed separately.

- **Light theme:** `magicprinc.css`
- **Dark theme:** `magicprinc-black.css` (IntelliJ IDEA Darcula palette)
- **Themes are available in every format folder:** `markdown/`, `rst/`, `html/`,
  `eml/`, `asciidoctor/`, `imgview/`, `dirviewer/`

![Magicprinc dark Markdown theme](screenshots/theme-dark.png)

*Dark Markdown: Darcula palette (`#2B2B2B` background, `#A9B7C6` text,
`#E8BF6A` headings, `#589DF6` links) with syntax highlighting and the minimap.*

## Features

### Reading themes (light + dark)
- Light: off-black text `#020202` on `#FCFCFC`, headings `#0A1F3D`, links
  `#174484`, tables with a subtle grid/zebra, warm code background `#FCFEF8`.
- Dark: Darcula by IntelliJ IDEA — background `#2B2B2B`, text `#A9B7C6`,
  headings `#E8BF6A`, links `#589DF6`, syntax accents `#CC7832` / `#6A8759` /
  `#6897BB` / `#FFC66D` / `#9876AA`, panel/code `#313335`, borders `#555555`.
- Reading typography shared by text formats: Bookerly 17 px, paragraph
  line-height 30.6 px, `word-spacing: 0.09em`, kerning and common ligatures.
- Monospace: inline 14 px, code blocks 12.4 px.
- Fallback stacks: `Bookerly, Inter, Roboto, Tahoma, "Segoe UI", Helvetica,
  Arial, sans-serif` and `"JetBrainsMono Nerd Font Mono", "Cascadia Code PL",
  Consolas, monospace`.
- MHTML deliberately keeps the styles saved inside the `.mht` file (only the
  minimap stylesheet is added).

### Format previews
- **Markdown:** GFM, alerts, footnotes, table of contents, highlight-all search,
  in-viewer navigation, refresh.
- **Mermaid:** `.mmd` files and fenced ```` ```mermaid ```` blocks.
- **JSON:** collapsible tree, exact large integers, source fallback on errors.
- **YAML:** collapsible tree with full-path tooltips (`server.db.pool.max`,
  `tags[0]`), dates/cycles handled, lazy expansion and a per-tree node budget.
- **CSV / TSV:** RFC 4180 parsing via PapaParse (quoted delimiters, newlines
  and `""` inside quotes), automatic delimiter detection, delimiter switcher
  (`, ; | Tab`), multiline cells, progressive row loading (first 10,000 rows,
  then “Show next 25,000”).
- **Diagrams:** Graphviz/DOT (`.dot`, `.gv`), DBML (`.dbml`), PlantUML
  (`.puml`, `.plantuml`), D2 (`.d2`). Libraries are loaded lazily; renderer SVG
  goes through a strict static-SVG allowlist sanitizer; errors fall back to
  highlighted source.
- **RST, AsciiDoc, HTML, EML, MHTML:** theme + refresh (+ minimap for text
  documents).

### Navigation, zoom, refresh
- Markdown navigation bar: current file pill, Back/Forward history, search
  counter, **Contents** button.
- Highlight-all search (`window.find` override): all matches highlighted via
  the CSS Custom Highlight API, current match selected/scrolled into view,
  O(N+M) segment mapping, cache invalidated on DOM changes.
- Fine zoom toolbar (top-left): `− 100% +`, 1% steps, Ctrl+`+` / Ctrl+`−` /
  Ctrl+`0`, Ctrl+wheel, click percentage to reset. Every document starts at 100%.
- Reload button `⟳`: re-reads the current file from disk and re-renders in
  place, preserving zoom, scroll and history; shows `✓ File reloaded` or
  `✕ Reload failed`. Works for Markdown family, RST, AsciiDoc, EML, MHTML and
  images. Network shares use the host `CMD_READFILE` bridge (`ev-fetch.js`).

### Document minimap
- Canvas strip on the right edge for **text documents only**: Markdown, RST,
  AsciiDoc, EML, MHTML. Hidden for CSV/TSV, JSON/YAML, diagrams, images,
  directories and short documents that fit the screen.
- Bars represent real rendered visual lines (`Range.getClientRects()`):
  length ∝ line width, colour by type (headings, body, code, links, tables;
  images/diagrams as blocks). The viewport frame can be dragged; click jumps;
  wheel scrolls.
- Gear button (`⚙`) opens settings: Show, Width (36–96 px), Opacity (40–100%),
  Reset. Preferences are stored in `localStorage` when available (session-only
  otherwise). Dark palette follows `magicprinc-black.css`.

![Markdown minimap](screenshots/minimap-light.png)

*Markdown minimap: every visual line is a thin bar proportional to its width;
navy headings, grey body text, green code lines, and a draggable viewport frame.*

![Dark minimap settings](screenshots/minimap-settings-dark.png)

*Minimap with the settings popover in the dark theme.*

![RST minimap](screenshots/minimap-rst.png)

*The same minimap on an RST document.*

### CSV / TSV preview
![CSV table](screenshots/csv-table.png)

*CSV with semicolon delimiter: quoted commas/semicolons, doubled quotes and a
multiline cell are preserved; the delimiter switcher is in the top bar.*

### Table of contents
![Markdown TOC](screenshots/markdown-toc.png)

*The Contents button inserts a nested table of contents with anchor links;
duplicate headings get unique IDs (`examples`, `examples-1`, …).*

## Fonts: where to download and how to install

Fonts are **not** redistributed with the plugin. Install the ones you like;
otherwise the next font in the CSS stack is used automatically.

| Font | Source | Licence / notes |
|------|--------|-----------------|
| **Bookerly** | No official standalone Windows download; proprietary Amazon Kindle font. Use your licensed Kindle/Amazon copy. | Proprietary. Without it the theme falls back to Inter → Roboto → Tahoma… |
| **Inter** | https://github.com/rsms/inter/releases | SIL OFL |
| **Roboto** | https://fonts.google.com/specimen/Roboto or https://github.com/googlefonts/roboto-3-classic | Apache 2.0 |
| **Tahoma**, **Segoe UI**, **Arial** | Already included in Windows | System fonts |
| **Helvetica** | macOS system font; on Windows the stack falls through to Arial / sans-serif | System |
| **JetBrainsMono Nerd Font Mono** | https://github.com/ryanoasis/nerd-fonts/releases — asset `JetBrainsMono.zip`; install `JetBrainsMonoNerdFontMono-*.ttf`. Regular JetBrains Mono: https://github.com/JetBrains/JetBrainsMono/releases (family name `JetBrains Mono`, different from the Nerd Fonts Mono variant). | SIL OFL |
| **Cascadia Code PL** | https://github.com/microsoft/cascadia-code/releases — install `CascadiaCodePL*.ttf` | SIL OFL |
| **Consolas** | Included with Windows / Office / Visual Studio | Proprietary Microsoft font |
| **monospace** | Generic last-resort fallback | — |

### Installing fonts on Windows 10/11
1. Download the archive and extract the `.ttf` files (Regular/Bold/Italic for
   text fonts; Regular/Bold for monospace).
2. Select the files → right-click → **Install for all users** (administrator).
   If that item is missing, open each `.ttf` and click **Install**.
3. “For all users” copies files to `C:\Windows\Fonts` and registers them under
   `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts`. WebView2 reliably
   sees system-wide fonts; per-user font installs may be ignored.
4. Restart Total Commander (and your browser if you test there).
5. Open a Markdown/RST/… file with F3 or Ctrl+Q. If a font is missing the next
   fallback is used silently.

## Optional third-party libraries

Large libraries are **not** part of the source repository/PRs. Put the files
into the plugin’s `assets` folder; without a file the corresponding format is
simply not previewed and the original text is shown instead (highlighted
source), so the rest of the plugin keeps working.

| Feature | Expected file | Folder | Upstream source | Global expected |
|---------|---------------|--------|-----------------|-----------------|
| CSV / TSV | `papaparse.min.js` + `papaparse.LICENSE.txt` | `assets/vendor/` | https://github.com/mholt/PapaParse/releases (5.7.2, MIT) | `Papa` |
| YAML tree | `js-yaml.min.js` | `assets/diagrams/` | https://github.com/nodeca/js-yaml/releases (4.1.0, MIT) | `jsyaml` |
| Graphviz / DOT | `viz-global.js` | `assets/diagrams/` | https://github.com/mdaines/viz.js (3.32.0; includes Graphviz/Expat) | `Viz` |
| DBML | `dbml.js` | `assets/diagrams/` | https://github.com/holistics/dbml (`@dbml/core`) | `DBMLRenderer` |
| PlantUML | `plantuml-core.js` | `assets/diagrams/` | https://github.com/plantuml/plantuml | `PlantUMLCore` |
| D2 | `d2.js` | `assets/diagrams/` | https://github.com/terrastruct/d2 | `D2Bundle` |

Notes:
- The diagram bundles in this local build are browser/global builds prepared
  from the upstream projects (D2 uses a classic blob worker patch so it works
  inside the WebView2 loader page). Place the downloaded/built files under the
  exact names above.
- Existing plugin assets (`mermaid`, `mathjax`, `highlight.js`, `katex`) stay
  in the normal upstream distribution.
- If a library is missing, the loader catches the error and renders the source
  with syntax highlighting — no broken controls or unhandled errors.

## Installing the theme and formats

1. Copy the changed `assets` files into
   `<Total Commander>\plugins\wlx\EdgeViewer\assets\` (preserving folders) and
   your custom theme CSS files `magicprinc.css` / `magicprinc-black.css` into
   each format folder.
2. In `edgeviewer.ini`, select the theme per format:
   ```ini
   [Markdown]
   CSS=magicprinc.css
   CSSDark=magicprinc-black.css
   NavigationUI=1
   [RST]
   CSS=magicprinc.css
   CSSDark=magicprinc-black.css
   ; … same for HTML, EML, AsciiDoc, Images, Directory
   ```
3. Register the new formats in `[Extensions]`:
   ```ini
   Markdown=MD,MARKDOWN,MMD,JSON,YAML,YML,CSV,TSV,DOT,DBML,PUML,D2
   ```
   (Total Commander also caches the detect string in `wincmd.ini`; update the
   EdgeViewer `EXT=` expression or let the plugin update it on restart.)
4. Restart Total Commander: `edgeviewer.ini` and the detect string are read at
   startup. Theme CSS/JS changes are picked up on the next F3/Ctrl+Q.

Backups of the original themes used during development live outside the plugin
(`D:\temp\tc-font-preview\backup-before-*` on the author’s machine) and are not
part of the installation.

## Known limitations / notes
- **HTML, PDF and URL** views are opened by the plugin’s native C++ processor
  directly, without loader pages, so the JS toolbar and minimap cannot be
  injected there without changing the plugin binary. Add a C++ hook to inject
  `zoom.js`/`minimap.js`/CSS if this is wanted upstream.
- **Directory viewer** has the zoom toolbar, but no refresh: the listing is
  generated by the C++ host and the page cannot re-read the directory itself.
- **MHTML** keeps its own saved styles by design.
- **Resolver placeholder overlap:** `BaseFileProcessor` substitutes filename
  placeholders before replacing `__IS_DARK__` etc.; a filename literally
  containing a placeholder token such as `report-__IS_DARK__.md` can be
  rewritten by the host. Fixing this needs a one-pass replacement in C++.
- **KeepZoom:** the viewer intentionally starts each document at 100% so the
  toolbar badge and WebView zoom stay in sync; the host’s `KeepZoom` restore
  is overridden by the page on load.
- **Minimap settings persistence:** `localStorage` may be unavailable on
  opaque `about:blank` origins; settings still work for the current view and
  are wrapped in `try/catch`.

## Testing
Headless Chromium tests (Puppeteer, real `loader.html`, stubbed
`window.chrome.webview.postMessage`) cover: CSV/TSV RFC 4180 + delimiter
switching + 12k row pagination + ragged rows; JSON/YAML trees (big ints,
dates, cycles, lazy budget); search (cross-node phrases, 120 matches in ~10 ms,
cache invalidation); SVG sanitizer; refresh (success/error feedback, race
conditions, filenames with `#`, D2 scroll restore, all loader formats);
minimap and settings (enable/width/opacity/reset/persistence, dark theme);
light/dark computed styles; duplicate heading IDs.

## Credits / licence
- Theme: Magicprinc (light) and Magicprinc Black (Darcula-inspired palette).
  Darcula colour names/values follow JetBrains IntelliJ IDEA’s classic dark
  scheme; no JetBrains code is bundled.
- Third-party libraries remain under their own licences (see links above and
  `vendor/papaparse.LICENSE.txt`).
