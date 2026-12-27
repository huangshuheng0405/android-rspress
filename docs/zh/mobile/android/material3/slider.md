# 滑块 Slider

数值拖动条。`valueRange` 控制范围，`steps` 控制离散档位。

## 基础用法

```kotlin
var volume by rememberSaveable { mutableFloatStateOf(0.5f) }

Slider(
    value = volume,
    onValueChange = { volume = it },
    valueRange = 0f..100f
)
```

## 常用属性

| 属性                    | 说明                                                       |
| ----------------------- | ---------------------------------------------------------- |
| `value`                 | 当前值                                                     |
| `onValueChange`         | 拖动回调，必填                                             |
| `valueRange`            | 取值范围，默认 `0f..1f`                                    |
| `steps`                 | 中间档位数（>0 为离散，0 为连续），如 4 表示 0~100 共 6 档  |
| `onValueChangeFinished` | 松手时的回调，适合在此保存/请求                            |
| `enabled`               | 禁用态                                                     |
| `colors`                | `SliderDefaults.colors(thumbColor = ..., activeTrackColor = ...)` |

## 显示数值

```kotlin
var value by rememberSaveable { mutableFloatStateOf(20f) }

Column {
    Text("数值：${value.toInt()}")
    Slider(
        value = value,
        onValueChange = { value = it },
        valueRange = 0f..100f,
        steps = 4          // 0/20/40/60/80/100 六档
    )
}
```

## 常见坑

**1. `value` 超出 `valueRange`**：value 必须在 range 内，否则抛异常。

**2. 拖动中频繁请求**：`onValueChange` 在拖动全程触发，网络请求放 `onValueChangeFinished`。
