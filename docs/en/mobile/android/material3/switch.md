# Switch

A two-state toggle. Save state with `rememberSaveable` so it survives rotation.

## Basic usage

```kotlin
var checked by rememberSaveable { mutableStateOf(false) }

Switch(
    checked = checked,
    onCheckedChange = { checked = it }
)
```

## Common properties

| Property          | Description                                                |
| ----------------- | ---------------------------------------------------------- |
| `checked`         | Toggle state                                               |
| `onCheckedChange` | State change callback, required                            |
| `enabled`         | Disabled state                                             |
| `colors`          | `SwitchDefaults.colors(checkedTrackColor = ..., checkedThumbColor = ...)` |
| `thumbContent`    | Custom icon on the thumb (rarely used)                     |
| `modifier`        | Size, alignment                                            |

## Settings row example

Switch is common on settings pages, paired with a Row and text:

```kotlin
Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.fillMaxWidth()
) {
    Column(Modifier.weight(1f)) {
        Text("Push notifications", style = MaterialTheme.typography.titleMedium)
        Text("Get alerts for new messages", style = MaterialTheme.typography.bodySmall)
    }
    Switch(checked = enabled, onCheckedChange = { enabled = it })
}
```

## Common pitfalls

**1. Using `remember` for state**: the switch resets after rotation; use `rememberSaveable`.

**2. Whole-row clickable conflicts with the Switch**: adding `clickable` to the Row conflicts with the Switch's own click; either use `Modifier.toggleable` instead, or make only the Switch clickable.
