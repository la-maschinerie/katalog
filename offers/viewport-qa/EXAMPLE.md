# Example: Viewport QA

## Input
```
Authorization: Bearer <license key>

tools/call viewport_check
{ "url": "https://www.la-maschinerie.de/" }
```

## Output
```json
{
  "url": "https://www.la-maschinerie.de/",
  "formats": [
    { "format": "handy", "width": 390, "height": 844, "imageUrl": "https://viewport-qa.la-maschinerie.de/bild/…", "sidewaysScroll": false, "httpStatus": 200 },
    { "format": "tablet", "width": 768, "height": 1024, "imageUrl": "https://viewport-qa.la-maschinerie.de/bild/…", "sidewaysScroll": false, "httpStatus": 200 },
    { "format": "desktop", "width": 1440, "height": 900, "imageUrl": "https://viewport-qa.la-maschinerie.de/bild/…", "sidewaysScroll": false, "httpStatus": 200 },
    { "format": "desktop-gross", "width": 1728, "height": 1117, "imageUrl": "https://viewport-qa.la-maschinerie.de/bild/…", "sidewaysScroll": false, "httpStatus": 200 }
  ]
}
```
The `formats` are the real result of the run on 2026-12-14 (actor run `q4uao3tZyLWXHENrb`), shaped by the server code. Image ids shortened. A paid call also returns `checksRemaining` and `counted`.
