# koreader-squiggly-highlight

A [KOReader](https://github.com/koreader/koreader) userpatch that adds a
**Squiggly** (wavy underline) highlight style, alongside the built-in
Lighten / Underline / Strikethrough / Invert styles.

It works for both reflowable (EPUB/CRE) and paged (PDF/DjVu) documents,
since both render through `ReaderView:drawHighlightRect()`. The wave is
drawn as 1px rectangle segments stepped along a sine curve (KOReader's
blitbuffer has no native line/curve primitive).

<img width="684" height="419" alt="image" src="https://github.com/user-attachments/assets/5a4bfa53-2c4b-447f-95d1-9e9093b991bf" />


## Install

Copy `2-squiggly-highlight.lua` into KOReader's patches directory:

| Platform | Patches directory |
|----------|-------------------|
| Android  | `/sdcard/koreader/patches/` |
| Kobo     | `.adds/koreader/patches/` |
| Kindle   | `koreader/patches/` |
| Emulator | `<build>/koreader/patches/` |

Then fully restart KOReader and choose **Menu → Typeset → Highlights → Squiggly**
(short-tap = this book, long-press = global default). Highlight color works too.

### Android via adb

```bash
adb push 2-squiggly-highlight.lua /sdcard/koreader/patches/
```

## Notes

- On PDFs the style renders on screen and persists in the `.sdr` sidecar, but
  is not embedded as a native PDF annotation (KOReader's PDF annotation type
  map is fixed).
- Tweak `amp` (amplitude), `wlen` (wavelength), and `thick` (stroke width) at
  the top of the draw loop to change the look.
