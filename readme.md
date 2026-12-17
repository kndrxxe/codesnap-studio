# CodeSnap Studio

A sleek, zero-build **Code-Snippet Image Generator** Progressive Web App (PWA) for turning source code into styled PNG and SVG images for sharing.

## Features

- **35+ Programming Languages** organized by category (Web & Scripting, Systems & Backend, Functional & Niche, Data/Shell/Config) with dynamic **Highlight.js** language loading.
- **Smart Auto-Detection**:
  - Typing a filename with an extension (e.g., `main.py`, `app.rs`, `Dockerfile`) automatically switches syntax highlighting.
  - Pasting code into the editor auto-detects the language and updates the filename extension.
- **8 Built-in Syntax Themes**: Dracula, Tokyo Night, One Dark, GitHub Dark, GitHub Light, Nord, Monokai, and Solarized Dark (styled inline for clean exports).
- **Rich Customization**:
  - 10 curated background presets (including Transparent checkerboard).
  - Live **Custom Solid & Gradient** color pickers.
  - Window styles (`macOS`, `Minimal`, `None`), toggleable header, line numbers, and drop shadow.
  - Padding, border radius, font size, and line height sliders.
  - 4 developer fonts: **JetBrains Mono**, **Fira Code**, **Source Code Pro**, and **IBM Plex Mono**.
- **Crisp Exports**: 1x, 2x Retina, and 3x Crisp **PNG**, **SVG** download, and **Copy Image to Clipboard** (powered by `html-to-image`).
- **Offline-Ready PWA**: Includes a Web App Manifest, standalone SVG icon/favicon, and a Service Worker (`sw.js`) that caches the app shell, core CDN libraries, fonts, and any language packs you load.

## Project Structure

Keep these files in the same folder when hosting:

```text
.
├── code_snippet_generator.html   # Main application (HTML, CSS, JS)
├── manifest.json                 # PWA Web App Manifest
├── sw.js                         # Service Worker for offline caching
├── icon.svg                      # App icon & favicon
└── README.md                     # Documentation
```

## Running Locally & Installing as a PWA

Service Workers require **HTTPS** or **localhost**. To run locally:

```bash
# Using Node.js
npx serve .

# Or using Python
python3 -m http.server 8080
```

Then open the URL in your browser (e.g., `http://localhost:8080/code_snippet_generator.html`):
1. Open once while online so `sw.js` caches the app and core libraries.
2. Click the **Install** icon in your browser's address bar (or **Share → Add to Home Screen** on iOS).

## Deployment

Upload all files to any static host that serves over HTTPS:
- **GitHub Pages**
- **Netlify**
- **Vercel**
- **Cloudflare Pages**

## Usage Tips

- Click directly inside the code window to edit; press `Tab` to insert 2 spaces.
- Click the filename in the title bar to rename it (changing the extension updates the language).
- Click **Load Sample** to preview a starter snippet for the currently selected language.
- To set a solid custom background, change **Custom Color / Gradient** to **Solid** and pick your color.

## Credits

- [Highlight.js](https://highlightjs.org/) — Syntax highlighting
- [html-to-image](https://github.com/bubkoo/html-to-image) — PNG/SVG/Clipboard rendering
- [Tailwind CSS](https://tailwindcss.com/) — UI styling
- [Google Fonts](https://fonts.google.com/) — Inter & monospace developer fonts