# Compose

Compose is declarative: you write a function describing what the UI looks like when the data is X. When the data changes, Compose re-executes the function and updates the UI to the newly described state.

In other words, **Composable functions are executed repeatedly**.

## @Composable

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name")
}
```

- It does not return a UI object.
- It can be called by other `@Composable` functions, forming a tree; `Text()` itself is also a `@Composable` function.
- It should be pure and side-effect free: do not make network requests, write to a database or mutate globals directly in a Composable. Handle those side effects with dedicated APIs such as `LaunchedEffect` and `DisposableEffect`.
- Naming: Composable functions use PascalCase to distinguish them from ordinary functions.

## Recomposition

When state read by a Composable changes, Compose **re-executes** the Composable functions that read that state, describing the UI again with the new data.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }
    Text("$count")                          // reads count
    Button(onClick = { count++ }) { Text("+1") }
}
```

Recomposition is smart.

Compose tries to recompose only the Composables that read the changed state. Through a mechanism called **positional memoization**, it skips unchanged subtrees, which is why Compose performs well.

## State

Ordinary local variables are reinitialized every time the function runs, so their values are lost on recomposition:

```kotlin
@Composable
fun BadCounter() {
    var count = 0          // resets to 0 on every recomposition
    Button(onClick = { count++ }) { Text("$count") }  // always shows 0
}
```

To keep a value alive across recompositions, wrap it with `remember`:

```kotlin
var count by remember { mutableIntStateOf(0) }
```

How to choose between `mutableStateOf` and `mutableIntStateOf`, the difference between `rememberSaveable` and `remember`, state hoisting, `derivedStateOf` and several common pitfalls are collected on the [State](./state.md) page.

## Layout

Basic containers:

```kotlin
Column {          // vertical
    Text("A")
    Text("B")
}

Row {             // horizontal
    Text("A")
    Text("B")
}

Box {             // stacked; later children draw on top
    Image(...)
    Text("Watermark")
}
```

They all accept `modifier`, `horizontalAlignment`, `verticalArrangement` and other parameters to control child alignment.

```kotlin
Column(
    modifier = Modifier.fillMaxSize().padding(16.dp),
    horizontalAlignment = Alignment.CenterHorizontally,  // center horizontally
    verticalArrangement = Arrangement.Center            // center vertically
) { ... }
```

`Modifier` is Compose's unified way to set size, padding, background, clicks, borders, etc. It is a **chain**, and order matters.

```kotlin
Modifier
    .fillMaxWidth()        // fill width
    .padding(16.dp)        // padding
    .background(Color.Gray) // background
    .clickable { ... }     // clickable
```

**Order matters**: `padding` before vs. after `background` looks different. `padding(16.dp).background(...)` means "add space first, then paint the background", so the background does not cover the padding area; `background(...).padding(16.dp)` means "paint the background first, then add space", so the background covers the whole area.

Common modifiers:

| Modifier                                               | Effect          |
| :----------------------------------------------------- | :-------------- |
| `fillMaxSize()` / `fillMaxWidth()` / `fillMaxHeight()` | Fill parent     |
| `size(100.dp)` / `width(...)` / `height(...)`          | Fixed size      |
| `padding(16.dp)`                                       | Padding         |
| `background(Color.Red)`                                | Background color |
| `clickable { }`                                        | Click handling  |
| `border(1.dp, Color.Gray, RoundedCornerShape(8.dp))`   | Border          |
| `clip(RoundedCornerShape(8.dp))`                       | Clip rounded corners |

## Dimensions

- **`dp`**: density-independent pixels, for sizes, spacing and margins. Same visual size across screen densities.
- **`sp`**: scale-independent pixels, for **text size**. It scales with the user's system font size setting.

```kotlin
Text("Hello", fontSize = 18.sp)
Spacer(Modifier.height(16.dp))
```

## Lists

A plain `Column` composes all children at once and janks with lots of data. Use `LazyColumn` for lists: it composes only **currently visible items** and recycles them while scrolling.

```kotlin
LazyColumn(
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    item {
        Text("Header")
    }
    items(userList, key = { it.id }) { user ->
        UserRow(user)
    }
}
```

- `item { }`: a single non-list item.
- `items(list, key = { ... }) { item -> }`: list items. **Providing `key` is important**: it helps Compose identify and reuse items correctly when data changes, avoiding state mix-ups.
- `contentPadding`: content padding; keeps spacing when the list scrolls to the edges.
- `verticalArrangement = Arrangement.spacedBy(8.dp)`: uniform spacing between items, cleaner than adding padding to each item.

## Side effects

Side-effect APIs such as `LaunchedEffect`, `DisposableEffect`, `SideEffect`, `produceState` and `snapshotFlow` are documented on the [Side Effect](./sideEffect.md) page.

## State Hoisting

State hoisting, state holders, `derivedStateOf` and other state management topics are documented on the [State](./state.md) page.
