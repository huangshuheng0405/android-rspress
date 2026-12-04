# Material 3

`Material 3`（M3）是 Compose 的官方设计系统，提供主题、颜色、字体、形状和一整套组件。Android 12 之后系统设置里的“壁纸取色”就是它带来的，所以新项目直接用 M3，不要再从 `androidx.compose.material`（M2）起步。

## 添加依赖

用 BOM 统一版本，避免 `material3`、`foundation`、`ui` 各自版本打架：

```kotlin
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.09.00"))
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

只写 `material3`、不写版本号，版本由 BOM 决定。用 Compose 的 Gradle 插件时，`compose-bom` 也可以省略，但显式写上更清楚。

图标库按需加：

```kotlin
implementation("androidx.compose.material:material-icons-core")      // 约 100 个常用图标
implementation("androidx.compose.material:material-icons-extended")  // 约 2000 个，体积大
```

## 主题

`MaterialTheme` 是整棵 UI 树的配置入口，三个子系统：**颜色、字体、形状**。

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

在任何 Composable 里都能取到当前主题：

```kotlin
MaterialTheme.colorScheme.primary
MaterialTheme.typography.titleLarge
MaterialTheme.shapes.medium
```

### 颜色角色

M3 的色板不是“一个主色”，而是一组**角色（role）**，每个颜色都有一个 `onXxx` 配套色，专门用来画在这个颜色上面的文字/图标，保证对比度。

| 角色                                      | 用途                             |
| ----------------------------------------- | -------------------------------- |
| `primary` / `onPrimary`                   | 主色，主要按钮、选中态           |
| `primaryContainer` / `onPrimaryContainer` | 主色的浅色容器，卡片、Chip 背景  |
| `secondary` / `tertiary`                  | 次要强调色，避免页面只有一种颜色 |
| `surface` / `onSurface`                   | 页面、卡片、面板的底色与文字色   |
| `surfaceVariant` / `onSurfaceVariant`     | 次级背景，输入框、分割线区域     |
| `background` / `onBackground`             | 页面最底层背景                   |
| `error` / `onError`                       | 错误态                           |
| `outline` / `outlineVariant`              | 边框、分割线                     |

写自定义组件时，颜色一定要从 `MaterialTheme.colorScheme` 取，不要 `Color(0xFF...)` 硬编码，否则深色模式和动态取色全失效。

### 动态取色

Android 12（API 31）起可以从用户壁纸取色，让 App 跟随系统配色：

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

注意一定要有 `else` 分支兜底：低版本系统上动态取色不可用。

### 自定义色板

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

只覆盖需要的角色即可，没写的会用 M3 默认值。正规做法是用 [Material Theme Builder](https://m3.material.io/theme-builder) 生成完整色板再粘过来。

### 字体与形状

`Typography` 有 15 个角色，从 `displayLarge` 到 `labelSmall`，分五组：display / headline / title / body / label，每组 three 档（Large / Medium / Small）。

```kotlin
Text("页面标题", style = MaterialTheme.typography.headlineSmall)
Text("正文内容", style = MaterialTheme.typography.bodyLarge)
```

不要用 `fontSize = 20.sp` 直接写死，用排版角色，主题切换时才能整体缩放。

`Shapes` 有 `extraSmall` / `small` / `medium` / `large` / `extraLarge` 五档，组件内部默认用对应的档位。

## 组件目录

每个组件单独一页，主要记录常用属性：

| 组件                                      | 页面                         |
| ----------------------------------------- | ---------------------------- |
| 按钮 Button                               | [button](./button.md)        |
| 图片 Image                                | [image](./image.md)          |
| 图标 Icon                                  | [icon](./icon.md)            |
| 文本输入 TextField                        | [textfield](./textfield.md)  |
| 卡片与列表项 Card / ListItem              | [card](./card.md)            |
| 顶部栏 TopAppBar                          | [topappbar](./topappbar.md)  |
| 页面骨架 Scaffold                         | [scaffold](./scaffold.md)    |
| 底部导航 NavigationBar                    | [navigationbar](./navigationbar.md) |
| 对话框 AlertDialog                        | [dialog](./dialog.md)        |
| 轻提示 Snackbar                           | [snackbar](./snackbar.md)    |
| 开关 Switch                               | [switch](./switch.md)        |
| 复选 Checkbox                             | [checkbox](./checkbox.md)    |
| 单选 RadioButton                          | [radiobutton](./radiobutton.md) |
| 滑块 Slider                               | [slider](./slider.md)        |
| 标签 Chip                                 | [chip](./chip.md)            |
| 分割线 Divider                            | [divider](./divider.md)      |
| 进度条 ProgressIndicator                  | [progress](./progress.md)    |

## 常见坑

**1. `Scaffold` 的 `innerPadding` 没用**

最典型的问题：内容被顶栏挡住、被底栏挤掉。拿到 `innerPadding` 一定要消费掉。

**2. 忘了 `@OptIn(ExperimentalMaterial3Api::class)`**

`TopAppBar`、`ModalBottomSheet`、`SearchBar` 这些还是实验性 API，不加注解编译不过。

**3. M2 和 M3 混用**

两套组件包名不同、属性名也不同：

```kotlin
// ❌ M2
import androidx.compose.material.BottomNavigation
import androidx.compose.material.Divider

// ✅ M3
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.HorizontalDivider
```

同一个项目里两个都引入，会出现主题不生效、颜色对不上、体积翻倍。

**4. 颜色写死**

`Color(0xFF6750A4)` 硬编码在组件里，切深色模式或动态取色时它不会变，页面会出现一块突兀的高亮色。统一用 `MaterialTheme.colorScheme.*`。

**5. 只做了浅色主题**

`darkColorScheme()` 没配置的话，深色模式下仍是浅色，白底白字直接看不见。要么两套都给，要么用动态取色。

**6. 在 `Column` 里滚动**

`Column` 加 `verticalScroll` 只适合内容固定的页面；列表一定用 `LazyColumn`，否则长列表会一次性组合全部子项，卡顿明显。

## M2 → M3 对照

| M2                                          | M3                                                           |
| ------------------------------------------- | ------------------------------------------------------------ |
| `Colors`                                    | `ColorScheme`                                                |
| `BottomNavigation` / `BottomNavigationItem` | `NavigationBar` / `NavigationBarItem`                        |
| `Divider`                                   | `HorizontalDivider` / `VerticalDivider`                      |
| `Scaffold` 的 `backgroundColor`             | `containerColor`                                             |
| `Button` 的 `backgroundColor`               | `colors = ButtonDefaults.buttonColors(containerColor = ...)` |
| `Text` 的 `color` 默认值                    | 跟随 `LocalContentColor`                                     |
| `material` 包                               | `material3` 包                                               |
