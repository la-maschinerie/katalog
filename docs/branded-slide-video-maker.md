# Branded Slide Video Maker: short MP4 from slide texts

Turn a title, a few slides and a closing line into a short MP4 in your brand colours, for Reels, Shorts and TikTok. No AI, no login, no extra keys.

- Apify actor: `lamaschinerie/branded-slide-video-maker` · https://apify.com/lamaschinerie/branded-slide-video-maker
- Price: 0.10 USD per rendered video, plus 0.00001 USD per dataset item. Runs that stop because of an input problem are not charged.
- Setup and token: [getting-started.md](getting-started.md)

## Input
```json
{
  "title": "Three steps to a tidy desk",
  "slides": [
    { "headline": "Clear the surface.", "body": "Take everything off. Only put back what you use daily." },
    { "headline": "Give each thing a home.", "body": "Cables in one box, pens in one cup." },
    { "headline": "Reset every Friday.", "body": "Five minutes at the end of the week keeps it that way." }
  ],
  "outro": "Try it this week.",
  "brandName": "Example Studio",
  "footerText": "example.com",
  "format": "vertical",
  "backgroundColor": "#14161a",
  "textColor": "#f4f1ea",
  "accentColor": "#e8b04a"
}
```

| Field | Required | Meaning |
|---|---|---|
| `title` | yes | First screen of the video, up to 80 characters. |
| `slides` | yes | Up to 10 slides, each with `headline` (required, up to 80 characters) and `body` (up to 200 characters). |
| `outro` | yes | Closing line, up to 80 characters. |
| `brandName` | no | Up to 40 characters. |
| `footerText` | no | Shown under the closing line, up to 60 characters. |
| `format` | no | `vertical` 9:16 (1080x1920, default), `portrait` 4:5 (1080x1350) or `square` 1:1 (1080x1080). |
| `backgroundColor`, `textColor`, `accentColor` | no | Your colours as hex values. Defaults `#14161a`, `#f4f1ea`, `#e8b04a`. |

## Output
The video is saved as `video.mp4` in the run's key-value store. The dataset item carries its address in `videoUrl`. Bad input or a failed render fails the run, and nothing is charged.

## Example: render and download (Python)
```python
import os
import urllib.request
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("lamaschinerie/branded-slide-video-maker").call(
    run_input={
        "title": "Three steps to a tidy desk",
        "slides": [
            {"headline": "Clear the surface.", "body": "Take everything off. Only put back what you use daily."},
            {"headline": "Give each thing a home.", "body": "Cables in one box, pens in one cup."},
        ],
        "outro": "Try it this week.",
        "format": "square",
        "backgroundColor": "#14161a",
        "textColor": "#f4f1ea",
        "accentColor": "#e8b04a",
    }
)

if run["status"] != "SUCCEEDED":
    raise SystemExit(f"Render failed: {run['status']}")

item = client.dataset(run["defaultDatasetId"]).list_items().items[0]
urllib.request.urlretrieve(item["videoUrl"], "video.mp4")
```

## Example: render (JavaScript)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('lamaschinerie/branded-slide-video-maker').call({
  title: 'Three steps to a tidy desk',
  slides: [{ headline: 'Clear the surface.', body: 'Take everything off.' }],
  outro: 'Try it this week.',
  format: 'vertical',
  backgroundColor: '#14161a',
  textColor: '#f4f1ea',
  accentColor: '#e8b04a',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0].videoUrl);
```

## Notes
- Test record: [offers/branded-slide-video-maker](../offers/branded-slide-video-maker).
