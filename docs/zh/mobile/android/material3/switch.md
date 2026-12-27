# 开关 Switch

双状态开关。状态用 `rememberSaveable` 保存，旋转屏幕不丢。

## 基础用法

```kotlin
var checked by rememberSaveable { mutableStateOf(false) }

Switch(
    checked = checked,
    onCheckedChange = { checked = it }
)
```

## 常用属性

| 属性              | 说明                                                       |
| ----------------- | ---------------------------------------------------------- |
| `checked`         | 开关状态                                                   |
| `onCheckedChange` | 状态变化回调，必填                                         |
| `enabled`         | 禁用态                                                     |
| `colors`          | `SwitchDefaults.colors(checkedTrackColor = ..., checkedThumbColor = ...)` |
| `thumbContent`    | 滑块上的自定义图标（通常不放）                             |
| `modifier`        | 尺寸、对齐                                                 |

## 设置项示例

Switch 常用于设置页，配 Row 和文字：

```kotlin
Row(
    verticalAlignment = Alignment.CenterVertically,
    modifier = Modifier.fillMaxWidth()
) {
    Column(Modifier.weight(1f)) {
        Text("推送通知", style = MaterialTheme.typography.titleMedium)
        Text("接收新消息提醒", style = MaterialTheme.typography.bodySmall)
    }
    Switch(checked = enabled, onCheckedChange = { enabled = it })
}
```

## 常见坑

**1. 状态用 `remember`**：旋转屏幕后开关复位，要用 `rememberSaveable`。

**2. 整行可点与开关冲突**：给 Row 加 `clickable` 会和 Switch 自身点击冲突，要么用 `Modifier.toggleable` 替代，要么只让 Switch 可点。
