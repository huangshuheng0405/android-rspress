# Slider

Numeric drag bar. `valueRange` controls the range and `steps` controls discrete stops.

## Basic usage

```kotlin
var volume by rememberSaveable { mutableFloatStateOf(0.5f) }

Slider(
    value = volume,
    onValueChange = { volume = it },
    valueRange = 0f..100f
)
```

## Common properties

| Property                | Description                                                |
| ----------------------- | ---------------------------------------------------------- |
| `value`                 | Current value                                              |
| `onValueChange`         | Drag callback, required                                    |
| `valueRange`            | Value range, default `0f..1f`                              |
| `steps`                 | Intermediate stops (>0 discrete, 0 continuous); e.g. 4 gives 6 stops from 0 to 100 |
| `onValueChangeFinished` | Callback when released; good place to save / request       |
| `enabled`               | Disabled state                                             |
| `colors`                | `SliderDefaults.colors(thumbColor = ..., activeTrackColor = ...)` |

## Displaying the value

```kotlin
var value by rememberSaveable { mutableFloatStateOf(20f) }

Column {
    Text("Value: ${value.toInt()}")
    Slider(
        value = value,
        onValueChange = { value = it },
        valueRange = 0f..100f,
        steps = 4          // 0/20/40/60/80/100, six stops
    )
}
```

## Common pitfalls

**1. `value` outside `valueRange`**: value must be within range, otherwise an exception is thrown.

**2. Requesting on every drag**: `onValueChange` fires throughout the drag; put network requests in `onValueChangeFinished`.
