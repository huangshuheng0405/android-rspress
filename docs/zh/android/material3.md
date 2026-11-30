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

## 常用组件

### 按钮

```kotlin
Button(onClick = {}) { Text("主要操作") }
FilledTonalButton(onClick = {}) { Text("次要操作") }      // 浅色填充
OutlinedButton(onClick = {}) { Text("描边") }
TextButton(onClick = {}) { Text("纯文字") }
ElevatedButton(onClick = {}) { Text("带阴影") }

IconButton(onClick = {}) {
    Icon(Icons.Default.Favorite, contentDescription = "收藏")
}

FloatingActionButton(onClick = {}) {
    Icon(Icons.Default.Add, contentDescription = "新增")
}
```

层次从高到低：`Button` → `FilledTonalButton` → `OutlinedButton` → `TextButton`。一个页面里主要操作只放一个 `Button`。

### 文本输入

```kotlin
var text by rememberSaveable { mutableStateOf("") }

OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("用户名") },
    placeholder = { Text("请输入手机号") },
    leadingIcon = { Icon(Icons.Default.Person, contentDescription = null) },
    trailingIcon = {
        if (text.isNotEmpty()) {
            IconButton(onClick = { text = "" }) {
                Icon(Icons.Default.Clear, contentDescription = "清空")
            }
        }
    },
    isError = text.length > 20,
    supportingText = { Text(if (text.length > 20) "最多 20 个字" else "") },
    singleLine = true,
    modifier = Modifier.fillMaxWidth()
)
```

`OutlinedTextField` 是描边样式，`TextField` 是填充样式，M3 里更常用前者。`isError` 配合 `supportingText` 做校验提示，比弹 Toast 友好。

### 卡片与列表项

```kotlin
Card(onClick = {}) {
    Column(Modifier.padding(16.dp)) {
        Text("标题", style = MaterialTheme.typography.titleMedium)
        Text("副标题", style = MaterialTheme.typography.bodyMedium)
    }
}

ElevatedCard { ... }   // 带阴影，浮起感更强
OutlinedCard { ... }   // 描边，适合密集列表
```

`ListItem` 适合标准的两行/三行列表：

```kotlin
ListItem(
    headlineContent = { Text("张三") },
    supportingContent = { Text("13800000000") },
    leadingContent = { Icon(Icons.Default.Person, null) },
    trailingContent = { Text("在线") }
)
```

### 顶部栏

`TopAppBar` 目前还是实验性 API，要加 `@OptIn`：

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DetailScreen() {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("详情") },
                navigationIcon = {
                    IconButton(onClick = { /* 返回 */ }) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "返回")
                    }
                },
                actions = {
                    IconButton(onClick = { /* 分享 */ }) {
                        Icon(Icons.Default.Share, contentDescription = "分享")
                    }
                }
            )
        }
    ) { padding -> ... }
}
```

变体：`CenterAlignedTopAppBar`（标题居中）、`MediumTopAppBar` / `LargeTopAppBar`（可折叠大标题）。

返回箭头用 `Icons.AutoMirrored.Filled.ArrowBack`，它会跟随 RTL 语言自动翻转；老的 `Icons.Default.ArrowBack` 不会。

### Scaffold

页面骨架，统一处理顶栏、底栏、FAB、Snackbar 的位置和边距：

```kotlin
val snackbarHostState = remember { SnackbarHostState() }

Scaffold(
    topBar = { TopAppBar(title = { Text("首页") }) },
    bottomBar = { NavigationBar { /* 见下 */ } },
    floatingActionButton = {
        FloatingActionButton(onClick = { /* 新增 */ }) {
            Icon(Icons.Default.Add, null)
        }
    },
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { innerPadding ->
    LazyColumn(
        contentPadding = innerPadding,      // 关键：一定要消费这个 padding
        modifier = Modifier.fillMaxSize()
    ) { ... }
}
```

`innerPadding` 必须用掉，否则列表第一项会被顶栏盖住、最后一项被底栏挡住。可以给 `Modifier.padding(innerPadding)`，也可以给 `LazyColumn` 的 `contentPadding`（后者滚动时内容能延伸到栏下面，视觉更好）。

### 底部导航

M3 里叫 `NavigationBar`，不再是 M2 的 `BottomNavigation`：

```kotlin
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

一般配 `NavHost` 用，写法见 [Navigation](./navigation.md)。

### 对话框

```kotlin
if (showDialog) {
    AlertDialog(
        onDismissRequest = { showDialog = false },
        title = { Text("删除确认") },
        text = { Text("删除后无法恢复，确定吗？") },
        confirmButton = {
            TextButton(onClick = {
                showDialog = false
                onConfirm()
            }) { Text("删除") }
        },
        dismissButton = {
            TextButton(onClick = { showDialog = false }) { Text("取消") }
        }
    )
}
```

`onDismissRequest` 是点遮罩或按返回键时触发的，别忘了把状态置回 false。

### Snackbar

需要一个 `SnackbarHostState`，并且必须挂在 `Scaffold` 的 `snackbarHost` 上：

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch {
        snackbarHostState.showSnackbar(
            message = "已保存",
            actionLabel = "撤销",
            duration = SnackbarDuration.Short
        )
    }
})
```

`showSnackbar` 是挂起函数，会等到 Snackbar 消失才返回；返回值是用户点了 `actionLabel` 还是超时消失。

### 其他常用控件

| 组件                                                    | 用途       | 备注                                     |
| ------------------------------------------------------- | ---------- | ---------------------------------------- |
| `Switch`                                                | 开关       | 配 `rememberSaveable` 保存状态           |
| `Checkbox`                                              | 多选       | 一组的选中状态用 `Set` 管                |
| `RadioButton`                                           | 单选       | 一组的选中值用单个 `String`/枚举管       |
| `Slider`                                                | 拖动条     | `valueRange` 控制范围                    |
| `FilterChip` / `AssistChip`                             | 标签、筛选 | 常用于搜索历史、分类                     |
| `HorizontalDivider`                                     | 分割线     | M3 里不叫 `Divider` 了                   |
| `LinearProgressIndicator` / `CircularProgressIndicator` | 进度       | 传 `progress` 是确定进度，不传是无限循环 |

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
