# 4-Viewport Screenshot: check a web page on four screen sizes

Give it a URL and get four screenshots back: mobile 390x844, tablet 768x1024, desktop 1440x900 and wide desktop 1728x1117. For each size it also tells you whether the page scrolls sideways, which is the most common layout bug on phones.

- Apify actor: `lamaschinerie/vier-formate-screenshot` · https://apify.com/lamaschinerie/vier-formate-screenshot
- Price: 0.02 USD per successful check. A check is successful when all four images were made; otherwise nothing is charged.
- Setup and token: [getting-started.md](getting-started.md)

## Input
| Field | Type | Meaning |
|---|---|---|
| `url` | string | The public page to capture. |
| `ganzeSeite` | boolean | `false` captures the first screen, `true` the whole page from top to bottom. |
| `wartezeitSekunden` | number | Extra wait after loading, 0 to 10 seconds, for pages that load content late. |

Field names are German because the actor was built in German.

```json
{
  "url": "https://example.com",
  "ganzeSeite": false,
  "wartezeitSekunden": 1
}
```

## Output
One dataset item per run. `formate` holds four entries: `handy` (mobile), `tablet`, `desktop` and `desktop-gross` (wide desktop).

```json
{
  "url": "https://example.com",
  "erfolgreich": true,
  "ganzeSeite": false,
  "formate": [
    {
      "format": "handy",
      "breite": 390,
      "hoehe": 844,
      "httpStatus": 200,
      "seitentitel": "Example Domain",
      "seitlichesScrollen": false,
      "inhaltsbreite": 390,
      "inhaltshoehe": 844,
      "bildSchluessel": "bild-handy-390x844.png",
      "bildAdresse": "https://api.apify.com/v2/key-value-stores/<store-id>/records/bild-handy-390x844.png"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `erfolgreich` | `true` only when all four images were made. Only then the run is charged. |
| `seitlichesScrollen` | `true` when the content is wider than the screen. |
| `inhaltsbreite`, `inhaltshoehe` | Measured size of the page content in pixels. |
| `bildAdresse` | Download address of the PNG in the run's key-value store. |

## Example: fail a release when a page scrolls sideways (JavaScript)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

async function checkPage(url) {
  const run = await client.actor('lamaschinerie/vier-formate-screenshot').call({
    url,
    ganzeSeite: true,
    wartezeitSekunden: 2,
  });
  const { items } = await client.dataset(run.defaultDatasetId).listItems();
  const result = items[0];

  if (!result?.erfolgreich) {
    throw new Error(`Check incomplete for ${url}`);
  }
  const overflowing = result.formate.filter((f) => f.seitlichesScrollen);
  for (const f of overflowing) {
    console.error(`${f.format} ${f.breite}x${f.hoehe}: content is ${f.inhaltsbreite}px wide`);
  }
  return overflowing.length === 0;
}

const ok = await checkPage('https://example.com');
process.exit(ok ? 0 : 1);
```

## Example: save the four images (Python)
```python
import os
import urllib.request
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("lamaschinerie/vier-formate-screenshot").call(
    run_input={"url": "https://example.com", "ganzeSeite": False, "wartezeitSekunden": 1}
)
result = client.dataset(run["defaultDatasetId"]).list_items().items[0]

for f in result["formate"]:
    urllib.request.urlretrieve(f["bildAdresse"], f["bildSchluessel"])
    print(f["format"], f["breite"], "x", f["hoehe"], "sideways scroll:", f["seitlichesScrollen"])
```

## Notes
- The page must be reachable from the public internet. Pages behind a login are captured as the login page.
- Test record and a real mobile image: [offers/vier-formate-screenshot](../offers/vier-formate-screenshot).
