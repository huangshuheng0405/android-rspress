# Scaffold

Page skeleton that uniformly handles positions and insets for the top bar, bottom bar, FAB and Snackbar.

## Basic usage

```kotlin
val snackbarHostState = remember { SnackbarHostState() }

Scaffold(
    topBar = { TopAppBar(title = { Text("Home") }) },
    bottomBar = { NavigationBar { /* bottom navigation */ } },
    floatingActionButton = {
        FloatingActionButton(onClick = { /* add */ }) {
            Icon(Icons.Default.Add, null)
        }
    },
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { innerPadding ->
    LazyColumn(
        contentPadding = innerPadding,      // key: always consume this padding
        modifier = Modifier.fillMaxSize()
    ) { ... }
}
```

## Common properties

| Property                           | Description                                                |
| ---------------------------------- | ---------------------------------------------------------- |
| `topBar`                           | Top bar, commonly `TopAppBar`                              |
| `bottomBar`                        | Bottom bar, commonly `NavigationBar` / `BottomAppBar`      |
| `floatingActionButton`             | FAB, placed at the bottom end automatically                |
| `floatingActionButtonPosition`     | FAB position, default `FabPosition.End`, can be `Center`   |
| `snackbarHost`                     | Snackbar mount point; must pass `SnackbarHost(snackbarHostState)` to show messages |
| `containerColor`                   | Page background, default `MaterialTheme.colorScheme.background` |
| `contentWindowInsets`              | Content safe insets, includes status/navigation bars by default |
| `content`                          | Content lambda whose parameter is `PaddingValues` (innerPadding) |

## innerPadding must be consumed

The `innerPadding` parameter of the `content` lambda is the space occupied by the top/bottom bars; you must use it, otherwise the first list item is covered by the top bar and the last is hidden behind the bottom bar:

```kotlin
// Option 1: plain Column uses padding
Column(Modifier.padding(innerPadding)) { ... }

// Option 2: LazyColumn uses contentPadding so content scrolls under the bars, looks better
LazyColumn(contentPadding = innerPadding) { ... }
```

## Common pitfalls

**1. `innerPadding` unused**: the classic problem where content is covered by bars.

**2. Nested Scaffold**: putting a Scaffold inside a detail page causes double backgrounds and misplaced FABs; let inner pages handle padding with a `Column`.

**3. Calling `showSnackbar` without `snackbarHost`**: there is nowhere for the Snackbar to mount, so it never shows.
