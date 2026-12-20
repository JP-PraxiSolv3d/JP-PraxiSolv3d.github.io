# Tektite brand files

Three vector files of the Tektite mark: a glassy tektite stone with the guide star. Each uses only paths, gradients and clip paths (no text, filters or images), so browsers and Apple's SVG renderer draw them the same way.

| File | Use it for |
|---|---|
| `tektite-logo.svg` | The mark alone: site headers, social cards, anywhere the name is already written nearby. |
| `tektite-logo-wordmark.svg` | The mark with TEKTITE below it (letters drawn as shapes, no font): a page or slide that introduces the app. |
| `tektite-favicon.svg` | Browser tabs and bookmarks, drawn for 16 to 32 pixels: stone, amber edge and star only. |

- The logo and wordmark have a clear background and are drawn for night backgrounds. On a light page, place them on a night panel (`#060A14`).
- The favicon reads on light and dark tabs; do not use it larger than 32 pixels, use `tektite-logo.svg` instead.
- The app itself draws only the stone, as Home's rock, in SwiftUI; it does not load these files.
