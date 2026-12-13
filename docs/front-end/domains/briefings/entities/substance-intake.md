# Substance Intake Entity

Substance Intake is alcohol and THC consumption, used by [Rest Analysis](../features/rest-analysis). It is not its own table. It is derived from food logs, because alcohol and THC are logged as food items.

## How It's Derived

### Alcohol

Alcohol is logged as a food item in a meal.

| Source | Meaning |
|---|---|
| The food item's alcohol nutrient | Alcohol percentage (ABV) |
| The logged `grams` amount | **Fluid ounces**, not grams |

Standard drinks = fl oz × ABV ÷ 0.6 (one US standard drink is 0.6 fl oz of pure alcohol).

### THC

THC is logged as its own food item. Each logged entry counts as one use, with the amount taken from the logged quantity.

## Derived Properties

| Property | Type | Description |
|---|---|---|
| `datetime` | datetime | When it was consumed (from the meal) |
| `substance` | enum | `Alcohol` or `THC` |
| `amount` | double | Fluid ounces for alcohol, logged quantity for THC |
| `abv` | double? | Alcohol percentage, alcohol only |
| `standardDrinks` | double? | Alcohol only |
| `hoursBeforeSleep` | double? | Time between consumption and the next sleep session |

## Notes

- Which food items count as alcohol is decided by whether they have an alcohol nutrient. The THC food item is identified by id.
- Because `grams` means fl oz for alcohol, it must not be used as a weight anywhere in the analysis.

::: info Current Behavior
Treating alcohol and THC as food items is a workaround. A dedicated substance log may replace it later.
:::

## Related Features

- [Rest Analysis](../features/rest-analysis)
