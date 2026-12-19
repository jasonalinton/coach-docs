# Dance Video

A Dance Video is a video in the dance journal. The file itself is a **MediaAsset** (upload or link, with poster and processing status). The Dance Video adds what the journal needs: its type, privacy, where the original lives, and everything marked on it.

## Properties

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `userId` | int | Owner |
| `idMediaAsset` | int? | The stored or linked file. Null when the video only exists on a device (iCloud path, see Location) |
| `title` | string | Display title |
| `type` | enum | `Inspirational`, `MeDancing`, `Lesson`, `WarmUp` |
| `isPrivateLesson` | bool | Only for `MeDancing`. Also lists the video under Lessons |
| `teacher` | string? | Teacher's name, for lessons and private lessons |
| `lessonNumber` | string? | e.g. "12" |
| `isPrivate` | bool | Only the owner can see the video, its marks and notes. Default **true** |
| `locationKind` | enum | `Upload`, `ICloud`, `Url` |
| `iCloudPath` | string? | Path inside iCloud Drive, e.g. `Dance/Lessons/2026-12-10 Ana.mov` |
| `url` | string? | For `Url` videos |
| `recordedAt` | datetime? | When it was filmed |
| `durationSeconds` | decimal | Copied from the media once known |
| `tempoBpm` | decimal? | Music tempo, used for counts (e.g. 180 for salsa) |
| `firstBeatMs` | int? | Time of the first "1" in the music. Counts start here: count = floor((positionMs − firstBeatMs) × tempoBpm ÷ 60000) mod 8 + 1 |
| `createdAt` / `updatedAt` | datetime | Timestamps |

## Location

A video can live in three places:

| Kind | Source | Notes |
|---|---|---|
| **Upload** | `MediaAsset` in Blob Storage | Plays everywhere |
| **iCloud** | `iCloudPath` | The file stays in iCloud Drive. Each device maps the iCloud root to its own local folder (see below) |
| **URL** | `url` | A web link. `MediaAsset.CreateLink` can also save a copy so the link can't rot |

### Device Path Mapping

`DanceVideo_DeviceLocation` stores how each device reaches the iCloud file:

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceVideo` | int | Video |
| `deviceName` | string | e.g. "MacBook Pro", "iPhone" |
| `path` | string | Full local path on that device, e.g. `~/Library/Mobile Documents/com~apple~CloudDocs/Dance/Lessons` |

::: info Planned
Mapping could be per root folder instead of per video (map `iCloud Drive/Dance` once per device, then every video under it resolves). Per-folder mapping is simpler to maintain and is the recommended direction.
:::

## Relationships

```
Dance Video
├── User (owner)
├── MediaAsset (optional)
├── DeviceLocation[]
├── VideoMark[]
├── VideoSection[]
├── VideoClip[]
├── Blurb[] (via Blurb_DanceVideo)
└── VideoComparison[] (as video A or B)
```

## Related Features

- [Video Library](../features/video-library)
- [Video Player](../features/video-player)
