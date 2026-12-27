# Button

`Button` is the highest-emphasis button in M3. Five button types are layered by emphasis; put only one high-emphasis button per page for the main action, and downgrade the rest.

## Five types

```kotlin
Button(onClick = {}) { Text("Primary action") }              // filled, highest emphasis
ElevatedButton(onClick = {}) { Text("With shadow") }        // filled + shadow
FilledTonalButton(onClick = {}) { Text("Secondary action") }   // tonal fill (primaryContainer)
OutlinedButton(onClick = {}) { Text("Outlined") }          // border only
TextButton(onClick = {}) { Text("Text only") }            // weakest, "Cancel" in dialogs
```

| Component           | Background        | Typical use                    |
| ------------------- | ----------------- | ------------------------------ |
| `Button`            | `primary`         | The single main action on a page |
| `ElevatedButton`    | `primary` + shadow | Main action that should float |
| `FilledTonalButton` | `primaryContainer` | Secondary actions             |
| `OutlinedButton`    | none              | Medium emphasis                |
| `TextButton`        | none              | "Cancel", "Learn more"         |

## Common properties

| Property        | Description                                              |
| --------------- | -------------------------------------------------------- |
| `onClick`       | Click callback, required                                 |
| `enabled`       | When `false`, greyed out and unclickable automatically   |
| `colors`        | Override colors via `ButtonDefaults.buttonColors(...)`   |
| `shape`         | Corner shape, `CircleShape` by default                   |
| `elevation`     | Shadow via `ButtonDefaults.buttonElevation(...)`         |
| `contentPadding`| Inner padding, default `ButtonDefaults.ContentPadding`   |
| `modifier`      | Width/height, click area, etc.                           |

```kotlin
Button(
    onClick = { /* submit */ },
    enabled = text.isNotBlank(),
    colors = ButtonDefaults.buttonColors(
        containerColor = MaterialTheme.colorScheme.primary,
        contentColor = MaterialTheme.colorScheme.onPrimary,
        disabledContainerColor = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.12f)
    ),
    shape = RoundedCornerShape(8.dp),
    elevation = ButtonDefaults.buttonElevation(
        defaultElevation = 2.dp,
        pressedElevation = 8.dp
    ),
    contentPadding = PaddingValues(horizontal = 24.dp, vertical = 10.dp),
    modifier = Modifier.fillMaxWidth()
) { Text("Submit") }
```

To change button colors globally, change the `colorScheme` in `MaterialTheme` rather than overriding each component.

## Icon buttons and FAB

```kotlin
IconButton(onClick = {}) {
    Icon(Icons.Default.Favorite, contentDescription = "Favorite")
}

FloatingActionButton(onClick = {}) {
    Icon(Icons.Default.Add, contentDescription = "Add")
}
```

| Property   | `IconButton`                        | `FloatingActionButton`             |
| ---------- | ----------------------------------- | ---------------------------------- |
| `onClick`  | Required                            | Required                           |
| `enabled`  | Disabled state                      | Disabled state                     |
| `colors`   | `IconButtonDefaults.iconButtonColors()` | `FloatingActionButtonDefaults.fabColors()` or `containerColor` directly |
| `shape`    | -                                   | `CircleShape` by default           |
| `modifier` | Commonly `Modifier.size(48.dp)` to keep the click area | Pair with `Scaffold.floatingActionButton` |

## Common pitfalls

**1. Button width**: by default it wraps content; add `Modifier.fillMaxWidth()` to fill a row.

**2. Click area**: `IconButton` has a 48dp minimum click area by default for accessibility; do not shrink it deliberately.

**3. Loading state**: use a coroutine for long work in `onClick`, and toggle with `enabled`:

```kotlin
Button(onClick = { ... }, enabled = !loading) {
    if (loading) {
        CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp)
    } else {
        Text("Submit")
    }
}
```
