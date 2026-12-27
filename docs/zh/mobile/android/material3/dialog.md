# 对话框 AlertDialog

`AlertDialog` 是 M3 的标准确认框，由 `showDialog` 状态控制显示。

## 基础用法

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

## 常用属性

| 属性              | 说明                                                       |
| ----------------- | ---------------------------------------------------------- |
| `onDismissRequest` | 点遮罩或按返回键时触发，必填；别忘把状态置回 false        |
| `title`           | 标题                                                       |
| `text`            | 正文                                                       |
| `confirmButton`   | 确认按钮，一般放右侧                                       |
| `dismissButton`   | 取消按钮                                                   |
| `icon`            | 标题上方的图标，如警告图标                                 |
| `shape`           | 圆角，默认 `AlertDialogDefaults.shape`                     |
| `containerColor`  | 背景色                                                     |
| `properties`      | `DialogProperties()` 控制是否可点遮罩关闭等                |

## 自定义对话框

需要完全自定义布局时用基础 `Dialog`：

```kotlin
Dialog(onDismissRequest = { showDialog = false }) {
    Surface(
        shape = RoundedCornerShape(16.dp),
        color = MaterialTheme.colorScheme.surface
    ) {
        Column(Modifier.padding(24.dp)) {
            Text("自定义内容")
            Button(onClick = { showDialog = false }) { Text("知道了") }
        }
    }
}
```

## 常见坑

**1. `onDismissRequest` 忘了重置状态**：点遮罩关闭后状态还是 true，再点按钮弹不出来。

**2. 对话框里直接改 UI 状态**：把状态变更放回调里传进去，保持单向数据流。

**3. 弹窗内容频繁重建**：`if (showDialog)` 写在状态上就行，Compose 只在状态变化时重组。
