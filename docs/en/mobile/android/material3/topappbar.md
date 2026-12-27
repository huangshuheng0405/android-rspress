# TopAppBar

Experimental API; requires `@OptIn(ExperimentalMaterial3Api::class)`. Variants: `TopAppBar` (left-aligned title), `CenterAlignedTopAppBar` (centered title), `MediumTopAppBar` / `LargeTopAppBar` (collapsible large titles).

## Basic usage

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DetailScreen() {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Details") },
                navigationIcon = {
                    IconButton(onClick = { /* back */ }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back")
                    }
                },
                actions = {
                    IconButton(onClick = { /* share */ }) {
                        Icon(Icons.Default.Share, contentDescription = "Share")
                    }
                }
            )
        }
    ) { padding -> ... }
}
```

## Common properties

| Property         | Description                                                |
| ---------------- | ---------------------------------------------------------- |
| `title`          | Title, required                                            |
| `navigationIcon` | Left back/menu button                                      |
| `actions`        | Right-side action buttons, several `IconButton`s in a row  |
| `colors`         | `TopAppBarDefaults.topAppBarColors(containerColor = ...)`  |
| `scrollBehavior` | Collapse/color on scroll: `TopAppBarDefaults.pinnedScrollBehavior()` or `enterAlwaysScrollBehavior()` |
| `windowInsets`   | Default `TopAppBarDefaults.windowInsets`, already handles the status bar |

## Variants

```kotlin
CenterAlignedTopAppBar(title = { Text("Centered title") })   // centered title
MediumTopAppBar(title = { Text("Large title") })            // two lines, collapses on scroll
LargeTopAppBar(title = { Text("Extra large title") })       // larger, collapses on scroll
```

`MediumTopAppBar` / `LargeTopAppBar` need `scrollBehavior` for the collapse animation:

```kotlin
val scrollBehavior = TopAppBarDefaults.enterAlwaysScrollBehavior()
Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = { MediumTopAppBar(title = { Text("Title") }, scrollBehavior = scrollBehavior) }
) { ... }
```

## Common pitfalls

**1. Forgetting `@OptIn`**: the TopAppBar family are experimental APIs; code will not compile without the annotation.

**2. Back arrow not mirrored**: use `Icons.AutoMirrored.Filled.ArrowBack`, which flips automatically in RTL languages; the old `Icons.Default.ArrowBack` does not.
