# GodiKit Logo

Official GodiKit identity assets: the original artwork, the transcribed image, and the current vector logo.

> All contents in this directory (including text and images) are the exclusive property
> of the copyright owner and are provided for reading only. No copying, modification,
> distribution, or any other use is permitted without prior written permission.

## Preview

### 1. Child's Original Artwork

<img src="1.child-original-artwork.jpg" alt="Child's original artwork" width="320">

The original hand-drawn artwork that inspired the logo.

### 2. Logo Original (Color)

<img src="2.logo-original-color-1024x1024.jpg" alt="Original logo image in color" width="260">

The current logo rendered on a square white canvas (1024 × 1024), with the artwork
filling the full height and centered horizontally.

- Colors: sky `#38bdf8`, cyan `#06b6d4`, deep teal `#0f766e`, plus a red bow tie
- A lossless PNG version is available at `2.logo-original-color-1024x1024.png`

### 3. Logo Original (Black & White)

<img src="2.logo-original-mono-1024x1024.jpg" alt="Original logo image in black and white" width="260">

The same image converted to pure black and white (1024 × 1024), for monochrome
applications such as single-color printing or embossing.

### 4. Favicon (SVG)

<img src="web/favicon.svg" alt="GodiKit favicon" width="64">

The vector logo, used as a browser tab icon.

```html

<link href="/images/favicon.svg" rel="icon" sizes="any" type="image/svg+xml">
```

### 5. Raster Icons

<img src="web/favicon-32x32.png" alt="GodiKit favicon 32x32" width="32">
<img src="web/favicon-64x64.png" alt="GodiKit favicon 64x64" width="64">
<img src="web/apple-touch-icon-180x180.png" alt="GodiKit apple touch icon" width="90">
<img src="web/tile-150x150.png" alt="GodiKit tile" width="90">

Icons rendered from the SVG favicon.

- `favicon-*.png`: transparent background, for browser tabs and PWA manifests
- `apple-touch-icon-180x180.png` (180 × 180) and `tile-150x150.png` (150 × 150): opaque
  white background, for iOS home screen and Windows / Android tiles
- `favicon.ico`: multi-resolution icon (16 / 32 / 48 / 64) for legacy browser support

```html

<link rel="icon" type="image/png" sizes="16x16" href="/images/favicon-16x16.png">
<link rel="icon" type="image/png" sizes="32x32" href="/images/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="48x48" href="/images/favicon-48x48.png">
<link rel="icon" type="image/png" sizes="64x64" href="/images/favicon-64x64.png">
<link rel="apple-touch-icon" sizes="180x180" href="/images/apple-touch-icon-180x180.png">
<link rel="icon" type="image/png" sizes="150x150" href="/images/tile-150x150.png">
```

```html

<link href="/favicon.ico" rel="icon" sizes="16x16 32x32 48x64" type="image/x-icon">
```

## File List

| File                                  | Description                                   | Dimensions  |
|---------------------------------------|-----------------------------------------------|-------------|
| `1.child-original-artwork.jpg`        | Child's original hand-drawn artwork           | 1279 × 1706 |
| `2.logo-original-color-1024x1024.jpg` | Current logo, color (JPEG version)            | 1024 × 1024 |
| `2.logo-original-color-1024x1024.png` | Current logo, color (PNG version, lossless)   | 1024 × 1024 |
| `2.logo-original-mono-1024x1024.jpg`  | Current logo, black & white (JPEG version)    | 1024 × 1024 |
| `web/favicon.svg`                     | Vector logo used as the site icon             | 1000 × 1000 |
| `web/favicon-16x16.png`               | Raster favicon, transparent background        | 16 × 16     |
| `web/favicon-32x32.png`               | Raster favicon, transparent background        | 32 × 32     |
| `web/favicon-48x48.png`               | Raster favicon, transparent background        | 48 × 48     |
| `web/favicon-64x64.png`               | Raster favicon, transparent background        | 64 × 64     |
| `web/apple-touch-icon-180x180.png`    | iOS home screen icon, opaque white background | 180 × 180   |
| `web/tile-150x150.png`                | Platform tile icon, opaque white background   | 150 × 150   |
| `web/favicon.ico`                     | Multi-resolution icon (16 / 32 / 48 / 64)     | —           |
| `android/`                            | Android launcher icon resources               | —           |
