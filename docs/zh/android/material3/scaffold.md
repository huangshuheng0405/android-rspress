# Scaffold

页面骨架，统一处理顶栏、底栏、FAB、Snackbar 的位置和边距。

## 基础用法

```kotlin
val snackbarHostState = remember { SnackbarHostState() }

Scaffold(
    topBar = { TopAppBar(title = { Text("首页") }) },
    bottomBar = { NavigationBar { /* 底部导航 */ } },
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

## 常用属性

| 属性                              | 说明                                                       |
| --------------------------------- | ---------------------------------------------------------- |
| `topBar`                          | 顶栏，常用 `TopAppBar`                                     |
| `bottomBar`                       | 底栏，常用 `NavigationBar` / `BottomAppBar`                |
| `floatingActionButton`            | FAB，自动放在右下角                                        |
| `floatingActionButtonPosition`    | FAB 位置，默认 `FabPosition.End`，可改 `Center`            |
| `snackbarHost`                    | Snackbar 挂载点，必须传 `SnackbarHost(snackbarHostState)` 才能弹提示 |
| `containerColor`                  | 页面背景，默认 `MaterialTheme.colorScheme.background`      |
| `contentWindowInsets`             | 内容安全边距，默认含状态栏/导航栏                          |
| `content`                         | 内容 lambda，参数是 `PaddingValues`（innerPadding）        |

## innerPadding 必须消费

`content` 的 lambda 参数 `innerPadding` 是顶栏/底栏占用的空间，必须用掉，否则列表第一项被顶栏盖住、最后一项被底栏挡住：

```kotlin
// 方式一：普通 Column 用 padding
Column(Modifier.padding(innerPadding)) { ... }

// 方式二：LazyColumn 用 contentPadding，滚动时内容能延伸到栏下面，视觉更好
LazyColumn(contentPadding = innerPadding) { ... }
```

## 常见坑

**1. `innerPadding` 没用**：最典型的问题，内容被栏挡住。

**2. 嵌套 Scaffold**：详情页里再放 Scaffold 会造成双重背景和 FAB 错位，内层页面用 `Column` 自己处理 padding。

**3. 没有 `snackbarHost` 却调 `showSnackbar`**：Snackbar 没地方挂，永远不会显示。
