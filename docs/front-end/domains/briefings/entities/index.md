# Briefings Entities

| Entity | Description |
|---|---|
| [Briefing](./briefing) | A generated briefing or de-briefing for one timeframe period |
| [Sleep Session](./sleep-session) | One sleep period, imported from Apple Health when missing |
| [Substance Intake](./substance-intake) | Alcohol and THC consumption, derived from food logs |

Most of what a briefing shows is not stored in briefing-specific tables. It is read from existing entities (goals, todos, repeats, iterations, food logs) and from [blurbs](/front-end/domains/blurbs/entities/blurb). What the user writes during a briefing or de-briefing is saved back as blurbs.
