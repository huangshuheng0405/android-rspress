# 进度条 ProgressIndicator

两种：`CircularProgressIndicator`（环形）和 `LinearProgressIndicator`（线性）。传 `progress` 是确定进度，不传是无限循环动画。

## 基础用法

```kotlin
CircularProgressIndicator()                     // 无限循环，加载中
LinearProgressIndicator(progress = { 0.3f })    // 30% 进度
```

## 常用属性

| 属性          | 说明                                                       |
| ------------- | ---------------------------------------------------------- |
| `progress`    | `0f~1f` 的进度值；传 `null` 或不传 = 无限循环              |
| `color`       | 颜色，默认 `primary`                                       |
| `trackColor`  | 轨道颜色                                                   |
| `strokeWidth` | 粗细，默认 `4.dp`                                          |
| `strokeCap`   | 端点形状，`StrokeCap.Round` 圆头                           |
| `modifier`    | 尺寸；`Circular` 常配 `Modifier.size(24.dp)` 做小加载圈    |

## 常见用法

```kotlin
// 页面加载
if (loading) {
    Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        CircularProgressIndicator()
    }
}

// 按钮内小圈
Button(onClick = { }, enabled = !loading) {
    if (loading) {
        CircularProgressIndicator(
            modifier = Modifier.size(20.dp),
            strokeWidth = 2.dp
        )
    } else {
        Text("提交")
    }
}

// 下载进度
LinearProgressIndicator(
    progress = { downloaded / total },
    modifier = Modifier.fillMaxWidth()
)
```

## 常见坑

**1. `progress` 写死**：`progress` 是 lambda，要传会变化的状态，否则界面不动。

**2. 线性进度条不占满**：`LinearProgressIndicator` 默认不占满宽度，记得加 `Modifier.fillMaxWidth()`。

**3. 无限循环没有尺寸**：`CircularProgressIndicator` 默认 40dp，需要更小尺寸时用 `Modifier.size()`。
