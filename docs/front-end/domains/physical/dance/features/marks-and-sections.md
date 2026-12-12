# Marks & Sections

Marks are notes pinned to a moment in a video. A section is a range between two marks.

## Pain Points Solved

- Notes from a lesson end up in OneNote, disconnected from the moment in the video they describe.
- It's hard to remember which part of a routine has which moves, or what to focus on in each part.
- Copying notes from OneNote loses their formatting.
- There's no way to see, across all videos, every place a move was worked on.

## Marks

A mark is created at the playhead (from any player size, including fullscreen). It has:

- **Timestamp**, adjustable afterward
- **Label**, a short title
- **Notes** in a rich-text editor. Text pasted from OneNote keeps its formatting (bold, colors, highlights, lists, tables)
- **Blurbs** linked to the mark
- **Dance Moves** that happen at that moment
- **Tags**, such as "Needs work" or "Lesson 12"
- A **flag** for difficult spots

Clicking a mark jumps to it. Marks can be filtered by move, tag or flag.

## Sections (Ranges)

A section is **two marks linked together**: an in-mark and an out-mark. It can be created by:

- Starting a range at one moment and finishing it at another, or
- Linking two existing marks.

Because the section is made of marks, dragging either mark changes the section. Each section:

- Gets its own color on the timeline
- Shows the **moves being worked on** in that part
- Has its own **tags**, which apply to the whole range
- Has notes and blurbs
- Can be **looped** while practicing
- Can become a **clip**

Sections can be back to back (sharing a mark) or overlap.

## Data Model

- [Mark & Section](../entities/mark-and-section)
- [Dance Move](../entities/dance-move) tags
- [Blurb](/front-end/domains/blurbs/entities/blurb) via new mappings

## Related Features

- [Video Player](./video-player)
- [Clips](./clips)
- [Moves](./moves)
