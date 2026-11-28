# How to use

Glypher is a full-screen canvas of Korean, Japanese and Traditional Chinese glyphs. Open the [live app](https://glyph.masonmau.com), press **Ctrl/Cmd + K** to open the panel, then drop, paste or pick an image.

## Features

- **Reactive background.** Glyphs light up and push away from your cursor, ripple when clicked, drift on their own, and a light sweep crosses the page. All of it is optional.
- **Image to glyphs.** Each region of your image is matched to a character with the right amount of ink, so bright areas use dense glyphs and dark areas use sparse ones.
- **Animated GIFs** play as real animations, with glyphs crossfading between frames.
- **Type text** and it appears at the centre, rendered in glyphs.
- **Zoom in** with the scroll wheel (or pinch on a trackpad) and drag to pan. Double-click to zoom or reset. The full canvas is the widest view, so there is no zooming out past it.
- **Recent images.** The last five images you used (up to 12 MB each) are kept in your browser (IndexedDB, never uploaded) so you can switch back in one click. Clear them any time.
- **Export** a PNG at the image's native resolution, or an animated GIF.
- **Customisable.** Scripts, glyph size, spacing, weight, contrast, sharpening, colour modes (mono, accent, duotone, image colours) and more. Settings are remembered in your browser.
- **Fast.** One instanced WebGL2 draw call renders every glyph, and a Quality slider (with an Auto mode) adapts to your device.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl/Cmd + K | Open or close the panel |
| Esc | Close the panel |
| Ctrl/Cmd + V | Paste an image from the clipboard |
| Scroll wheel or trackpad pinch | Zoom in toward the cursor (1x is the full canvas) |
| Drag | Pan around when zoomed in |
| Double-click | Zoom in, or reset to the full canvas |

## Tips

- Prefer no image? Type some text into the box under the drop area and it appears at the centre in glyphs.
- Your last five images appear under **Recent** for one-click reuse.
- For the most detail, lower **Glyph size**, raise **Sharpen**, and set **Glyphs** to *Density*. *Mixed* looks more varied, and *Random* leaves all the detail to brightness.
- **Fit canvas** and **Fill canvas** scale the image to the screen.
- With an image loaded, **Export PNG** renders at the image's own size, independent of your screen.

## Browser requirements

A browser with WebGL2 (every current desktop browser). Animated GIF import uses the `ImageDecoder` API, which needs a Chromium-based browser (Chrome, Edge, Brave, Opera). In other browsers a GIF loads as its first frame.

## Troubleshooting

- **Page looks white or unstyled**: your browser likely cached an older copy. Hard refresh (Ctrl/Cmd + Shift + R).
- **"WebGL2 is required"**: enable hardware acceleration in your browser settings, or try another browser.
- **GIF shows one frame**: use a Chromium-based browser (see Browser requirements).
- **Choppy on an old device**: lower **Quality** or raise the glyph size; Auto does this for you.
- **Missing or odd characters**: glyphs come from fonts installed on your system. Install a CJK font such as Noto Sans CJK.
