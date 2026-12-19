# Entities

| Entity | What it is |
|---|---|
| [Dance Video](./dance-video) | A video in the dance journal: type, privacy, location, and a link to its MediaAsset |
| [Mark & Section](./mark-and-section) | A timestamp on a video, and a range made of two marks |
| [Clip](./clip) | A practice unit cut from a section, with loop and speed settings |
| [Dance Move](./dance-move) | A move in the global move library, with terminology and proficiency |
| [Video Comparison](./video-comparison) | Two videos lined up on shared align points |

## Proposed Tables

Naming follows the existing join tables (e.g. `Todo_MediaAsset`).

| Table | Purpose |
|---|---|
| `DanceVideo` | One row per video; FK to `MediaAsset` |
| `DanceVideo_DeviceLocation` | Per-device file path for iCloud videos |
| `VideoMark` | Point marks on a video |
| `VideoSection` | Ranges: `idMarkIn` + `idMarkOut` |
| `VideoClip` | Clips cut from sections |
| `VideoClip_Todo` | Todos linked to a clip |
| `DanceMove` | Global move library |
| `DanceMoveTerm` | Terminology for a move |
| `DanceMoveRating` | Proficiency ratings over time |
| `VideoMark_DanceMove`, `VideoSection_DanceMove`, `VideoClip_DanceMove` | Move tags |
| `VideoTag`, `VideoMark_Tag`, `VideoSection_Tag` | Free-form tags |
| `VideoComparison`, `VideoAlignPoint` | Side-by-side comparisons |
| `Blurb_VideoMark`, `Blurb_VideoSection`, `Blurb_DanceVideo` | New Blurb mappings |
