# Snackbar

轻提示，可带操作按钮（如"撤销"）。需要一个 `SnackbarHostState`，并挂在 `Scaffold` 的 `snackbarHost` 上。

## 基础用法

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { padding ->
    Button(onClick = {
        scope.launch {
            snackbarHostState.showSnackbar(
                message = "已保存",
                actionLabel = "撤销",
                duration = SnackbarDuration.Short
            )
        }
    }) { Text("保存") }
}
```

## showSnackbar 参数

| 参数                | 说明                                                       |
| ------------------- | ---------------------------------------------------------- |
| `message`           | 提示文字，必填                                             |
| `actionLabel`       | 操作按钮文字，如"撤销"；返回 `SnackbarResult` 判断是否点了它 |
| `withDismissAction` | `true` 时显示关闭图标                                      |
| `duration`          | `Short`（约 4s）/ `Long`（约 10s）/ `Indefinite`（一直显示） |

`showSnackbar` 是挂起函数，会等到 Snackbar 消失才返回，所以要在协程里调用；返回值是 `SnackbarResult`，用户点了 `actionLabel` 是 `ActionPerformed`，超时消失是 `Dismissed`：

```kotlin
scope.launch {
    val result = snackbarHostState.showSnackbar("已删除", actionLabel = "撤销")
    if (result == SnackbarResult.ActionPerformed) {
        // 用户点了撤销，恢复数据
    }
}
```

## 常见坑

**1. 没挂在 Scaffold 上**：不传 `snackbarHost`，Snackbar 永远不会显示。

**2. 连续调用被排队**：`showSnackbar` 挂起时再调用会排队，等上一条消失才显示下一条；想要立即替换先 `snackbarHostState.currentSnackbarData?.dismiss()`。

**3. 忘了协程作用域**：`showSnackbar` 是挂起函数，不能直接在 `onClick` 里调，要 `scope.launch`。
