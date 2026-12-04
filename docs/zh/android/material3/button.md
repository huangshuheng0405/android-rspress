# 按钮 Button

`Button` 是 M3 里强调最高的按钮组件。五种按钮按强调程度分层，一个页面里主要操作只放一个高强调按钮，其余降级。

## 五种类型

```kotlin
Button(onClick = {}) { Text("主要操作") }              // 实心填充，强调最高
ElevatedButton(onClick = {}) { Text("带阴影") }        // 实心 + 阴影
FilledTonalButton(onClick = {}) { Text("次要操作") }   // 浅色填充（primaryContainer）
OutlinedButton(onClick = {}) { Text("描边") }          // 只有边框
TextButton(onClick = {}) { Text("纯文字") }            // 最弱，对话框里的"取消"
```

| 组件                | 背景              | 典型场景           |
| ------------------- | ----------------- | ------------------ |
| `Button`            | `primary`         | 页面唯一主要操作   |
| `ElevatedButton`    | `primary` + 阴影  | 需浮起感的主要操作 |
| `FilledTonalButton` | `primaryContainer`| 次要操作           |
| `OutlinedButton`    | 无                | 中等强调           |
| `TextButton`        | 无                | "取消""了解更多"   |

## 常用属性

| 属性            | 说明                                                     |
| --------------- | -------------------------------------------------------- |
| `onClick`       | 点击回调，必填                                           |
| `enabled`       | `false` 时自动置灰、不可点                               |
| `colors`        | 覆盖颜色，用 `ButtonDefaults.buttonColors(...)`          |
| `shape`         | 圆角形状，默认全圆角 `CircleShape`                       |
| `elevation`     | 阴影，用 `ButtonDefaults.buttonElevation(...)`           |
| `contentPadding`| 内容内边距，默认 `ButtonDefaults.ContentPadding`         |
| `modifier`      | 宽高、点击区域等                                         |

```kotlin
Button(
    onClick = { /* 提交 */ },
    enabled = text.isNotBlank(),
    colors = ButtonDefaults.buttonColors(
        containerColor = MaterialTheme.colorScheme.primary,
        contentColor = MaterialTheme.colorScheme.onPrimary,
        disabledContainerColor = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.12f)
    ),
    shape = RoundedCornerShape(8.dp),
    elevation = ButtonDefaults.buttonElevation(
        defaultElevation = 2.dp,
        pressedElevation = 8.dp
    ),
    contentPadding = PaddingValues(horizontal = 24.dp, vertical = 10.dp),
    modifier = Modifier.fillMaxWidth()
) { Text("提交") }
```

想全局统一改按钮颜色，正确做法是改 `MaterialTheme` 的 `colorScheme`，而不是一个个组件覆盖。

## 图标按钮与 FAB

```kotlin
IconButton(onClick = {}) {
    Icon(Icons.Default.Favorite, contentDescription = "收藏")
}

FloatingActionButton(onClick = {}) {
    Icon(Icons.Default.Add, contentDescription = "新增")
}
```

| 属性       | `IconButton`                        | `FloatingActionButton`             |
| ---------- | ----------------------------------- | ---------------------------------- |
| `onClick`  | 必填                                | 必填                               |
| `enabled`  | 禁用态                              | 禁用态                             |
| `colors`   | `IconButtonDefaults.iconButtonColors()` | `FloatingActionButtonDefaults.fabColors()` 或直接传 `containerColor` |
| `shape`    | -                                   | 默认 `CircleShape`                 |
| `modifier` | 常用 `Modifier.size(48.dp)` 保点击区 | 配 `Scaffold.floatingActionButton` |

## 常见坑

**1. 按钮宽度**：默认只包住内容，占满一行加 `Modifier.fillMaxWidth()`。

**2. 点击区域**：`IconButton` 默认有 48dp 最小点击区，符合无障碍规范，不要故意改小。

**3. 加载态**：`onClick` 里做耗时操作要用协程，配合 `enabled` 切加载态：

```kotlin
Button(onClick = { ... }, enabled = !loading) {
    if (loading) {
        CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp)
    } else {
        Text("提交")
    }
}
```
