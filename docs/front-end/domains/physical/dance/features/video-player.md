# Video Player

The player is built for studying movement, not just watching: moving through a video by feel on the trackpad, stopping on exact frames, and switching size without losing your place.

## Pain Points Solved

- Normal players make it hard to find the exact frame where a step goes wrong.
- Dragging a tiny scrubber is imprecise; arrow keys jump too far.
- It's awkward to keep a video visible while taking notes or practicing.
- Scrubbing sometimes should keep the music going and sometimes shouldn't.

## Three Sizes

| Size | Use |
|---|---|
| **Large** | Default. Video with the marks and notes alongside |
| **Fullscreen** | Practice view. Marks remain reachable, and new marks can be added without leaving fullscreen |
| **Pop out** | A small floating player that stays on top while the rest of the app (or the notes) is used |

Switching size keeps the playhead, speed and loop state.

## Trackpad Seeking

A horizontal two-finger swipe moves through the video. Short swipes move by frames; longer swipes move faster. While seeking, the current time is shown.

The user chooses what happens while seeking:

- **Stay paused**: the video stops while you seek and stays paused after. Good for analyzing frames.
- **Keep playing**: playback continues from the new spot. Good for jumping around while practicing.

Seek sensitivity is adjustable.

## Keyboard

The **spacebar always toggles play/pause**, whatever the seeking mode.

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | Back / forward 5 seconds |
| , / . | Back / forward one frame |
| M | Add a mark at the playhead |
| R | Start a range; press again to finish it |
| [ / ] | Set section in / out |
| L | Loop the current section |
| F | Fullscreen |
| P | Pop out |
| Esc | Leave fullscreen or close a popover |

## Speed and Counts

Playback speed can be set from 0.25× to 2×. If the video has a tempo, the player can show the current count (1–8) so you know where you are in the music.

## Data Model

- [Dance Video](../entities/dance-video): duration, tempo, location
- Player settings (size, seek mode, sensitivity, last speed) are per-user preferences, not per-video data.

## Related Features

- [Marks & Sections](./marks-and-sections)
- [Clips](./clips)
