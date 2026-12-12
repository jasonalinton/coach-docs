# Compare Videos

Watch two videos side by side, usually you and your teacher, lined up so the same beat plays at the same time.

## Pain Points Solved

- Switching between two videos to compare a move loses the timing.
- Two recordings of the same choreography rarely start at the same moment.
- Two soundtracks playing at once are confusing.

## Behavior

- Pick any two videos (or two clips).
- **Align**: set matching points in both (e.g. the "1" of a phrase). With one point the videos keep a fixed offset; with several, playback re-syncs at each point.
- **Nudge** either video by a frame to fine-tune the alignment.
- **Play both** together, with shared speed and loop.
- **Sound**: choose video A, video B, or both (one per ear).
- **Reset both**: return both videos to their aligned start.

## Data Model

- [Video Comparison](../entities/video-comparison): videos, offset, align points, audio source

## Related Features

- [Video Player](./video-player)
- [Clips](./clips)
