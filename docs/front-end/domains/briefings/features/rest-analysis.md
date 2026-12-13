# Rest Analysis

Rest Analysis shows how rested you really are going into a timeframe. It looks at how much you slept, whether that was enough, how much sleep debt has built up, and how alcohol and THC affected the quality of that rest.

## Pain Points Solved

- Hard to know whether a rough day is down to sleep without looking it up
- Sleep debt builds up over several nights and isn't visible night to night
- A full night after drinking or using THC looks fine on paper but isn't restful
- Sleep data sits in Apple Health and never makes it into Coach

## Sleep

| Measure | Description |
|---|---|
| **Total time asleep** | Time actually asleep, not just time in bed |
| **Enough sleep?** | Time asleep compared to the required hours in the user's [sleep requirement](../entities/sleep-session#sleep-requirement) |
| **Sleep debt** | The running shortfall of sleep against the requirement over recent nights |
| **Quality** | Deep sleep, time awake and time to fall asleep, when available |
| **Heart rate** | Waking and average heart rate, when available |

For a Day briefing this covers last night. For longer timeframes it covers the previous period: average sleep, nights short of the requirement, and how sleep debt trended.

## Effect of Alcohol and THC

Alcohol and THC both reduce how restful sleep is, so the analysis weighs sleep against what was consumed in the hours before bed. Sleep debt counts for more when it was built on nights with alcohol or THC. A night that was long enough but followed drinking is called out as less restful than it looks.

Intake is read from [Substance Intake](../entities/substance-intake), which is derived from food logs.

::: info Planned
The exact weighting is still to be tuned. The starting model is:

**Rest debt = sleep debt × (1 + alcohol factor + THC factor)**

Each factor grows with the amount consumed and how close to bedtime it was. The AI explains the effect in plain language rather than showing the formula.
:::

## Importing Sleep from Apple Health

The coach-briefing app reads sleep from Apple Health. For any night in the briefing's range that has no sleep session in the Coach database, the app copies it in from Apple Health before building the rest analysis. Nights already in the database are left as they are.

::: info Current Behavior
The API only has a file upload endpoint for sleep sessions (`Physical/UploadSleepSessiosn`), and no sleep is stored yet. The app will need endpoints to read sleep sessions for a date range and to save individual sessions.
:::

## Data Model

Reads [Sleep Session](../entities/sleep-session), the user's sleep requirement, and [Substance Intake](../entities/substance-intake).

## Related Features

- [Briefing](./briefing) — opens with the rest analysis
- [De-briefing](./debriefing)
