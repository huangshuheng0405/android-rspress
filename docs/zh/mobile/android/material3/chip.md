# Chip

标签/筛选控件。常见四种：`AssistChip`（辅助信息）、`FilterChip`（筛选，有选中态）、`InputChip`（可删除的输入项）、`SuggestionChip`（建议选项）。M3 默认填充样式，还有带阴影的 `ElevatedXxx` 版本。

## 基础用法

```kotlin
AssistChip(
    onClick = { /* 查看帮助 */ },
    label = { Text("如何操作") },
    leadingIcon = { Icon(Icons.Default.Info, contentDescription = null) }
)

var selected by rememberSaveable { mutableStateOf(false) }
FilterChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("只看未读") }
)

InputChip(
    selected = selected,
    onClick = { selected = !selected },
    label = { Text("标签") },
    trailingIcon = { Icon(Icons.Default.Close, contentDescription = "删除") }
)
```

## 常用属性

| 属性           | 说明                                                       |
| -------------- | ---------------------------------------------------------- |
| `onClick`      | 点击回调，必填                                             |
| `label`        | 文字，必填                                                 |
| `selected`     | 选中态（`FilterChip` / `InputChip`）                       |
| `leadingIcon`  | 左侧图标，`FilterChip` 选中时自动替换成对勾                |
| `trailingIcon` | 右侧图标，`InputChip` 放删除                               |
| `enabled`      | 禁用态                                                     |
| `shape`        | 默认全圆角胶囊形                                           |
| `colors`       | `FilterChipDefaults.filterChipColors(...)` 等，可改容器/文字色 |

## 使用场景

| 组件             | 场景                             |
| ---------------- | -------------------------------- |
| `AssistChip`     | 展示辅助信息，如"最新""热门"     |
| `FilterChip`     | 多选筛选，如筛选标签             |
| `InputChip`      | 可输入的标签，如已输入的搜索词   |
| `SuggestionChip` | 建议选项，如"你可能想看"         |

## 常见坑

**1. FilterChip 选中图标**：选中时自动在 `leadingIcon` 位置显示对勾，原来的图标会被替换，这是默认行为。
