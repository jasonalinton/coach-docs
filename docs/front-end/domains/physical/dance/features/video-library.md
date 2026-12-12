# Video Library

The library is where every dance video lives: inspiration, videos of yourself, lessons and warm-ups.

## Pain Points Solved

- Dance videos are scattered across the camera roll, iCloud folders, Instagram saves and YouTube links.
- Private lesson recordings get lost among other "me dancing" clips.
- The same iCloud video has a different path on the Mac and the phone, so links break.
- Some videos (lessons, practice) should never be visible to anyone else.

## Adding a Video

A video can be added three ways:

1. **Upload** a file (stored through the existing media pipeline).
2. **Point at an iCloud file**, which stays in iCloud Drive and is resolved on each device through its path mapping.
3. **Paste a URL**.

When adding, the user picks the **type**: Inspirational, Me Dancing, Lesson or Warm-up. A Me Dancing video can be flagged as a **private lesson**, with the teacher and lesson number; it then also appears under Lessons.

New videos are **private** by default. Privacy can be changed at any time.

## Browsing

- Filter by type, including a "Private lessons" filter.
- Search by title, teacher, move or tag.
- Each video shows its duration, type, privacy and how many marks and clips it has, so it's clear which videos have been worked on.

## Device Paths

For iCloud videos, each device stores where it reaches the iCloud folder. If a device has no mapping yet, opening the video asks for it once.

::: info Planned
Map whole folders instead of single files, so one mapping per device covers every video under it.
:::

## Data Model

- [Dance Video](../entities/dance-video): type, private lesson, privacy, location, device paths
- MediaAsset: the stored file, poster and processing status

## Related Features

- [Video Player](./video-player)
- [Moves](./moves)
