# 顶部栏 TopAppBar

实验性 API，需要 `@OptIn(ExperimentalMaterial3Api::class)`。变体：`TopAppBar`（左对齐标题）、`CenterAlignedTopAppBar`（标题居中）、`MediumTopAppBar` / `LargeTopAppBar`（可折叠大标题）。

## 基础用法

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

## 常用属性

| 属性              | 说明                                                       |
| ----------------- | ---------------------------------------------------------- |
| `title`           | 标题，必填                                                 |
| `navigationIcon`  | 左侧返回/菜单按钮                                          |
| `actions`         | 右侧操作按钮组，多个 `IconButton` 并排                     |
| `colors`          | `TopAppBarDefaults.topAppBarColors(containerColor = ...)`  |
| `scrollBehavior`  | 滚动时收起/变色，`TopAppBarDefaults.pinnedScrollBehavior()` 或 `enterAlwaysScrollBehavior()` |
| `windowInsets`    | 默认 `TopAppBarDefaults.windowInsets`，已处理状态栏        |

## 变体

```kotlin
CenterAlignedTopAppBar(title = { Text("居中标题") })   // 标题居中
MediumTopAppBar(title = { Text("大标题") })            // 两行，滚动折叠
LargeTopAppBar(title = { Text("超大标题") })           // 更大，滚动折叠
```

`MediumTopAppBar` / `LargeTopAppBar` 要配 `scrollBehavior` 才有折叠动画：

```kotlin
val scrollBehavior = TopAppBarDefaults.enterAlwaysScrollBehavior()
Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = { MediumTopAppBar(title = { Text("标题") }, scrollBehavior = scrollBehavior) }
) { ... }
```

## 常见坑

**1. 忘了 `@OptIn`**：TopAppBar 系列都是实验性 API，不加注解编译不过。

**2. 返回箭头不镜像**：用 `Icons.AutoMirrored.Filled.ArrowBack`，跟随 RTL 语言自动翻转；老的 `Icons.Default.ArrowBack` 不会。
