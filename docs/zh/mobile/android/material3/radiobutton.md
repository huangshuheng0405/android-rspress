# 单选 RadioButton

单选场景，一组的选中值用一个 `String`/枚举/Int 管，不是一堆 boolean。

## 基础用法

```kotlin
val options = listOf("男", "女", "保密")
var selected by rememberSaveable { mutableStateOf("男") }

options.forEach { option ->
    Row(verticalAlignment = Alignment.CenterVertically) {
        RadioButton(
            selected = option == selected,
            onClick = { selected = option }
        )
        Text(option)
    }
}
```

## 常用属性

| 属性       | 说明                                                       |
| ---------- | ---------------------------------------------------------- |
| `selected` | 是否选中                                                   |
| `onClick`  | 点击回调，必填；注意是 `onClick`，不是 `onCheckedChange`   |
| `enabled`  | 禁用态                                                     |
| `colors`   | `RadioButtonDefaults.colors(selectedColor = ..., unselectedColor = ...)` |

## 常见坑

**1. 和 Checkbox 混用**：单选用 RadioButton（互斥），多选用 Checkbox（独立），别反了。

**2. 用错回调**：RadioButton 是 `onClick`，没有 `onCheckedChange`。
