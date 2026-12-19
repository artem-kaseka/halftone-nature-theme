<p align="center">
  <img src="assets/logo.svg" alt="Halftone Nature logo" width="64" height="64" />
</p>

<h1 align="center">Halftone Nature</h1>

<p align="center">
  Seven animated square-halftone nature themes (14 Light and Dark presets) for Google Antigravity App (<code>v2.42.0+</code>).
</p>

<p align="center">
  <img src="previews/showcase.gif" alt="Halftone Nature dark themes recorded inside Antigravity App" width="680" />
</p>

Every wallpaper is built from uniform square tiles holding rotated tabular numerals, mapped across monochromatic color ramps. Each subject comes in both Light and Dark presets with matching UI chrome and Prism syntax colors.

## Themes

| Preview | Theme | Palette | Wallpaper surfaces |
| --- | --- | --- | --- |
| <img src="previews/jellyfish.gif" alt="Halftone Jellyfish animation" width="260" /> | **Halftone Jellyfish** | Wisteria / Abyssal Indigo | Home (WebP) + Chat margins (SVG) |
| <img src="previews/botanical.gif" alt="Halftone Botanical animation" width="260" /> | **Halftone Botanical** | Herbarium Emerald / Deep Pine | Home only (WebP, growing side vines) |
| <img src="previews/peony.gif" alt="Halftone Peony animation" width="260" /> | **Halftone Peony** | Peony Rose / Dark Wine | Home (WebP) + Chat margins (SVG) |
| <img src="previews/koi.gif" alt="Halftone Koi animation" width="260" /> | **Halftone Koi** | Persimmon / Espresso Amber | Home (WebP) + Chat margins (SVG) |
| <img src="previews/butterfly.gif" alt="Halftone Butterfly animation" width="260" /> | **Halftone Butterfly** | Morpho Teal / Deep Tide | Home (WebP, lossless) + Chat margins (SVG) |
| <img src="previews/flora.gif" alt="Halftone Flora animation" width="260" /> | **Halftone Flora** | Royal Cobalt / Night Navy | Home (SVG) + Chat margins (SVG) |
| <img src="previews/manta.gif" alt="Halftone Manta animation" width="260" /> | **Halftone Manta** | Pacific Indigo / Midnight | Home (WebP) + Chat margins (SVG) |

All previews above show the Dark variants. The Light variants invert the same animations onto `#FFFFFF` with dark-ink palettes and high-contrast syntax colors.

## Install

Requires **Google Antigravity App `v2.42.0+`** (desktop app; custom theme plugins are not yet available in Antigravity Web).

### Option 1: Clone directly into the global plugins folder

```bash
git clone https://github.com/artem-kaseka/halftone-nature-theme.git ~/.gemini/config/plugins/halftone-nature-theme
```

### Option 2: Install with the `agy` CLI

```bash
git clone https://github.com/artem-kaseka/halftone-nature-theme.git
agy plugin install ./halftone-nature-theme
```

### Activate a preset

1. Open **Plugins > Installed > Halftone Nature** in Antigravity App and click **Apply** on any Light or Dark card.
2. Open **New chat** to see the Home wallpaper and animations refresh.
3. Switch presets or return to `Default` anytime under **Settings > Appearance > Preset**.

## Design notes

- Square tiles only, with vertical rotated JetBrains Mono numerals (`0` to `100`).
- Subjects are framed inside the upper band of the Home viewport so Antigravity's vertical fade mask does not wash out key silhouettes.
- `chatColumn` SVG strips stay within `43.5px` per side using a `viewBox`-less root and edge-anchored nested `<svg>` elements, keeping reading prose unobstructed on narrow panes.
- All `14` animated SVGs honor `@media (prefers-reduced-motion: reduce)`.
- All `14` presets pass WCAG AA contrast checks across `background`, `card`, `cardStrong`, `sidebar`, and `sidebarStrong`, with `18/18` distinct syntax tokens per preset.
- Halftone Botanical is intentionally Home-only, leaving chat views plain.

## Validate locally

```bash
agy plugin validate --strict ~/.gemini/config/plugins/halftone-nature-theme
```

## License

MIT. See [LICENSE](LICENSE).
