# Dance Move

A Dance Move is a move in the global move library, shared across all videos. It plays the same role for Dance that [Exercise](/front-end/domains/physical/fitness/entities/exercise) plays for Fitness.

## Properties (`DanceMove`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `name` | string | e.g. "Inside turn" |
| `category` | enum/string | Turns, Footwork, Partnerwork, Shines, Styling |
| `style` | string? | Dance style, e.g. "Salsa On2" |
| `idThumbnailMedia` | int? | Thumbnail as a MediaAsset: picture, GIF or video |
| `thumbnailKind` | enum | `Picture`, `Gif`, `Video` |
| `isFocus` | bool | On the user's current focus list |
| `createdAt` / `updatedAt` | datetime | Timestamps |

## Terminology (`DanceMoveTerm`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceMove` | int | Move |
| `term` | string | e.g. "Vuelta interior", "Prep", "Spot" |
| `definition` | string | Short explanation |

## Proficiency (`DanceMoveRating`)

Ratings are stored over time so the move page can show growth.

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceMove` | int | Move |
| `rating` | int | 1–5 |
| `whatsGood` | string? | What's going well |
| `needsWork` | string? | What to improve |
| `ratedAt` | datetime | When |

## Derived Lists

These are queries, not stored lists:

| List | Source |
|---|---|
| Clips for this move | `VideoClip.isForMove = id` |
| Clips that include it | `VideoClip_DanceMove` |
| Videos that include it | Videos with a mark or section tagged with the move |
| Marks tagged with it | `VideoMark_DanceMove` |

## Related Features

- [Moves](../features/moves)
