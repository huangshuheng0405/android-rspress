# Checkbox

For multi-select scenarios. Manage the checked states of a group with a `Set`. There is also a tri-state `TriStateCheckbox` (all / partial).

## Basic usage

```kotlin
var checked by rememberSaveable { mutableStateOf(false) }

Checkbox(
    checked = checked,
    onCheckedChange = { checked = it }
)
```

## A group of checkboxes

```kotlin
val options = listOf("Notifications", "Email", "SMS")
var selected by rememberSaveable { mutableStateOf(setOf<String>()) }

options.forEach { option ->
    Row(verticalAlignment = Alignment.CenterVertically) {
        Checkbox(
            checked = option in selected,
            onCheckedChange = { checked ->
                selected = if (checked) selected + option else selected - option
            }
        )
        Text(option)
    }
}
```

## Common properties

| Property          | Description                                               |
| ----------------- | --------------------------------------------------------- |
| `checked`         | Checked state                                             |
| `onCheckedChange` | State change callback, required                           |
| `enabled`         | Disabled state                                            |
| `colors`          | `CheckboxDefaults.colors(checkedColor = ..., uncheckedColor = ...)` |

## Select all (tri-state)

```kotlin
val allChecked = selected.size == options.size
val noneChecked = selected.isEmpty()

TriStateCheckbox(
    state = if (allChecked) ToggleableState.On
            else if (noneChecked) ToggleableState.Off
            else ToggleableState.Indeterminate,
    onClick = {
        selected = if (allChecked) emptySet() else options.toSet()
    }
)
```

## Common pitfalls

**1. Splitting a group's state into multiple booleans**: hard to maintain as the count grows; manage it with a `Set`.

**2. Mixing up Checkbox and RadioButton**: use Checkbox for independent multi-select, RadioButton for mutually exclusive single choice.
