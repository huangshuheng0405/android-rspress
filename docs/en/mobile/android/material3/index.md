# Material 3

`Material 3` (M3) is Compose's official design system, providing theme, color, typography, shapes and a full set of components. The "wallpaper-based dynamic color" system setting on Android 12+ comes from it, so use M3 directly in new projects instead of starting from `androidx.compose.material` (M2).

## Add dependencies

Use the BOM to align versions and avoid conflicts among `material3`, `foundation` and `ui`:

```kotlin
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.09.00"))
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

Omit the version for `material3`; the BOM decides it. With the Compose Gradle plugin, `compose-bom` can also be omitted, but writing it explicitly is clearer.

Add icon libraries as needed:

```kotlin
implementation("androidx.compose.material:material-icons-core")      // ~100 common icons
implementation("androidx.compose.material:material-icons-extended")  // ~2000, large
```

## Theme

`MaterialTheme` is the configuration entry point for the whole UI tree, with three subsystems: **color, typography, shape**.

```kotlin
@Composable
fun AppTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colorScheme = if (darkTheme) darkColorScheme() else lightColorScheme()

    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography(),
        shapes = Shapes(),
        content = content
    )
}
```

Any composable can access the current theme:

```kotlin
MaterialTheme.colorScheme.primary
MaterialTheme.typography.titleLarge
MaterialTheme.shapes.medium
```

### Color roles

M3's palette is not "one primary color", but a set of **roles**, each with a matching `onXxx` color intended for text/icons drawn on top of it, guaranteeing contrast.

| Role                                      | Use                                              |
| ----------------------------------------- | ------------------------------------------------ |
| `primary` / `onPrimary`                   | Primary color; main buttons, selected states     |
| `primaryContainer` / `onPrimaryContainer` | Tonal container for primary; card and chip backgrounds |
| `secondary` / `tertiary`                  | Secondary accents, so pages are not monochrome   |
| `surface` / `onSurface`                   | Background and text color of pages, cards, sheets |
| `surfaceVariant` / `onSurfaceVariant`     | Secondary background; input fields, dividers     |
| `background` / `onBackground`             | Bottom-most page background                      |
| `error` / `onError`                       | Error states                                     |
| `outline` / `outlineVariant`              | Borders and dividers                             |

When writing custom components, always take colors from `MaterialTheme.colorScheme`; never hardcode `Color(0xFF...)`, otherwise dark mode and dynamic color stop working.

### Dynamic color

Android 12 (API 31)+ can derive colors from the user's wallpaper so the app follows the system palette:

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val context = LocalContext.current
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S ->
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }

    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

Make sure there is an `else` fallback branch: dynamic color is unavailable on older systems.

### Custom palettes

```kotlin
private val LightColors = lightColorScheme(
    primary = Color(0xFF6750A4),
    onPrimary = Color(0xFFFFFFFF),
    primaryContainer = Color(0xFFEADDFF),
    onPrimaryContainer = Color(0xFF21005D),
    secondary = Color(0xFF625B71),
    surface = Color(0xFFFFFBFE),
    onSurface = Color(0xFF1C1B1F)
)

private val DarkColors = darkColorScheme(
    primary = Color(0xFFD0BCFF),
    onPrimary = Color(0xFF381E72),
    primaryContainer = Color(0xFF4F378B),
    onPrimaryContainer = Color(0xFFEADDFF)
)
```

Only override the roles you need; the rest fall back to M3 defaults. The proper approach is to generate a full palette with [Material Theme Builder](https://m3.material.io/theme-builder) and paste it in.

### Typography and shapes

`Typography` has 15 roles, from `displayLarge` to `labelSmall`, in five groups: display / headline / title / body / label, each with three sizes (Large / Medium / Small).

```kotlin
Text("Page title", style = MaterialTheme.typography.headlineSmall)
Text("Body content", style = MaterialTheme.typography.bodyLarge)
```

Do not hardcode `fontSize = 20.sp`; use typography roles so the scale adapts with the theme.

`Shapes` has five levels: `extraSmall` / `small` / `medium` / `large` / `extraLarge`; components use the corresponding level internally by default.

## Component directory

Each component has its own page documenting the most common properties:

| Component                                 | Page                         |
| ----------------------------------------- | ---------------------------- |
| Button                                    | [button](./button.md)        |
| Image                                     | [image](./image.md)          |
| Icon                                      | [icon](./icon.md)            |
| Text input TextField                      | [textfield](./textfield.md)  |
| Card / ListItem                           | [card](./card.md)            |
| TopAppBar                                 | [topappbar](./topappbar.md)  |
| Scaffold                                  | [scaffold](./scaffold.md)    |
| NavigationBar                             | [navigationbar](./navigationbar.md) |
| AlertDialog                               | [dialog](./dialog.md)        |
| Snackbar                                  | [snackbar](./snackbar.md)    |
| Switch                                    | [switch](./switch.md)        |
| Checkbox                                  | [checkbox](./checkbox.md)    |
| RadioButton                               | [radiobutton](./radiobutton.md) |
| Slider                                    | [slider](./slider.md)        |
| Chip                                      | [chip](./chip.md)            |
| Divider                                   | [divider](./divider.md)      |
| ProgressIndicator                         | [progress](./progress.md)    |

## Common pitfalls

**1. `Scaffold`'s `innerPadding` is ignored**

The classic issue: content is covered by the top bar or squeezed by the bottom bar. Always consume `innerPadding`.

**2. Missing `@OptIn(ExperimentalMaterial3Api::class)`**

`TopAppBar`, `ModalBottomSheet`, `SearchBar` and others are still experimental APIs; compilation fails without the annotation.

**3. Mixing M2 and M3**

The two component sets have different package and property names:

```kotlin
// ❌ M2
import androidx.compose.material.BottomNavigation
import androidx.compose.material.Divider

// ✅ M3
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.HorizontalDivider
```

Importing both in one project causes theme mismatches, wrong colors and doubled size.

**4. Hardcoded colors**

`Color(0xFF6750A4)` hardcoded in a component does not change in dark mode or with dynamic color, leaving an abrupt highlight. Use `MaterialTheme.colorScheme.*` consistently.

**5. Only implementing the light theme**

Without `darkColorScheme()`, dark mode still looks light — white backgrounds with white text become unreadable. Provide both schemes, or use dynamic color.

**6. Scrolling inside `Column`**

`Column` + `verticalScroll` is only suitable for fixed content; use `LazyColumn` for lists, otherwise long lists compose all children at once and jank badly.

## M2 → M3 mapping

| M2                                          | M3                                                           |
| ------------------------------------------- | ------------------------------------------------------------ |
| `Colors`                                    | `ColorScheme`                                                |
| `BottomNavigation` / `BottomNavigationItem` | `NavigationBar` / `NavigationBarItem`                        |
| `Divider`                                   | `HorizontalDivider` / `VerticalDivider`                      |
| `Scaffold`'s `backgroundColor`              | `containerColor`                                             |
| `Button`'s `backgroundColor`                | `colors = ButtonDefaults.buttonColors(containerColor = ...)` |
| `Text`'s default `color`                    | follows `LocalContentColor`                                  |
| `material` package                          | `material3` package                                          |
