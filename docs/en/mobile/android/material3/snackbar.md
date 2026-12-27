# Snackbar

A lightweight message that can include an action button (such as "Undo"). It needs a `SnackbarHostState` mounted on `Scaffold`'s `snackbarHost`.

## Basic usage

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { padding ->
    Button(onClick = {
        scope.launch {
            snackbarHostState.showSnackbar(
                message = "Saved",
                actionLabel = "Undo",
                duration = SnackbarDuration.Short
            )
        }
    }) { Text("Save") }
}
```

## showSnackbar parameters

| Parameter           | Description                                                |
| ------------------- | ---------------------------------------------------------- |
| `message`           | Message text, required                                     |
| `actionLabel`       | Action button text such as "Undo"; returns `SnackbarResult` to tell whether it was clicked |
| `withDismissAction` | When `true`, shows a close icon                            |
| `duration`          | `Short` (~4s) / `Long` (~10s) / `Indefinite` (stays)        |

`showSnackbar` is a suspend function: it returns only after the Snackbar disappears, so call it inside a coroutine. Its return value is `SnackbarResult`: `ActionPerformed` if the user clicked `actionLabel`, `Dismissed` on timeout:

```kotlin
scope.launch {
    val result = snackbarHostState.showSnackbar("Deleted", actionLabel = "Undo")
    if (result == SnackbarResult.ActionPerformed) {
        // user clicked Undo; restore data
    }
}
```

## Common pitfalls

**1. Not mounted on Scaffold**: without `snackbarHost`, the Snackbar never shows.

**2. Consecutive calls queue up**: while `showSnackbar` is suspended, further calls queue and show after the previous one disappears; to replace immediately, call `snackbarHostState.currentSnackbarData?.dismiss()` first.

**3. Forgetting the coroutine scope**: `showSnackbar` is a suspend function and cannot be called directly in `onClick`; use `scope.launch`.
