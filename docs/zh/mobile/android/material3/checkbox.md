# 复选 Checkbox

多选场景。一组的选中状态用 `Set` 管理。还有三态 `TriStateCheckbox`（全选/半选）。

## 基础用法

```kotlin
var checked by rememberSaveable { mutableStateOf(false) }

Checkbox(
    checked = checked,
    onCheckedChange = { checked = it }
)
```

## 一组多选

```kotlin
val options = listOf("通知", "邮件", "短信")
var selected by rememberSaveable { mutableStateOf(setOf<String>()) }

options.forEach { option ->
    Row(verticalAlignment = Alignment.CenterVertically) {
        Checkbox(
            checked = option in selected,
            onCheckedChange = { checked ->
                selected = if (checked) selected + option else selected - option
            }
        )
        Text(option)
    }
}
```

## 常用属性

| 属性              | 说明                                                       |
| ----------------- | ---------------------------------------------------------- |
| `checked`         | 选中状态                                                   |
| `onCheckedChange` | 状态变化回调，必填                                         |
| `enabled`         | 禁用态                                                     |
| `colors`          | `CheckboxDefaults.colors(checkedColor = ..., uncheckedColor = ...)` |

## 全选（三态）

```kotlin
val allChecked = selected.size == options.size
val noneChecked = selected.isEmpty()

TriStateCheckbox(
    state = if (allChecked) ToggleableState.On
            else if (noneChecked) ToggleableState.Off
            else ToggleableState.Indeterminate,
    onClick = {
        selected = if (allChecked) emptySet() else options.toSet()
    }
)
```

## 常见坑

**1. 一组状态拆成多个 boolean**：数量一多难维护，用 `Set` 统一管。

**2. 和单选用混**：多选用 Checkbox（独立），单选用 RadioButton（互斥）。
