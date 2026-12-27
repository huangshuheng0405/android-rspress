# 卡片 Card

三种变体：`Card`（默认填充）、`ElevatedCard`（带阴影）、`OutlinedCard`（描边，适合密集列表）。

## 基础用法

```kotlin
Card(onClick = { /* 跳转详情 */ }) {
    Column(Modifier.padding(16.dp)) {
        Text("标题", style = MaterialTheme.typography.titleMedium)
        Text("副标题", style = MaterialTheme.typography.bodyMedium)
    }
}

ElevatedCard { ... }   // 带阴影，浮起感更强
OutlinedCard { ... }   // 描边，适合密集列表
```

## 常用属性

| 属性        | 说明                                                       |
| ----------- | ---------------------------------------------------------- |
| `onClick`   | 传入后整卡可点击（带涟漪），不传是纯容器                   |
| `enabled`   | `false` 时禁用点击和涟漪                                   |
| `shape`     | 圆角，默认 `CardDefaults.shape`（12dp）                    |
| `colors`    | `CardDefaults.cardColors(containerColor = ...)`            |
| `elevation` | 阴影，`CardDefaults.cardElevation()`（`OutlinedCard` 无此参数） |
| `border`    | 描边，`BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant)` |
| `modifier`  | 宽高、外边距等                                             |

```kotlin
Card(
    onClick = { },
    shape = RoundedCornerShape(16.dp),
    colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surfaceVariant),
    border = BorderStroke(1.dp, MaterialTheme.colorScheme.outlineVariant),
    modifier = Modifier.fillMaxWidth()
) { ... }
```

## ListItem

`ListItem` 适合标准的两行/三行列表（实验性 API，需 `@OptIn`）：

```kotlin
ListItem(
    headlineContent = { Text("张三") },
    supportingContent = { Text("13800000000") },
    leadingContent = { Icon(Icons.Default.Person, null) },
    trailingContent = { Text("在线") }
)
```

| 属性                 | 说明           |
| -------------------- | -------------- |
| `headlineContent`    | 主标题         |
| `supportingContent`  | 副标题/第二行  |
| `overlineContent`    | 主标题上方小字 |
| `leadingContent`     | 左侧图标/头像  |
| `trailingContent`    | 右侧内容       |

## 常见坑

**1. 卡片间距**：Card 默认无外边距，多个卡片排列记得用 `Modifier.padding` 或 `Arrangement.spacedBy`。

**2. 嵌套点击**：Card 有 `onClick` 时内部再放 Button，点击事件会冲突，两种交互二选一。
