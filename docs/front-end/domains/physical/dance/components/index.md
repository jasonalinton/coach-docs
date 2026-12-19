# Components

::: info Planned
None of these components exist yet. The list follows the [Figma mockups](https://www.figma.com/design/ZIcjKF0ivbNHfUlgmsZ1Bv/Planner?node-id=4368-22715) and the [clickable prototype](https://claude.ai/artifact/6wTyPWwutYRnWJC537fS1x). Props, emits and stores will be filled in once the components are built.
:::

| Component | Implements | Notes |
|---|---|---|
| `DanceVideoPlayer` | [Video Player](../features/video-player) | Owns size (large / fullscreen / pop out), wheel seeking, shortcuts |
| `VideoScrubber` | Video Player, [Marks & Sections](../features/marks-and-sections) | Timeline with mark pins and a section lane |
| `MarkInspector` | Marks & Sections | Tabs for marks, sections and clips, and the detail pane |
| `RichNotesEditor` | Marks & Sections | Contenteditable with a paste sanitizer that keeps OneNote formatting |
| `MovePicker` / `TagPicker` | Marks & Sections, Clips | Autocomplete chips |
| `ClipPlayer` | [Clips](../features/clips) | Loop counter, speed, jump-to list, linked todos |
| `VideoDetailsModal` | [Video Library](../features/video-library) | Type, private lesson, privacy, location, device paths |
| `VideoLibrary` / `DanceVideoCard` | Video Library | Grid with type filter |
| `CompareView` | [Compare Videos](../features/compare-videos) | Two players, align points, audio source |
| `MoveLibrary` / `DanceMoveCard` / `DanceMovePage` | [Moves](../features/moves) | |

## Implementation Notes

- **Store**: a `danceStore` (Pinia) holding the open video, its marks, sections and clips, plus player preferences.
- **API**: controllers follow the existing `postEndpoint(controller, method, body)` pattern, e.g. `DanceVideo/Get`, `VideoMark/Save`, `VideoSection/Save`, `VideoClip/Save`, `DanceMove/Search`.
- **Media**: playback URLs and posters come from the existing MediaAsset pipeline and its SignalR updates.
- **Mobile**: coach-mobile (Expo) can share the same API. Trackpad seeking becomes a horizontal pan gesture, and pop out maps to picture-in-picture.
