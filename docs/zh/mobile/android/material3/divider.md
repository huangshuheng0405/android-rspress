# 分割线 Divider

M3 里不叫 `Divider` 了，拆成 `HorizontalDivider` 和 `VerticalDivider`。

## 基础用法

```kotlin
HorizontalDivider()                                  // 默认 1dp 横线
HorizontalDivider(thickness = 2.dp)                  // 粗线
HorizontalDivider(color = MaterialTheme.colorScheme.outlineVariant)
VerticalDivider()                                    // 竖线，用于行内分隔
```

## 常用属性

| 属性        | 说明                                   |
| ----------- | -------------------------------------- |
| `thickness` | 粗细，默认 `1.dp`                      |
| `color`     | 颜色，默认 `outlineVariant`            |
| `modifier`  | 宽度/内边距                            |

## 常见用法

```kotlin
// 列表项之间
Column {
    ListItem(...)
    HorizontalDivider()
    ListItem(...)
}

// 文字中间的分隔符
Row(verticalAlignment = Alignment.CenterVertically) {
    Text("登录")
    VerticalDivider(
        modifier = Modifier.height(16.dp).padding(horizontal = 12.dp)
    )
    Text("注册")
}
```

## 常见坑

**1. 用了 M2 的 `Divider`**：M3 里没有 `Divider` 了，编译找不到符号。

**2. LazyColumn 里放分割线**：把 `HorizontalDivider()` 放在 item 里即可，`LazyColumn` 没有原生 divider 参数。
