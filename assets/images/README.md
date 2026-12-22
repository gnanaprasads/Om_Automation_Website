# OM AUTOMATES image assets

The images currently uploaded to this folder were encoded as WebP files, even
though some originally had `.jpg` or `.png` extensions. They have been renamed
to `.webp` so static hosts send the correct image content type. Keep the
`.webp` extension when replacing or adding files.

## Home page

| Filename | Used for |
|---|---|
| `om-automates-logo.webp` | Main header logo |
| `key-products-screws-bolts.webp` | Key-products slide: screws, bolts and head profiles |
| `key-products-nuts-tubular-washers.webp` | Key-products slide: nut, tubular profiles and washer types |
| `key-products-bushes.webp` | Key-products slide: bushes and turning components |

These are already configured in `index.html`. The key-products images are
shown fully, without cropping, and the slider arrows/dots sit below the image.
A separate company background photo has not been uploaded. Set
`CONFIG.companyPhoto` in `index.html` if you want to add one later.

## Product photos

The available product photos are configured in `CONFIG.IMAGES` in `index.html`.
Each uses the product slug as its key, for example:

```js
IMAGES: {
  "hex-nuts": "assets/images/hex-nuts.webp"
}
```

| Filename | Product |
|---|---|
| `weld-nuts.webp` | Weld Nuts |
| `hex-nuts.webp` | Hex Nuts |
| `square-nuts.webp` | Square Nuts |
| `flange-nuts.webp` | Flange Nuts |
| `lock-nuts.webp` | Lock Nuts |
| `flat-end-screws.webp` | Flat End Screws |
| `weld-screws.webp` | Weld Screws |
| `pan-head-screws.webp` | Pan Head Screws |
| `hollow-screws.webp` | Hollow Screws |
| `phillips-head-screws.webp` | Phillips Head Screws |
| `button-head-screws.webp` | Button Head Screws |
| `tapping-screws.webp` | Tapping Screws |
| `truss-head-screws.webp` | Truss Head Screws |
| `combination-screws.webp` | Combination Screws |
| `hex-bolts.webp` | Hex Bolts |
| `other-bolts.webp` | Other Bolts |
| `weld-bolts.webp` | Weld Bolts |
| `bushes.webp` | Bushes |
| `turning-components.webp` | Turning Components |
| `pins.webp` | Pins |
| `studs.webp` | Studs |
| `spacers.webp` | Spacers |
| `head-rivets.webp` | Head Rivets |
| `snap-head-rivets.webp` | Snap Head Rivets |
| `blind-rivets.webp` | Blind Rivets |
| `tubular-rivets.webp` | Tubular Rivets |
| `washers.webp` | All Types of Washers |
| `custom-fasteners.webp` | Custom Fasteners |

Product drawings remain as a fallback if a photo is absent or fails to load.
