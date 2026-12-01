# Example: Branded Slide Video Maker

## Input
The example input of the listing:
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
`brandName` and `footerText` are optional. `format` sets the shape: vertical 9:16 (1080x1920), portrait 4:5 (1080x1350) or square 1:1 (1080x1080).

## Output
One MP4 file made from your title, slides and closing line, in your colours. It is saved as `video.mp4` in the run's key-value store; the dataset item carries its address in `videoUrl`. Bad input or a failed render fails the run, and nothing is charged.
