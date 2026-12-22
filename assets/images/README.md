# OM AUTOMATES image uploads

Put images in this folder with the exact filenames below. The Home page uses
the three key-product images as a manually controlled slider. Until those files
are uploaded, it displays illustrative fastener drawings.

## Home page images to upload

| Filename | Used for | Suggested image |
|---|---|---|
| `key-products-screws-bolts.jpg` | Home key-products slide 1 | Screws, bolts and head profiles |
| `key-products-nuts-tubular-washers.jpg` | Home key-products slide 2 | Nuts, tubular profiles and washer types |
| `key-products-bushes.jpg` | Home key-products slide 3 | Bushes and turning components |
| `company-photo.jpg` | Optional Home hero background | Company photo related to fastener manufacturing |
| `om-automates-logo.png` | Optional header logo | OM AUTOMATES logo with a transparent background |

All five filenames above are configured in `index.html` already. Uploading the
company photo and logo enables them automatically. If either is unavailable,
the navy hero and text logo remain in use.

## Optional individual product photos

Product photos are optional. To use one, add its path to the `IMAGES` object in
`index.html`, keyed by product slug, for example:

```js
IMAGES: {
  "hex-nuts": "assets/images/hex-nuts.jpg"
}
```

Suggested filenames for product photos:

| Filename | Product |
|---|---|
| `weld-nuts.jpg` | Weld Nuts |
| `hex-nuts.jpg` | Hex Nuts |
| `square-nuts.jpg` | Square Nuts |
| `flange-nuts.jpg` | Flange Nuts |
| `lock-nuts.jpg` | Lock Nuts |
| `flat-end-screws.jpg` | Flat End Screws |
| `weld-screws.jpg` | Weld Screws |
| `pan-head-screws.jpg` | Pan Head Screws |
| `hollow-screws.jpg` | Hollow Screws |
| `phillips-head-screws.jpg` | Phillips Head Screws |
| `button-head-screws.jpg` | Button Head Screws |
| `tapping-screws.jpg` | Tapping Screws |
| `truss-head-screws.jpg` | Truss Head Screws |
| `combination-screws.jpg` | Combination Screws |
| `hex-bolts.jpg` | Hex Bolts |
| `other-bolts.jpg` | Other Bolts |
| `weld-bolts.jpg` | Weld Bolts |
| `bushes.jpg` | Bushes |
| `turning-components.jpg` | Turning Components |
| `pins.jpg` | Pins |
| `studs.jpg` | Studs |
| `spacers.jpg` | Spacers |
| `head-rivets.jpg` | Head Rivets |
| `snap-head-rivets.jpg` | Snap Head Rivets |
| `blind-rivets.jpg` | Blind Rivets |
| `tubular-rivets.jpg` | Tubular Rivets |
| `washers.jpg` | All Types of Washers |
| `custom-fasteners.jpg` | Custom Fasteners |

Use landscape JPGs when possible; 1200 x 900 pixels is a good starting size.
The built-in illustrative drawing remains visible if an image is not configured
or fails to load.
