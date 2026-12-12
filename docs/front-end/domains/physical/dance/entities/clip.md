# Clip

A Clip is a section turned into a practice unit. It remembers its own loop and speed settings and can be linked to todos.

## Properties (`VideoClip`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idDanceVideo` | int | Source video |
| `idVideoSection` | int? | Section it was created from. Null for a clip trimmed by hand |
| `label` | string | Defaults to the section label |
| `startSeconds` | decimal(9,3) | Copied from the section when created, then trimmable on its own |
| `endSeconds` | decimal(9,3) | End |
| `isForMove` | int? | `idDanceMove` when the clip exists specifically to show one move |
| `defaultSpeed` | decimal | Playback rate, default **0.75** |
| `loopCount` | int | Loops per practice run. 0 = endless. Default **10** |
| `pauseBetweenLoops` | int | Seconds of countdown between loops (0, 3, 5) |
| `createdAt` / `updatedAt` | datetime | Timestamps |

::: info Planned
Decide whether a clip keeps following its section when the section's marks move, or keeps its own copy. The prototype copies the times at creation.
:::

## Linked Todos (`VideoClip_Todo`)

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idVideoClip` | int | Clip |
| `idTodo` | int | Todo in the Planner |

Opening a clip from its todo plays it with the clip's speed and loop settings.

## Relationships

```
VideoClip
├── DanceVideo
├── VideoSection (optional)
├── DanceMove[] (via VideoClip_DanceMove, defaults to the section's moves)
└── Todo[]
```

## Related Features

- [Clips](../features/clips)
