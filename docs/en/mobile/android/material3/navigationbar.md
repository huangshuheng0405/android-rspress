# NavigationBar

In M3 it is called `NavigationBar`, not M2's `BottomNavigation`. Usually used with `NavHost`; see [Navigation](../navigation.md).

## Basic usage

```kotlin
data class TabItem(val label: String, val icon: ImageVector)

val items = listOf(
    TabItem("Home", Icons.Default.Home),
    TabItem("Profile", Icons.Default.Person)
)
var selectedIndex by rememberSaveable { mutableIntStateOf(0) }

NavigationBar {
    items.forEachIndexed { index, item ->
        NavigationBarItem(
            selected = selectedIndex == index,
            onClick = { selectedIndex = index },
            icon = { Icon(item.icon, contentDescription = item.label) },
            label = { Text(item.label) }
        )
    }
}
```

## Common properties

`NavigationBar`:

| Property         | Description                 |
| ---------------- | --------------------------- |
| `containerColor` | Bar background              |
| `tonalElevation` | Elevation shadow of the bar |
| `modifier`       | Width, height, etc.         |

`NavigationBarItem`:

| Property          | Description                                              |
| ----------------- | -------------------------------------------------------- |
| `selected`        | Whether selected; selected label changes color and icon is filled |
| `onClick`         | Click callback, required                                 |
| `icon`            | Icon, passed for both selected/unselected; fill style switches automatically |
| `label`           | Text; can be null                                        |
| `alwaysShowLabel` | When `true`, labels show even when not selected          |
| `enabled`         | Disabled state                                           |
| `colors`          | `NavigationBarItemDefaults.colors(selectedIconColor = ..., indicatorColor = ...)`; `indicatorColor` is the capsule background of the selected item |

## Common pitfalls

**1. Using M2's `BottomNavigation`**: incompatible with the M3 theme; colors do not match.

**2. Arrow icons not mirrored**: use the `Icons.AutoMirrored.*` family.

**3. State lost when switching pages**: bottom navigation usually manages pages with `NavHost`; if switching manually via `when(selectedIndex)`, save page state with `rememberSaveable`.
