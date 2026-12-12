# Dance

The Dance domain is a dance journal: a place to collect the videos you learn from, mark them up while you practice, and track how your moves improve over time. It sits under Physical next to Fitness, and the first part to be built is the **video tool**.

## Design References

| Reference | Link |
|---|---|
| Figma mockups (9 screens) | [Planner file, Dance page](https://www.figma.com/design/ZIcjKF0ivbNHfUlgmsZ1Bv/Planner?node-id=4368-22715) |
| Clickable prototype | [Dance Journal video tool](https://claude.ai/artifact/6wTyPWwutYRnWJC537fS1x) |

## Domain Structure

A **Dance Video** wraps a stored or linked video (a [MediaAsset](#relationship-to-existing-entities)). While watching, you drop **Marks** on the timeline. Two marks linked together make a **Section** (a range), and a section can be cut into a **Clip** that loops at its own speed and can be attached to todos. Marks, sections and clips are tagged with **Dance Moves** from a global move library, so each move page can show every video, clip and mark that includes it. Two videos can be lined up side by side in a **Video Comparison**.

```
Dance Video ──┬── Mark (point)
              ├── Section (= in-mark + out-mark)
              │     └── Clip
              └── Video Comparison (A/B)
Dance Move ◄── tagged on Marks, Sections, Clips
```

## Key Concepts

### Video Types
Every video has one type: **Inspirational**, **Me Dancing**, **Lesson** or **Warm-up**. A *Me Dancing* video can also be flagged as a **private lesson**, which makes it show up under Lessons too, with the teacher and lesson number.

### Marks and Sections
A mark is a timestamp with a label, notes, blurbs, moves and tags. A section is not a separate kind of timestamp: it is two marks mapped together, so moving either mark moves the section. Sections show which moves are being worked on in each part of the video.

### Clips for Practice
A clip is a section turned into a practice unit: it loops, plays at a set speed, has jump-to points (the marks inside it), and can be linked to todos in the Planner.

### Moves and Proficiency
Dance Moves are a global library, like [Exercise](/front-end/domains/physical/fitness/entities/exercise) is for Fitness. Each move has a thumbnail, terminology and a proficiency rating over time.

## Relationship to Existing Entities

| Existing entity | How Dance uses it |
|---|---|
| **MediaAsset** | The video file itself. Uploads, links, posters and processing status are already handled by the media pipeline. A Dance Video adds dance-specific data on top. |
| [Blurb](/front-end/domains/blurbs/entities/blurb) | Blurbs on marks, sections and videos, through new Blurb mappings |
| **Todo** | Clips link to todos (e.g. "Practice spin combo ×10 at 0.75×") |
| [Goals & Skills](/front-end/concepts/goals-and-skills) | A dance skill is a Goal with a skill type, the same way fitness skills are |

::: info Planned
Later parts of the Dance domain from the original notes: Routines & Combinations (breakdown into steps, sections and moves), Warm-ups that practice specific moves, Growth (clips that show progress, time-lapse), Style influences, Traveling (where you travel on the floor), Focus reminders, a learning Process, and Across-the-floor routine generation. "Routine" here means choreography and must not be confused with the Planner's Routines.
:::

## Pages

- Entities: [Dance Video](./entities/dance-video), [Mark & Section](./entities/mark-and-section), [Clip](./entities/clip), [Dance Move](./entities/dance-move), [Video Comparison](./entities/video-comparison)
- Features: [Video Player](./features/video-player), [Marks & Sections](./features/marks-and-sections), [Clips](./features/clips), [Compare Videos](./features/compare-videos), [Moves](./features/moves), [Video Library](./features/video-library)
- [Components](./components/)
