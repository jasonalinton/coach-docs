# Sleep Session Entity

A Sleep Session is one period of sleep. Sessions are copied from Apple Health by the coach-briefing app when they aren't already in the Coach database.

## Properties

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `idIteration` | int? | Iteration this session belongs to (for example, a sleep todo's iteration) |
| `date` | datetime | The date the sleep is counted for |
| `timeInBed` | datetime? | Got into bed |
| `timeOutBed` | datetime? | Got out of bed |
| `timeAsleep` | datetime? | Fell asleep |
| `timeAwake` | datetime? | Woke up |
| `duration` | time? | Total time in bed |
| `durationAsleep` | time? | Total time asleep |
| `durationFallingAsleep` | time? | Time taken to fall asleep |
| `durationQualitySleep` | time? | Time in quality sleep |
| `durationDeepSleep` | time? | Time in deep sleep |
| `durationAwake` | time? | Time awake during the session |
| `wakingHeartRate` | double? | Heart rate on waking |
| `averageHeartRate` | double? | Average heart rate during sleep |
| `json` | string? | Raw source data |

## Sleep Requirement

The required amount of sleep, used to decide whether a night was enough and to calculate sleep debt.

| Property | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `bedtime` | time? | Target bedtime |
| `awaketime` | time? | Target wake time |
| `requiredSleepHours` | double? | Hours of sleep needed per night |

## Notes

- `date` is the day the sleep counts toward, which is the morning it ends.
- A session is only imported from Apple Health if no session already exists for that date.
- Apple Health stages (core, deep, REM, awake) map onto the duration fields. The full Apple Health sample is kept in `json`.

::: info Current Behavior
The tables exist but no sleep is stored yet. The only endpoint is a file upload (`Physical/UploadSleepSessiosn`).
:::

::: info Planned
Endpoints needed by the app:
- Get sleep sessions for a date range
- Save a sleep session (used by the Apple Health import)
- Get the current sleep requirement
:::

## Relationships

```
SleepSession
└── Iteration (optional)
```

## Related Features

- [Rest Analysis](../features/rest-analysis)
