# Potential Issues

Potential Issues are problems likely to come up during a timeframe, each paired with a way through it. They come from issues and solutions you've written about over time, and from patterns the AI notices.

## Pain Points Solved

- The same problems come back, and the fix gets forgotten between times
- What eased an issue before is rarely at hand when it comes up again
- Issues are easier to handle when they're expected

## Pairings

| Pairing | Description |
|---|---|
| **Issue → Solution** | Something that solves the issue |
| **Issue → Reminder** | Something that has eased your mind or made the issue easier to deal with in the past, even if it doesn't solve it |

## Where They Come From

- **Tagged blurbs** — `Issue`, `Solution` and `Reminder` blurbs written over time
- **Other writing** — the AI reads journals, briefings and other blurbs for issues and what helped, even when untagged
- **De-briefings** — answers about what got in the way or what helped are the main source of new issues and solutions. See [De-briefing](./debriefing#finding-issues-and-solutions)

## When They're Shown

The AI decides which issues are likely for the timeframe:

- Issues you mention in the briefing or de-briefing
- Issues connected to goals or todos planned for the period
- Issues it senses coming from recent writing, rest, or the schedule (for example, low rest before a demanding day)

Each one is shown with its solution or reminder.

## Data Model

Stored as [blurbs](/front-end/domains/blurbs/entities/blurb) of type `Issue`, `Solution` and `Reminder`.

## Related Features

- [Insecurity Busters](./insecurity-busters)
- [De-briefing](./debriefing)
- [Briefing](./briefing)
