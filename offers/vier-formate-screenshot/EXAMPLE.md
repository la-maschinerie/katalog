# Example: 4-Viewport Screenshot

## Input
```json
{
  "url": "https://example.com",
  "ganzeSeite": false,
  "wartezeitSekunden": 1
}
```
- `url`: the public page to capture.
- `ganzeSeite`: `false` captures the first screen, `true` the whole page from top to bottom.
- `wartezeitSekunden`: extra wait after loading, 0 to 10 seconds, for pages that load content late.

## Output
One dataset item per run:
```json
{
  "url": "https://example.com",
  "erfolgreich": true,
  "ganzeSeite": false,
  "formate": [
    { "format": "handy", "breite": 390, "hoehe": 844, "httpStatus": 200, "seitentitel": "Example Domain", "seitlichesScrollen": false, "inhaltsbreite": 390, "inhaltshoehe": 844, "bildSchluessel": "bild-handy-390x844.png", "bildAdresse": "https://api.apify.com/v2/key-value-stores/<store-id>/records/bild-handy-390x844.png" }
  ]
}
```
`formate` holds four entries: `handy` 390x844, `tablet` 768x1024, `desktop` 1440x900, `desktop-gross` 1728x1117 (values above are placeholders). `seitlichesScrollen` is `true` when the content is wider than the screen. Each image is saved in the run's key-value store. `erfolgreich` is `true` only when all four images were made; only then the run is charged. Field names are German because the actor was built in German.

## What a result looks like
Mobile image (390x844) of our own test page, made on 2026-11-25 during setup:

![Mobile screenshot of the test page](example/mobile-390x844.png)
