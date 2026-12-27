# RadioButton

For single-choice scenarios; manage a group's selected value with one `String`/enum/Int, not a bunch of booleans.

## Basic usage

```kotlin
val options = listOf("Male", "Female", "Prefer not to say")
var selected by rememberSaveable { mutableStateOf("Male") }

options.forEach { option ->
    Row(verticalAlignment = Alignment.CenterVertically) {
        RadioButton(
            selected = option == selected,
            onClick = { selected = option }
        )
        Text(option)
    }
}
```

## Common properties

| Property   | Description                                              |
| ---------- | -------------------------------------------------------- |
| `selected` | Whether selected                                         |
| `onClick`  | Click callback, required; note it is `onClick`, not `onCheckedChange` |
| `enabled`  | Disabled state                                           |
| `colors`   | `RadioButtonDefaults.colors(selectedColor = ..., unselectedColor = ...)` |

## Common pitfalls

**1. Mixing up with Checkbox**: RadioButton for mutually exclusive single choice, Checkbox for independent multi-select; don't swap them.

**2. Wrong callback name**: RadioButton uses `onClick`; there is no `onCheckedChange`.
