# How it works

Glypher is a static TypeScript app built with Vite. It has one runtime dependency, [gifenc](https://github.com/mattdesl/gifenc), for animated GIF export.

## Source layout

```
src/
  main.ts       App wiring: input, scene building, GIF playback, export
  renderer.ts   WebGL2 renderer. One instanced draw call; hover, ripples,
                sweep, drift and swapping are computed in the vertex shader
  glyphs.ts     Glyph sets and the texture atlas (also measures each glyph's ink)
  image.ts      Image sampling and tone mapping (auto-levels, sharpen, contrast)
  recent.ts     Recent images, stored in the browser's IndexedDB
  ui.ts         Settings panel, drag and drop, paste, shortcuts
  settings.ts   Defaults and persistence (localStorage)
  style.css     Panel styling
```

## Rendering

The CPU does almost no per-glyph work per frame. Glyphs are rasterised once into a texture atlas, and the GPU draws every cell from a few uniforms (pointer trail, ripples, time).

Glyphs are drawn with the CJK fonts installed on the visitor's system (Noto Sans TC/JP/KR, Microsoft JhengHei, Yu Gothic, Malgun Gothic, PingFang TC, Hiragino Sans or Apple SD Gothic Neo); no font files are bundled.

## Privacy

Everything runs locally. Images are never uploaded; the five most recent are kept in IndexedDB in the visitor's own browser, and settings in localStorage.
