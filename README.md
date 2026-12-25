# ZPDF Releases

**A 100% offline document, book, and manga studio for Windows, macOS, Linux, and Android.**

Official installers and builds for ZPDF — read, edit, fill & sign, permanently redact, OCR, translate books & manga, scan documents, measure CAD blueprints, and chat with your library using local AI, with **zero telemetry, zero cloud uploads, and zero subscriptions**.

---

## Latest Release (`v3.8.0`)

Download from the [**Latest Release**](https://github.com/Tempura-446/ZPDF-releases/releases/latest) page. Every file ships with a matching `.sha256` checksum and `.sig` Ed25519 signature.

| Platform | Recommended Download | Alternative / Portable | Install Notes |
| --- | --- | --- | --- |
| **Windows (x64)** | [`ZPDF-3.8.0-windows-standalone.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-windows-standalone.zip) | [`ZPDF-3.8.0-windows.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-windows.zip) *(source installer)* | Unzip and run `ZPDF.exe` (no Python needed), or run `Install ZPDF.cmd` for Start Menu and File Explorer right-click integration. |
| **macOS** | [`ZPDF-3.8.0-macos.dmg`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-macos.dmg) | [`ZPDF-3.8.0-macos.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-macos.zip) | Drag **ZPDF.app** to Applications. Since builds are unsigned, run `xattr -cr /Applications/ZPDF.app` if Gatekeeper warns on first launch. |
| **Linux (x86_64)** | [`zpdf_3.8.0_amd64.deb`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/zpdf_3.8.0_amd64.deb) | [`ZPDF-3.8.0-linux.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-linux.zip) *(portable)* | Debian/Ubuntu: `sudo apt install ./zpdf_3.8.0_amd64.deb` · Portable: unzip and run `./ZPDF`. |
| **Android (8.0+)** | [`ZPDF-3.8.0-android.apk`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v3.8.0/ZPDF-3.8.0-android.apk) | — | R8-optimized direct APK. Works 100% standalone offline (with light/dark themes, 5 languages, and native `PrintManager`) and pairs with ZPDF Desktop over local Wi-Fi. |

---

## Highlights

- **v3.8.0 — Interface Audit Upgrades, Hidden-Place Redaction & 5-Language Android**: Added a dedicated Edit button, trimmed `…` menu, `Ctrl+Tab`/`Ctrl+W`/`Ctrl+O` shortcuts, unified red/teal accents, everyday wording in all 5 languages, instant-save Settings, `"Clean hidden places too"` (`--clean-hidden`) redaction across links/comments/forms/accessibility tags, and full light/dark themes + 5-language UI + labeled tool grid on Android.
- **v3.7.0–v3.7.3 — Standalone PDF/A, Structure Preservation & Deep Security Audits**: Built standalone PDF/A without Ghostscript (174/174 passing veraPDF), preserved layers/tags/bookmarks/page labels/passwords across page operations (`carry.py`), hardened permanent Crop & Redact (shared resource lists, fill patterns, transparency masks, picture metadata, Android `PdfPageCopy.kt`), and fixed 57+ audit bugs across Desktop & Android.
- **v3.6.0 — Android Startup Fix & Multi-Core Long-File Speedup**: Fixed the Android launch crash (`ZpdfApp.kt`, `proguard-rules.pro`) with real emulator launch E2E in CI, and added multi-core `workers.py` making long PDF→Word/HTML/EPUB/Excel/Compare/Compress conversions 3–7× faster with bounded RAM.
- **v3.5.0 — Layout-Preserving PDF to Word & High-Precision CAD Measuring**: Added page-preserving PDF→Word (`wordpage.py`), automatic visual-equivalence safety checks (`looks.py`), RTL Arabic/Hebrew layout ordering, and CAD measurement upgrades (true curves, `±` snap ambiguity, 1/600" grid rounding, and printed-dimension scale verification).
- **v3.4.0–v3.4.3 — Make Fillable v2, Faster Text Editing & Kokoro INT8 TTS**: Added borderless shaded input-box detection, smart date fields, row-banded `/Tabs /R` tab order, ~1.65× faster text editing, Kokoro-82M INT8 ONNX TTS (~115 MB vs ~338 MB), and Android form UX parity (`compileSdk = 37`).
- **v3.3.2 — Make Fillable Deep Performance Optimization**: Pipelined multi-core Make Fillable (`_extract_page` + thread-safe `_analyze_page` via `ThreadPoolExecutor`), O(log k) pre-sorted `_cells()` and early-filtered `_segments()` (**3.4× faster** on scanned forms: `89.3 ms/page`), reused `ctypes` buffers in `_chars()`, inlined `_words()`, O(log N) `_WordIndex` band lookups (`28.7 ms/page` on dense 400-field digital forms), single PDF parse, and pristine file-ID fast path on `/api/form/fillable`.
- **v3.3.1 — Faster, More Accurate Make Fillable & Auto-Fit Overflow Text**: Added a C++ PDFium vector fast path (`12.5x` faster field detection on digital PDFs) plus SIMD NumPy acceleration for scans, merged comb/character boxes (ZIP/SSN/Date) into single text fields, added below-line caption naming and thin filled-bar/hairline detection, and wired live + saved auto-fit font sizing so long text never disappears outside a form box.
- **v3.3.0 — Faster OCR & Fast Quality Mode**: Table pages read ~7x faster by recognizing one-line cells directly on ink-trimmed crops, vectorized ruled-table search, and added the new *Fast* OCR quality mode (~1.7x faster per page, 20x faster on table pages).
- **v3.2.0–v3.2.1 — Android Toolchain Refresh, Built-In PP-OCRv6 Standard OCR & Table Word-Spacing Fix**: Upgraded Android to AGP 9.5.3 / Kotlin 2.5 / `compileSdk` 36 / ML Kit 16.0.0 stable, enabled RapidOCR's built-in PP-OCRv6 Small as Standard OCR, and kept OCR'd table words whole when converting to Word/Excel.
- **v3.1.5 — Blank-Page Rendering Hotfix**: Set `maxImageSize: -1` so PDF.js never drops high-DPI scanned pages or camera photos as blank pages (while `canvasMaxAreaInBytes` safely downscales them via `ImageResizer`), fixed hidden/minimized Reader recovery (`ResizeObserver` cache reset, deferred zero-width `pagesinit` fit-scaling, and `reader.show()` `pdfViewer.update()`), and guarded `trimPdfViewerMemory()` against clearing pages when visible page IDs are unknown.
- **v3.1.4 — Native Vector & C++ PDFium Print Engine, High-DPI & Fit-to-Page**: Added localhost-only OS native vector printing (Win32 GDI + C++ PDFium `FPDF_RenderPage` with `ResetDCW` orientation switching and optional `PrintDlgW` dialog on Windows; CUPS `lp` vector spooling on macOS/Linux) with Copies/Duplex/Color controls, raised Browser Print default resolution from 150 to 300 DPI (up to 600 DPI lossless PNG), fixed Fit-to-Page/Shrink/Actual CSS percentage page boxes and mixed portrait/landscape `@page` sizing, and upgraded Android `PdfPrintDocumentAdapter` with PDFBox lossless partial-range subsetting, `RENDER_MODE_FOR_PRINT` (300–600 DPI), and margin-aware fit layout.
- **v3.1.3 — WebView2 GPU RAM Reduction & Resilient Update Fetching**: Slashed idle reader & WebView2 GPU memory via software-rasterized PDF.js canvases, bounded pixel/bitmap budgets, idle/visibility buffer trimming, thumbnail eviction, and Windows WebView2 GPU limits; hardened Desktop and Android updaters with `truststore`/`certifi` TLS fallbacks, Windows WinHTTP PAC proxy probing, zero-API GitHub Releases web fallback, ETag `304` caching, chunked downloads, and full signed macOS/Windows/Linux/Android release assets.
- **v3.1.2 — Security Hardening, Ed25519 Signed Releases & Engineering Governance**: Embedded production Ed25519 release verification across Desktop and Android updaters, verified update rollback and recovery, hardened adversarial PDF/conversion/LAN boundaries, modularized engines & route tables, and enforced Ruff, Mypy, AXTree a11y, cross-platform build checks, and benchmark gates.
- **v3.1.1 — File Conversion Security Hardening, Fidelity & Optimization**: Full Expat XXE rejection, stricter HTML-to-PDF SSRF/CSP/XSS guards, zip-bomb/symlink protection, atomic conversion writes, unitless TIFF DPI & PDF 1.7 page-limit fixes, Pillow 13 JPEG passthrough & 16-bit grayscale scaling, O(N log N) layout/table speedups, parallel PDF-to-image export, plus server/CLI/UI parity fixes.
- **v3.1.0 — E-Book Studio & Measurement Polish**: Unified offline E-Book Studio (`EPUB`/`FB2`/`.fb2.zip`/DRM-free `MOBI`/`AZW3`), Reflowable Reading View (`Aa`), Bookshelf 3.0 with spine-order FTS5 search, Read-Aloud TTS voice fix & Sleep Timer, bidirectional `pdf-to-epub` / `epub-to-pdf`, upgraded Android EPUB & XXE-safe FB2 reader, plus Measurement, Vector CAD snapping, Markup & DXF polish.

### Universal 30+ Format Reader & Visual Bookshelf
Open and work across **PDF**, **EPUB**, **CBZ / CBR**, **Office** (`.docx`, `.xlsx`, `.pptx`, `.odt`, `.rtf`), **Web / Text / Code**, **Images**, and **CAD** (`.dxf`, `.dwg`). Features a **PDFium C++ Turbo Native Render** mode for giant PDFs and blueprints, a lazy-loaded cover-art **Bookshelf** with Continue Reading progress, Favorites, tags, **SQLite WAL FTS5** library search, instant trigram document search, true **RTL manga spreads**, 4 reading themes (Light, Smart Night, Warm Sepia, E-Ink), split view, 1-Click Print (`Ctrl+P`), and Workspace Sessions.

### True Editing, Forms, Digital Signing & Permanent Redaction
Edit text and reflow paragraphs directly on the page while preserving fonts and layout. Auto-detect and fill interactive **AcroForms**, annotate with vector markups and custom stamps, sign with `.pfx`/`.p12` Digital IDs (`pyHanko`), encrypt with AES-256, and apply **true permanent redaction** that strips underlying PDF content streams and verifies nothing redacted remains.

### Standalone Android App & Multi-PC Wi-Fi Companion
- **Hybrid Neural Scanner:** On-device **Google ML Kit Document Scanner** (AI edge detection, Auto-Snap, shadow & finger removal) with automatic zero-GMS **CameraX fallback** and a 2.5× corner magnifier.
- **100% Offline Mobile Studio:** Material 3 Bookshelf & Reader (Light / Sepia / Night / AMOLED, Auto-Crop, native Android **PrintManager** printing, Full-Text Search, nested TOC), offline AcroForm filling & saved signatures, on-device ML Kit OCR, permanent redaction, watermarks, page organizer, compress/protect/merge/split, and Read Out Loud.
- **QR Multi-PC Sync:** Scan your Desktop's QR code in-app (or auto-discover on Wi-Fi) to pair **unlimited computers**, switch active PCs in one tap, sync reading progress two-way, pull open tabs or Bookshelf books offline, and auto-beam phone scans straight into a live Desktop tab.

### Offline OCR, Manga & Book Translation, Local AI & Neural Audio
- **Built-in PP-OCRv6** (50 languages, auto-straighten, in-place *Check OCR* typo editor) with optional Tesseract/OCRmyPDF.
- **Manga & Book Translation Studio:** Offline Apache-2.0 **MADLAD-400**, **OPUS-MT**, or local LLMs, plus the pure-ONNX **Manga AI Pack** (RT-DETR v2 bubble detector, Japanese `manga-ocr`, LaMa-Manga inpainting) and **Live Manga Lens (`Shift+T`)**.
- **Local AI & Study Tools:** Optional Ollama / LM Studio / BYOK for *Ask this PDF* & *Ask Your Bookshelf* RAG with clickable citations, Vision-LLM OCR, Smart Redline contract diffs, Anki flashcards, Obsidian/Notion Knowledge Bundles, and Receipt → Excel extraction.
- **Neural Read-Aloud:** Floating player with **Kokoro-82M ONNX** voices (with automatic OS TTS fallback) and offline `.wav` audiobook export.

### Press-Room Preflight, CAD Blueprints & Automation
Pure-Python PDF/X-1a & PDF/X-4 CMYK preflight, C/M/Y/K plate separation, TAC ink heatmap, native **PDF ↔ DXF**, calibrated vector-snapping blueprint takeoff, booklet imposition, PDF/A & PDF/UA accessibility, multi-step **Recipes**, and background **Watch Folders**.

---

## Privacy, Security & Verification

- **Zero Telemetry & Local-First:** Your files never leave your device unless you explicitly opt in to local Wi-Fi Companion mode (`--lan`) or configure your own external LLM endpoint.
- **Audited Security Boundaries:** Loopback-only privilege separation on Desktop admin routes in LAN mode, strict `Host` + port binding, rate-limited private-LAN UDP discovery, strict CSP + `X-Frame-Options: DENY` on local WebViews, origin-pinned Android WebViews, and private-LAN-only QR pairing with explicit confirmation dialogs.
- **Cryptographically Verified Updates:** Both Desktop and Android updaters enforce HTTPS + a strict GitHub host allowlist on all redirects and verify Ed25519 release signatures and SHA-256 checksums before installing.

## Updating

- **Desktop (Windows, macOS, Linux):** Open **Settings → Updates** (or click **Update** on the rail) for automatic Ed25519-signed, SHA-256-verified updates.
- **Android:** Open **Settings → Check for Updates** (or tap the **Update Available** banner) to download, Ed25519 + SHA-256 verify, and install the latest APK in-app.

## Source & Licence

Source code, threat model (`SECURITY.md`), and full documentation live in [**Tempura-446/PDF-Manager**](https://github.com/Tempura-446/PDF-Manager). Licensed under the [PolyForm Internal Use License 1.0.0](https://polyformproject.org/licenses/internal-use/1.0.0) with a personal-use permission.