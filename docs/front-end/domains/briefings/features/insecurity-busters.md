# Insecurity Busters

Insecurity Busters are quick reminders for insecurities you've long since overcome but still get hung up on. Each one pairs the insecurity with the simple thought that helps you move on.

## Pain Points Solved

- Old insecurities resurface out of nowhere and pull focus off goals
- The thing that gets you past it is usually simple, but hard to remember in the moment
- Working through the same insecurity from scratch every time wastes energy

## Example

| Insecurity | Reminder |
|---|---|
| I haven't dated much or had many girlfriends | It's not because there's something wrong with me. Finding a girlfriend has never been my top priority, and I've spent most of my free time as an adult working on my project. |

## Where They Come From

- **Tagged blurbs** — `Insecurity` blurbs, paired with the `Reminder` or `Solution` blurbs that answer them
- **Other writing** — the AI also reads journals, briefings, de-briefing answers and other blurbs to find insecurities you wrote about and what helped, even when they weren't tagged. Found ones are suggested for you to confirm, and confirming saves them as `Insecurity` and `Reminder` blurbs

## When They're Shown

A briefing shows the busters that are most relevant right now: ones you've written about recently, ones connected to goals in focus, or ones that tend to come up in situations on the schedule. It doesn't show the full list every time.

## Data Model

Stored as [blurbs](/front-end/domains/blurbs/entities/blurb): an `Insecurity` blurb and its `Reminder` or `Solution` blurb.

::: info Planned
How an insecurity blurb is linked to its reminder is not decided yet. It could use blurb sequencing (parent/previous) or a blurb-to-blurb mapping.
:::

## Related Features

- [Potential Issues](./potential-issues) — the same idea, for issues instead of insecurities
- [Briefing](./briefing)
