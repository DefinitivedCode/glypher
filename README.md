<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.png">
  <img src="assets/banner.png" alt="Glypher: turn images and GIFs into interactive Korean, Japanese and Chinese glyph art" width="100%">
</picture>

<br>
<br>

[![Live](https://img.shields.io/badge/live-glyph.masonmau.com-0F6E56?style=flat-square&labelColor=2C2C2A)](https://glyph.masonmau.com)
[![License](https://img.shields.io/badge/license-MIT-0F6E56?style=flat-square&labelColor=2C2C2A)](LICENSE)
![Stack](https://img.shields.io/badge/stack-TypeScript%20%C2%B7%20WebGL2-0F6E56?style=flat-square&labelColor=2C2C2A)
![Hosted on](https://img.shields.io/badge/hosted%20on-Cloudflare-0F6E56?style=flat-square&labelColor=2C2C2A)

An interactive, full-screen canvas of Korean, Japanese and Traditional Chinese glyphs. Drop in an image or an animated GIF and it is rebuilt out of characters; everything runs in your browser, so your images never leave your device.

[Live app](https://glyph.masonmau.com) · [Getting started](#getting-started) · [Documentation](#documentation)

</div>

## Getting started

Requires Node.js 22.12+ and npm.

```bash
git clone https://github.com/DefinitivedCode/glypher.git
cd glypher
npm ci
npm run dev
```

Open the local URL Vite prints (usually http://localhost:5173).

## Usage

Press **Ctrl/Cmd + K** to open the panel, then drop, paste or pick an image.

| Shortcut | Action |
| --- | --- |
| Ctrl/Cmd + K | Open or close the panel |
| Esc | Close the panel |
| Ctrl/Cmd + V | Paste an image from the clipboard |
| Scroll wheel or trackpad pinch | Zoom in toward the cursor (1x is the full canvas) |
| Drag | Pan around when zoomed in |
| Double-click | Zoom in, or reset to the full canvas |

## Limitations

Needs a browser with WebGL2 (every current desktop browser). Animated GIF import uses the `ImageDecoder` API, which needs a Chromium-based browser (Chrome, Edge, Brave, Opera); in other browsers a GIF loads as its first frame. Glyphs come from fonts installed on your system, so install a CJK font such as Noto Sans CJK if characters look missing or odd.

## Documentation

- **[How to use](docs/USAGE.md)**: every feature, tips for getting the most detail, and troubleshooting.
- **[How it works](docs/ARCHITECTURE.md)**: the source layout and how one instanced WebGL2 draw call renders every glyph.
- **[Development](docs/DEVELOPMENT.md)**: all npm scripts, CI and the checks to run before a change.
- **[Deployment](docs/DEPLOYMENT.md)**: Cloudflare Workers static assets, the custom domain and self-hosting.
- **[Contributing](CONTRIBUTING.md)**: how to report bugs, where things live and how to propose changes.

## Credits

- Made by [DefinitivedCode](https://github.com/DefinitivedCode) · [masonmau.com](https://masonmau.com)
- [gifenc](https://github.com/mattdesl/gifenc): GIF encoder used for animated export, by Matt DesLauriers, under MIT.

## License

MIT. See [LICENSE](LICENSE).
