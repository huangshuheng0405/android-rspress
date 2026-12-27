# AlertDialog

`AlertDialog` is M3's standard confirmation dialog; visibility is controlled by a `showDialog` state.

## Basic usage

```kotlin
if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        title = { Text("Confirm deletion") },
        text = { Text("This cannot be undone. Continue?") },
        confirmButton = {
            TextButton(onClick = {
                showDialog = false
                onConfirm()
            }) { Text("Delete") }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) { Text("Cancel") }
        }
    )
}
```

## Common properties

| Property           | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `onDismissRequest` | Triggered on scrim click or back press, required; remember to reset the state to false |
| `title`            | Title                                                     |
| `text`             | Body                                                      |
| `confirmButton`    | Confirm button, usually on the right                      |
| `dismissButton`    | Dismiss button                                            |
| `icon`             | Icon above the title, e.g. a warning icon                 |
| `shape`            | Corner shape, default `AlertDialogDefaults.shape`         |
| `containerColor`   | Background color                                          |
| `properties`       | `DialogProperties()` controls dismiss-on-click-outside etc. |

## Custom dialog

For a fully custom layout, use the basic `Dialog`:

```kotlin
Dialog(onDismissRequest = { showDialog = false }) {
    Surface(
        shape = RoundedCornerShape(16.dp),
        color = MaterialTheme.colorScheme.surface
    ) {
        Column(Modifier.padding(24.dp)) {
            Text("Custom content")
            Button(onClick = { showDialog = false }) { Text("Got it") }
        }
    }
}
```

## Common pitfalls

**1. Forgetting to reset state in `onDismissRequest`**: after dismissing by tapping the scrim the state stays true, so clicking the button again shows nothing.

**2. Changing UI state inside the dialog directly**: pass state changes out through callbacks to keep unidirectional data flow.

**3. Frequent rebuilds of dialog content**: just write `if (showDialog)` based on state; Compose only recomposes when state changes.
