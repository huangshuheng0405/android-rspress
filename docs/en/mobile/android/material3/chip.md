# Chip

Tag / filter controls. Four common types: `AssistChip` (auxiliary info), `FilterChip` (filtering with a selected state), `InputChip` (removable input item), `SuggestionChip` (suggested options). M3 uses a filled style by default; there are also `ElevatedXxx` versions with shadow.

## Basic usage

```kotlin
AssistChip(
    onClick = { /* view help */ },
    label = { Text("How it works") },
    leadingIcon = { Icon(Icons.Default.Info, contentDescription = null) }
)

var selected by rememberSaveable { mutableStateOf(false) }
FilterChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("Unread only") }
)

InputChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("Tag") },
    trailingIcon = { Icon(Icons.Default.Close, contentDescription = "Remove") }
)
```

## Common properties

| Property       | Description                                               |
| -------------- | --------------------------------------------------------- |
| `onClick`      | Click callback, required                                  |
| `label`        | Text, required                                            |
| `selected`     | Selected state (`FilterChip` / `InputChip`)               |
| `leadingIcon`  | Left icon; `FilterChip` automatically replaces it with a check mark when selected |
| `trailingIcon` | Right icon; `InputChip` puts the remove icon here         |
| `enabled`      | Disabled state                                            |
| `shape`        | Capsule shape by default                                  |
| `colors`       | `FilterChipDefaults.filterChipColors(...)` etc.; can change container/text colors |

## Use cases

| Component        | Scenario                                       |
| ---------------- | ---------------------------------------------- |
| `AssistChip`     | Auxiliary info such as "New" or "Hot"          |
| `FilterChip`     | Multi-select filtering, e.g. tag filters       |
| `InputChip`      | Input tags, e.g. already entered search terms  |
| `SuggestionChip` | Suggested options, e.g. "You might like"       |

## Common pitfalls

**1. FilterChip's selected icon**: when selected, a check mark is automatically shown in the `leadingIcon` slot, replacing the original icon. This is default behavior.
