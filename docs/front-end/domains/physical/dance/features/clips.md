# Clips

A clip turns a section into something you practice: it loops, plays slower, and shows up from your todos.

## Pain Points Solved

- Practicing a hard eight counts means scrubbing back to the same spot over and over.
- Speed and loop settings are forgotten between practice sessions.
- Practice todos ("Drill the spin combo") don't open the right part of the right video.

## Creating a Clip

A clip is made from a section with one action. It starts with the section's label, times and moves. Its start and end can then be trimmed on their own.

A clip can also be created for a single move, so the move's page has a clear example.

## Practicing

- **Loop**: plays the clip a set number of times (or endlessly), with an optional countdown between loops. The loop count is visible.
- **Speed**: 0.25× to 1.25×, remembered per clip (default 0.75×).
- **Jump to**: the marks inside the clip are listed so you can jump to a specific moment.

## Linked Todos

A clip can be linked to one or more todos. Opening the clip from the todo starts it with its speed and loop settings, so a practice todo goes straight to practice.

## Data Model

- [Clip](../entities/clip): range, speed, loop count, pause
- `VideoClip_Todo` links to the Todo entity

## Related Features

- [Marks & Sections](./marks-and-sections)
- [Moves](./moves)
