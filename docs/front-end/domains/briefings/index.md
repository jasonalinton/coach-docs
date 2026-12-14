# Briefings

Briefings are how Coach gets you into the right mindset before a stretch of time, and how it helps you learn from that stretch once it's over. A **Briefing** opens a timeframe. A **De-briefing** closes it.

Mindset sits underneath every other domain. Nearly every time goals slip, a shift in mindset came first: a negative thought loop, an old insecurity resurfacing, or simply losing sight of why the work matters. Briefings exist to catch that early. Every day should start with getting aligned, mentally and subconsciously, so that everything is working toward the same thing.

Briefings live in their own standalone mobile app, **coach-briefing**, which reads from and writes to the Coach database.

## Mockups

Clickable mockups of the Day briefing and de-briefing flows are in Figma: the [Briefing page of the Planner file](https://www.figma.com/design/ZIcjKF0ivbNHfUlgmsZ1Bv/Planner?node-id=4459-1964), in the "Coach Briefings app — mockups" section. Open them in prototype mode to click through.

## Domain Purpose

- Start each timeframe aligned with your goals and the reasons behind them
- See how rested you actually are, and what affected it
- Get reminded of what you're grateful for, what to be mindful of, and how you've beaten the issues and insecurities that tend to come up
- Be guided into the right headspace by a spoken meditation built from your own data
- Close each timeframe with an honest analysis of how it went and what to change next time
- Turn what you learn in de-briefings into new issues, solutions and reminders for future briefings

## Timeframes

Briefings and de-briefings follow the [planner timeframes](/front-end/concepts/planner-and-timeframes). Day, Week, Month and Year are the main ones. Nothing about a briefing is hard-wired to a single timeframe: the content, the comparisons and the questions are all driven by whichever timeframe is selected.

| Timeframe | Briefing | De-briefing |
|---|---|---|
| **Day** | Morning, before the day starts | Evening, reviewing the day |
| **Week** | Start of the week | End of the week |
| **Month** | Start of the month | End of the month |
| **Year** | Start of the year | End of the year |

## AI Generation

Briefing and de-briefing content is written by AI from Coach data: goals, todos, points, sleep, food logs and blurbs. The AI also reads your writing to recognize issues, solutions, insecurities and reminders, including ones you never explicitly tagged.

## Features

| Feature | Description |
|---|---|
| [Briefing](./features/briefing) | The start-of-timeframe briefing |
| [De-briefing](./features/debriefing) | The end-of-timeframe analysis and reflection |
| [Rest Analysis](./features/rest-analysis) | Sleep, sleep debt, and how alcohol and THC affected rest |
| [Guided Meditation](./features/guided-meditation) | A spoken, AI-written meditation to get aligned |
| [Insecurity Busters](./features/insecurity-busters) | Quick reminders that snap you out of old insecurities |
| [Potential Issues](./features/potential-issues) | Issues likely to come up, paired with solutions and reminders |

## Entities

| Entity | Description |
|---|---|
| [Briefing](./entities/briefing) | A generated briefing or de-briefing for one timeframe period |
| [Sleep Session](./entities/sleep-session) | One night (or nap) of sleep, imported from Apple Health |
| [Substance Intake](./entities/substance-intake) | Alcohol and THC, derived from food logs |

## Related

- [Blurbs](/front-end/domains/blurbs/) — gratitude, answers, issues, solutions and insecurities are all stored as blurbs
- [Workout Briefing](/front-end/domains/physical/fitness/features/workout-briefing) — the fitness-specific briefing inside the main app
- [Goals & Skills](/front-end/concepts/goals-and-skills)
