# Card

Three variants: `Card` (filled by default), `ElevatedCard` (with shadow), `OutlinedCard` (outlined, good for dense lists).

## Basic usage

```kotlin
Card(onClick = { /* navigate to details */ }) {
    Column(Modifier.padding(16.dp)) {
        Text("Title", style = MaterialTheme.typography.titleMedium)
        Text("Subtitle", style = MaterialTheme.typography.bodyMedium)
    }
}

ElevatedCard { ... }   // with shadow, stronger floating feel
OutlinedCard { ... }   // outlined, good for dense lists
```

## Common properties

| Property    | Description                                               |
| ----------- | --------------------------------------------------------- |
| `onClick`   | When passed, the whole card is clickable (with ripple); otherwise it is a plain container |
| `enabled`   | When `false`, disables clicks and ripple                  |
| `shape`     | Corner shape; default `CardDefaults.shape` (12dp)         |
| `colors`    | `CardDefaults.cardColors(containerColor = ...)`           |
| `elevation` | Shadow, `CardDefaults.cardElevation()` (`OutlinedCard` has no such parameter) |
| `border`    | Border, `BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant)` |
| `modifier`  | Width/height, outer spacing, etc.                         |

```kotlin
Card(
    onClick = { },
    shape = RoundedCornerShape(16.dp),
    colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surfaceVariant),
    border = BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant),
    modifier = Modifier.fillMaxWidth()
) { ... }
```

## ListItem

`ListItem` suits standard two-line / three-line lists (experimental API; needs `@OptIn`):

```kotlin
ListItem(
    headlineContent = { Text("John Doe") },
    supportingContent = { Text("13800000000") },
    leadingContent = { Icon(Icons.Default.Person, null) },
    trailingContent = { Text("Online") }
)
```

| Property            | Description             |
| ------------------- | ----------------------- |
| `headlineContent`   | Main title              |
| `supportingContent` | Subtitle / second line  |
| `overlineContent`   | Small text above the title |
| `leadingContent`    | Left icon / avatar      |
| `trailingContent`   | Right content           |

## Common pitfalls

**1. Card spacing**: Card has no outer margin by default; when arranging several cards, use `Modifier.padding` or `Arrangement.spacedBy`.

**2. Nested clicks**: putting a Button inside a Card that has `onClick` causes click conflicts; choose one interaction model.
