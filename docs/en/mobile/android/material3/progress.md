# ProgressIndicator

Two kinds: `CircularProgressIndicator` (circular) and `LinearProgressIndicator` (linear). Passing `progress` gives determinate progress; omitting it gives an infinite animation.

## Basic usage

```kotlin
CircularProgressIndicator()                     // infinite, loading
LinearProgressIndicator(progress = { 0.3f })    // 30% progress
```

## Common properties

| Property      | Description                                                |
| ------------- | ---------------------------------------------------------- |
| `progress`    | Progress value in `0f~1f`; `null` or omitted = infinite loop |
| `color`       | Color, default `primary`                                   |
| `trackColor`  | Track color                                                |
| `strokeWidth` | Thickness, default `4.dp`                                  |
| `strokeCap`   | Endpoint shape; `StrokeCap.Round` for round ends           |
| `modifier`    | Size; `Circular` often uses `Modifier.size(24.dp)` for small spinners |

## Common usage

```kotlin
// Page loading
if (loading) {
    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        CircularProgressIndicator()
    }
}

// Small spinner inside a button
Button(onClick = { }, enabled = !loading) {
    if (loading) {
        CircularProgressIndicator(
            modifier = Modifier.size(20.dp),
            strokeWidth = 2.dp
        )
    } else {
        Text("Submit")
    }
}

// Download progress
LinearProgressIndicator(
    progress = { downloaded / total },
    modifier = Modifier.fillMaxWidth()
)
```

## Common pitfalls

**1. Hardcoding `progress`**: `progress` is a lambda; pass state that changes, otherwise the UI stays still.

**2. Linear indicator does not fill width**: `LinearProgressIndicator` does not fill width by default; add `Modifier.fillMaxWidth()`.

**3. Infinite spinner has no size**: `CircularProgressIndicator` is 40dp by default; use `Modifier.size()` for smaller sizes.
