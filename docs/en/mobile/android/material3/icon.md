# Icon

Compose icons use the `Icon` composable plus the built-in `Icons` set. Icons are vector (`ImageVector`), stay sharp at any size, and follow the text color by default.

## Add dependencies

The icon libraries live in the `material` package (shared with M2; M3 has no separate icon library), with versions pinned by compose-bom:

| Library                      | Contents                    | When to use                    |
| ---------------------------- | --------------------------- | ------------------------------ |
| `material-icons-core`        | ~100 common icons           | Add only this by default       |
| `material-icons-extended`    | ~2000 full icon set         | Add only if you need uncommon icons |

```kotlin
implementation("androidx.compose.material:material-icons-core")
// Add only if you use uncommon icons (e.g. QrCodeScanner):
// implementation("androidx.compose.material:material-icons-extended")
```

extended is large, but release builds are shrunk by R8 to keep only used icons; the cost is slower debug builds, so add it on demand.

## Basic usage

```kotlin
Icon(
    imageVector = Icons.Filled.Search,
    contentDescription = "Search"
)
```

Each icon has five styles, distinguished by namespace:

```kotlin
Icons.Filled.Home       // filled, most common default
Icons.Outlined.Home     // outlined
Icons.Rounded.Home      // rounded
Icons.Sharp.Home        // sharp
Icons.TwoTone.Home      // two-tone
```

Icon names match the [Material Icons site](https://fonts.google.com/icons): e.g. `delete_forever` on the site becomes `Icons.Filled.DeleteForever` in code (snake_case to PascalCase).

## Common properties

| Property             | Description                                              |
| -------------------- | -------------------------------------------------------- |
| `imageVector`        | The icon itself, `Icons.Style.IconName`                  |
| `contentDescription` | Accessibility description, required; use `null` for purely decorative icons |
| `tint`               | Color; follows text color by default; override with `tint = Color(0xFFFF0000)` |
| `modifier`           | Size, padding, etc., commonly `Modifier.size(24.dp)`     |

```kotlin
Icon(
    imageVector = Icons.Filled.Warning,
    contentDescription = "Warning",
    tint = MaterialTheme.colorScheme.error,
    modifier = Modifier.size(32.dp)
)
```

Prefer theme roles (`error`, `primary`, etc.) for icon colors rather than hardcoded `Color(0x...)`.

## Icon buttons

When a standalone icon is clickable, use `IconButton` rather than wrapping `Icon` in `clickable` — it provides a 48dp minimum click area and ripple:

```kotlin
IconButton(onClick = { /* delete */ }) {
    Icon(Icons.Filled.Delete, contentDescription = "Delete")
}
```

For a clickable icon with text, use a normal `Button` and put the icon before the `Text`:

```kotlin
Button(onClick = {}) {
    Icon(Icons.Filled.Add, contentDescription = null)  // text already explains it; icon is decorative
    Spacer(Modifier.width(8.dp))
    Text("Add")
}
```

## Common pitfalls

**1. Icon not found (`Unresolved reference: Home`)**

`material-icons-core` only ships ~100 common icons; uncommon ones live in `extended` (see "Add dependencies" above). Look up icon names on the [Material Icons site](https://fonts.google.com/icons).

**2. Don't add extended for just a few icons**

Pulling in the full library for two or three icons is not worth it; you can instead use `painterResource(R.drawable.xxx)` with your own vector assets (Android Studio's Vector Asset can import Material icons and generate xml).

**3. Lint warning for missing `contentDescription`**

Icons with real meaning (e.g. a "Delete" button) must have one; screen readers read it. Decorative icons should be `null`, explicitly saying "don't read this icon". Neither can be omitted.

**4. Wrong icon color**

`Icon` defaults to `LocalContentColor`, i.e. the parent container's content color. It turns white inside a `Button` and dark inside a `Card` automatically — if the color looks wrong, first check whether `tint` is explicitly overridden or the parent's `contentColor` is misconfigured.

**5. Don't set sizes arbitrarily**

Icons are designed in dp: 24dp in AppBars, 24dp in FABs, 24dp in list items. Scale with `Modifier.size()`; vectors stay sharp, but don't go below 18dp or readability suffers.
