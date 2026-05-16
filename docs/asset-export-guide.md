# Asset Export Guide

This document explains how to convert the SVG assets in `assets/` to PNG format for use on Open VSX, GitHub, social media, and the landing page.

## Required Tools

- **Inkscape** (free, recommended): https://inkscape.org/
- **Figma** (free tier): https://figma.com/
- **Browser screenshot**: Open any SVG in a browser and capture the viewport

## Export Settings

| Asset | Target Size | Destination | Usage |
|-------|-------------|-------------|-------|
| `icon.svg` | 128x128 | `icon.png` | Open VSX / VS Code extension icon |
| `icon-512.svg` | 512x512 | `icon-512.png` | High-DPI icon, favicon source |
| `marketplace-banner.svg` | 1200x400 | `marketplace-banner.png` | Open VSX marketplace header |
| `og-image.svg` | 1200x630 | `og-image.png` | Open Graph, Twitter/X cards |
| `github-header.svg` | 1280x640 | `github-header.png` | GitHub repository social preview |
| `preview-editor.svg` | 1200x800 | `preview-editor.png` | README hero image |
| `preview-syntax.svg` | 1200x600 | `preview-syntax.png` | README syntax showcase |
| `preview-terminal.svg` | 800x500 | `preview-terminal.png` | README terminal preview |
| `preview-sidebar.svg` | 600x800 | `preview-sidebar.png` | README sidebar preview |
| `preview-full-ui.svg` | 1400x900 | `preview-full-ui.png` | README full UI preview |
| `preview-card.svg` | 800x500 | `preview-card.png` | README / landing preview card |

## resvg-js CLI (Recommended)

```bash
# From the project root (requires Node.js):
npx @resvg/resvg-js-cli --fit-width 128 assets/icon.svg icon.png
npx @resvg/resvg-js-cli --fit-width 1400 assets/preview-full-ui.svg assets/preview-full-ui.png
npx @resvg/resvg-js-cli --fit-width 1200 assets/preview-syntax.svg assets/preview-syntax.png
npx @resvg/resvg-js-cli --fit-width 1200 assets/og-image.svg assets/og-image.png
```

Or use the npm script: `npm run export:icons`

## Inkscape Batch Export (Command Line)

```bash
# Install Inkscape, then run from the project root:
inkscape assets/icon.svg --export-filename=icon.png -w 128 -h 128
inkscape assets/icon-512.svg --export-filename=icon-512.png -w 512 -h 512
inkscape assets/marketplace-banner.svg --export-filename=assets/marketplace-banner.png -w 1200 -h 400
inkscape assets/og-image.svg --export-filename=assets/og-image.png -w 1200 -h 630
inkscape assets/github-header.svg --export-filename=assets/github-header.png -w 1280 -h 640
inkscape assets/preview-editor.svg --export-filename=assets/preview-editor.png -w 1200 -h 800
inkscape assets/preview-syntax.svg --export-filename=assets/preview-syntax.png -w 1200 -h 600
inkscape assets/preview-terminal.svg --export-filename=assets/preview-terminal.png -w 800 -h 500
inkscape assets/preview-sidebar.svg --export-filename=assets/preview-sidebar.png -w 600 -h 800
inkscape assets/preview-full-ui.svg --export-filename=assets/preview-full-ui.png -w 1400 -h 900
inkscape assets/preview-card.svg --export-filename=assets/preview-card.png -w 800 -h 500
```

## Figma Export

1. Create a new Figma file
2. Drag and drop each SVG into the canvas
3. Select the frame and choose **Export** (bottom-right)
4. Set the format to PNG and the correct dimensions
5. Export each asset individually

## Browser Screenshot

1. Open any SVG file directly in a web browser
2. Use the browser's developer tools to set the viewport to the target dimensions
3. Take a screenshot of the viewport
4. This method is less precise but requires no additional software

## Notes

- All SVGs use the `system-ui` font stack. If exporting on a system without these fonts, the text may fallback to a different typeface.
- For the most accurate rendering, use Inkscape or a Chromium-based browser.
- The `icon.png` file must be placed in the repository root (same level as `package.json`) for Open VSX to recognize it.
