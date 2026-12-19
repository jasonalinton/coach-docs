# Mark & Section

A **Mark** is a point on a video's timeline. A **Section** is a range made of **two marks mapped together**: an in-mark and an out-mark. Because a section points at marks rather than storing its own times, moving either mark moves the section.

## Mark Properties (`VideoMark`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceVideo` | int | Video the mark belongs to |
| `seconds` | decimal(9,3) | Timestamp, millisecond precision |
| `label` | string | Short label, e.g. "Lost frame here" |
| `notesHtml` | string? | Rich-text notes. Keeps formatting pasted from OneNote and similar apps (sanitized HTML) |
| `isFlagged` | bool | Marks a difficult spot |
| `createdAt` / `updatedAt` | datetime | Timestamps |

## Section Properties (`VideoSection`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceVideo` | int | Video |
| `idMarkIn` | int | Start mark |
| `idMarkOut` | int | End mark. Must be later than the in-mark |
| `label` | string | e.g. "Spin combo" |
| `colorIndex` | int | Lane color, assigned in order |
| `notesHtml` | string? | Rich-text notes |
| `createdAt` / `updatedAt` | datetime | Timestamps |

## Tags and Moves

Both marks and sections carry:

- **Dance Moves**: `VideoMark_DanceMove`, `VideoSection_DanceMove`
- **Tags**: free-form labels such as "Needs work" or "Lesson 12" (`VideoTag` plus `VideoMark_Tag` / `VideoSection_Tag`)
- **Blurbs**: `Blurb_VideoMark`, `Blurb_VideoSection`

## Constraints

- Deleting a mark that a section uses deletes the section (the prototype does this), or asks first.
- A mark can be the in-mark of one section and the out-mark of another, so back-to-back sections share a boundary.
- Sections may overlap; the lane shows overlapping sections on separate rows.

## Notes HTML

Pasted HTML is cleaned to an allow-list: `b strong i em u s ul ol li p br span mark a h1–h4 table tr td th`. Only these inline styles are kept: `font-weight`, `font-style`, `text-decoration`, `color`, `background-color`. Links must be `http(s)`.

## Relationships

```
VideoMark
├── DanceVideo
├── DanceMove[]
├── Tag[]
└── Blurb[]

VideoSection
├── DanceVideo
├── VideoMark (in)
├── VideoMark (out)
├── DanceMove[]
├── Tag[]
├── Blurb[]
└── VideoClip[]
```

## Related Features

- [Marks & Sections](../features/marks-and-sections)
