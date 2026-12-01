# ZPDF Releases

**ZPDF — The 100% Offline Acrobat-Killer Document, Book & Manga Studio** *(30+ File Formats · Windows · macOS · Linux · Android)*

Official builds and installers for **Windows**, **macOS**, **Linux**, and the **ZPDF Android App** (100% offline PDF studio + zero-typing Desktop LAN companion). Read, edit, fill & sign, permanently redact, OCR, translate books & manga, organize pages, scan documents, run press-room CMYK preflight, measure CAD blueprints, and chat with documents using your own local AI — with **zero telemetry, zero cloud uploads, and zero subscriptions**.

## Latest Release Downloads

Download the latest version from the [**Latest Release**](https://github.com/Tempura-446/ZPDF-releases/releases/latest) page (currently **`v2.0.0`**):

| Platform | Recommended Download | Alternative / Portable | Install Notes |
| --- | --- | --- | --- |
| **Windows (x64)** | [`ZPDF-2.0.0-windows-standalone.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-windows-standalone.zip) (no Python needed) | [`ZPDF-2.0.0-windows.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-windows.zip) (source installer) | Unzip and run `ZPDF.exe` (or `Install ZPDF.cmd` for the source installer). |
| **macOS (Apple Silicon / Intel)** | [`ZPDF-2.0.0-macos.dmg`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-macos.dmg) | [`ZPDF-2.0.0-macos.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-macos.zip) | Open `.dmg`, drag **ZPDF.app** to Applications. Since the app is unsigned, if Gatekeeper warns on first launch, run:<br>`xattr -cr /Applications/ZPDF.app` |
| **Linux (x86_64)** | [`zpdf_2.0.0_amd64.deb`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/zpdf_2.0.0_amd64.deb) (Debian / Ubuntu) | [`ZPDF-2.0.0-linux.zip`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-linux.zip) (portable archive) | Debian/Ubuntu: `sudo apt install ./zpdf_2.0.0_amd64.deb`<br>Portable: unzip and run `./ZPDF`. |
| **Android (Offline Studio + Companion)** | [`ZPDF-2.0.0-android.apk`](https://github.com/Tempura-446/ZPDF-releases/releases/download/v2.0.0/ZPDF-2.0.0-android.apk) (R8-optimized direct APK) | — | Works **100% standalone offline** (no PC needed). Tap **Desktop** in the header to auto-discover ZPDF Desktop on Wi-Fi (`zpdf gui --lan`), sync reading progress, pull open tabs offline, or beam files to your PC. |

Every download includes a matching `.sha256` checksum file on the release page.

## Why ZPDF?

- **100% Local & Private:** Zero telemetry, no accounts, no cloud uploads. Includes **true permanent redaction** (content-stream removal + post-write verification), AES-256 & certificate encryption, Digital ID signing (`pyHanko`), and tamper-evident audit logs.
- **Universal 30+ File Format Engine & 600 DPI Turbo C++ Reader:** Open and process **PDF**, **`.epub`** (with clickable chapter bookmarks), **`.cbz`/`.cbr`** comics/manga, **Office** (`.docx`, `.xlsx`, `.pptx`, `.odt`, `.rtf`), **Web/Text/Code** (`.md`, `.html`, `.txt`, `.csv`, `.json`), **Images** (`.png`, `.jpg`, `.webp`, `.tiff`, `.bmp`, `.gif`, `.heic`, `.svg`), and **CAD** (`.dxf`, `.dwg`) across every ZPDF tool. Features a **PyMuPDF C++ Turbo Mode** with **600 DPI viewport tiling** for giant blueprints, **Visual Cover-Art Bookshelf**, **True RTL Manga Spreads**, 4 reading themes (Light, Smart Night, Warm Sepia, E-Ink), split view + revision overlay, Workspace Sessions, direct text editing, fillable forms, and annotations.
- **ZPDF Android App — Offline PDF Studio & Zero-Typing Desktop Companion:**
  - **Native Material 3 Bookshelf & Pro Offline Reader:** Open **PDF, EPUB, DOCX, CBZ, Images, and Markdown/Text** 100% offline with continuous vertical scroll, Page Flip, and Manga RTL modes; Light / Sepia / Night / AMOLED themes; Auto-Crop margins; `3840px` high-DPI pinch-to-zoom; offline Full-Text Search with highlighted snippets; nested Table of Contents; Password-Protected PDF unlock; and selectable Copyable Page Text.
  - **100% Offline AcroForm Filling, Saved Signatures, Page Organizer & Power Tools:** Interactive **AcroForm Filling & Flattening**, **Saved Reusable Signatures Library**, permanent vector **Ink / Highlighter / Signature** + typed **Text / Date / Initials Stamps**, **Offline Page Organizer** (reorder, rotate 90°, delete pages & save PDF), **Offline Read Out Loud** (native Android TTS with speed control & auto-page-turn), **Compress / Shrink PDF**, **AES-256 Password-Protect PDF**, **Camera Scan to PDF**, **Photos to PDF**, **Merge PDFs**, and **Split / Extract Pages**.
  - **Zero-Typing Desktop ↔ Android LAN Companion Hub:** Automatic Wi-Fi discovery (UDP port `48765`, never broadcasts auth tokens), `zpdf://pair` QR deep-link pairing, **Two-Way Reading Position & Favorite Sync**, **Pull Open Desktop Tabs** directly onto your phone for offline reading, and **1-Tap Send to Desktop** from Home, Bookshelf, or the Reader.
  - **R8-Optimized & In-App Updates:** R8-shrunk APK for faster startup and smaller downloads, privacy-safe GitHub Releases update checker, default reader preferences, and one-tap storage cache management.
- **Offline Manga & Book Translation Studio:** Powered by commercial-safe Apache-2.0 MADLAD-400, OPUS-MT, or your local LLM — featuring the pure-ONNX **Manga AI Pack** (RT-DETR v2 bubble detector, Japanese `manga-ocr`, LaMa-Manga neural inpainting), **Live Manga Lens (`Shift+T`)** with hold-`Space` peek and an **Interactive Bubble Editor**, scanlation-grade stroked SFX, vertical CJK (*tategaki*) with furigana stripping, and live bilingual reading.
- **Built-in PP-OCRv6, Vision-LLM & Local AI Assistant:** Shipped **PP-OCRv6 Medium** ONNX engine (50 languages), in-place **Check OCR** typo editor, optional **Vision-LLM OCR & visual translation** (Ollama, LM Studio, or BYOK), *Ask this PDF* / *Ask Your Bookshelf* RAG with clickable citations, Smart Redline contract diff, Study Mode (Anki flashcards), Obsidian/Notion Knowledge Bundles, and Batch Receipt/Invoice Excel extraction.
- **Zero-Cloud Neural Read-Aloud & Audiobook Export:** Floating in-Reader **Read-Aloud Player** with **Kokoro-82M ONNX** neural voices (with native OS TTS fallback) plus offline **`.wav` Audiobook Export**.
- **Press-Room CMYK Preflight, CAD & Automation:** Pure-Python PDF/X-1a & PDF/X-4 audits, C/M/Y/K plate separation, TAC heatmap, native PDF ↔ DXF, calibrated blueprint takeoff, LTR/RTL booklet imposition, PDF/A & PDF/UA accessibility, multi-step Recipes, Watch Folders, Smart Auto-Filing, and Local Semantic Folder Search.

## Updating

- **Desktop (Windows, macOS, Linux):** Open **Settings → Updates** (or click the **Update** button in the app) to update automatically, verified against each release's SHA-256 checksum.
- **Android:** Open **Settings** (gear icon in the Home header) → **Check for Updates** (or tap the **Update Available** banner) to download the latest APK directly from GitHub Releases.