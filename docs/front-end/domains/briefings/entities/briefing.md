# Briefing Entity

A Briefing is the generated briefing or de-briefing for one timeframe period, such as the Day briefing for December 14 or the Week de-briefing for the week of December 7. It stores what the AI generated so it can be revisited later. What the user writes is stored separately as blurbs.

::: info Planned
There is no `Briefing` table yet. Today, briefing notes in the web planner are stored as blurbs mapped through `BriefingBlurb` (see [Existing: BriefingBlurb](#existing-briefingblurb)). This entity is proposed for the generated content.
:::

## Properties

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `userId` | int | Owner |
| `kind` | enum | `Briefing` or `DeBriefing` |
| `idTimeframe` | int | Timeframe type (Day, Week, Month, Year, ...) |
| `periodStart` | datetime | Start of the period the briefing covers |
| `periodEnd` | datetime | End of the period |
| `content` | json | Generated sections (rest analysis, goals, mindfulness, issues, analysis, questions) |
| `meditationScript` | string? | The generated meditation script |
| `meditationAudioUrl` | string? | The generated meditation audio |
| `generatedAt` | datetime | When the content was generated |
| `completedAt` | datetime? | When the user finished going through it |
| `createdAt` | datetime | Record creation timestamp |
| `updatedAt` | datetime | Last update timestamp |

## Notes

- There is one Briefing and one De-briefing per timeframe period. Regenerating replaces `content` rather than adding a new record.
- `periodStart` follows the same rule as the web planner's `briefingDatetime`: it is the start of the period, not when the briefing was opened.

## Existing: BriefingBlurb

`BriefingBlurb` already maps blurbs to a timeframe period. The new app reuses it for gratitude items, de-briefing answers and any other writing done during a briefing.

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idBlurb` | int | The blurb |
| `idTimeframe` | int | Timeframe type |
| `idMetric` | int? | Optional metric (Physical, Emotional, Mental, Social, Financial) |
| `datetime` | datetime? | Start of the period the blurb is filed under |
| `positionBlurb` | int? | Order within the briefing |

## Blurb Types Used

| Type | Used for |
|---|---|
| `Reason` | Why a goal matters |
| `Advice` | How to be successful |
| `MeasureOfSuccess` | What success looks like for a goal |
| `Question` / `Answer` | De-briefing questions and answers |
| `Insecurity` | Insecurity busters |
| `Reminder` | What has eased an issue or insecurity |
| `Issue` / `Solution` | Potential issues |
| `Gratitude` | Gratitude items from the daily briefing |
| `Briefing` / `DeBriefing` | Free writing during a briefing or de-briefing |

Blurbs of these types are read with `Blurb/GetBlurbsOfTypes`, which matches a blurb's primary type or any of its type tags.

::: info Planned
`Solution` (231) and `Gratitude` (232) are new types on the `feature/briefing-data` branch of the API, and need a migration that adds them to the `type` table. `Solution` was previously 185 in the enum, which is actually the Todo Mapping Type parent.
:::

## Relationships

```
Briefing
├── User (owner)
├── Timeframe (type)
└── Blurbs (0 or more, via BriefingBlurb on the same timeframe and period)
    ├── Gratitude
    ├── Answers → Questions
    └── Issues / Solutions / Reminders found in the de-briefing
```

## Related Features

- [Briefing](../features/briefing)
- [De-briefing](../features/debriefing)
