# Divider

In M3 it is no longer called `Divider`; it is split into `HorizontalDivider` and `VerticalDivider`.

## Basic usage

```kotlin
HorizontalDivider()                                  // default 1dp horizontal line
HorizontalDivider(thickness = 2.dp)                  // thick line
HorizontalDivider(color = MaterialTheme.colorScheme.outlineVariant)
VerticalDivider()                                    // vertical line for inline separation
```

## Common properties

| Property    | Description                                    |
| ----------- | ---------------------------------------------- |
| `thickness` | Line thickness, default `1.dp`                 |
| `color`     | Color, default `outlineVariant`                |
| `modifier`  | Width / padding                                |

## Common usage

```kotlin
// Between list items
Column {
    ListItem(...)
    HorizontalDivider()
    ListItem(...)
}

// Separator between texts
Row(verticalAlignment = Alignment.CenterVertically) {
    Text("Sign in")
    VerticalDivider(
        modifier = Modifier.height(16.dp).padding(horizontal = 12.dp)
    )
    Text("Sign up")
}
```

## Common pitfalls

**1. Using M2's `Divider`**: M3 has no `Divider`; compilation fails with an unresolved symbol.

**2. Placing dividers in LazyColumn**: put `HorizontalDivider()` inside an item; `LazyColumn` has no built-in divider parameter.
