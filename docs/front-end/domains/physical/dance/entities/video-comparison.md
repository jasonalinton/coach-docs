# Video Comparison

A Video Comparison lines up two videos (usually you and a teacher or performer) so they play in sync.

## Properties (`VideoComparison`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `userId` | int | Owner |
| `idVideoA` / `idVideoB` | int | The two videos |
| `idClipA` / `idClipB` | int? | Optional: compare two clips instead of whole videos |
| `offsetSeconds` | decimal(9,3) | B's time minus A's time at the shared play head |
| `audioSource` | enum | `A`, `B`, `Both` (left/right) |
| `createdAt` / `updatedAt` | datetime | Timestamps |

## Align Points (`VideoAlignPoint`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idVideoComparison` | int | Comparison |
| `secondsA` | decimal(9,3) | The beat in video A |
| `secondsB` | decimal(9,3) | The same beat in video B |
| `label` | string? | e.g. "Phrase start (1)" |
| `position` | int | Order |

With one align point the offset is constant. With several, playback can re-sync at each point when one dancer is a little faster than the other.

## Related Features

- [Compare Videos](../features/compare-videos)
