# 文本输入 TextField

M3 有两个输入框组件：`OutlinedTextField`（描边样式，最常用）和 `TextField`（填充样式）。都需要 `value` + `onValueChange` 驱动。

## 基础用法

```kotlin
var text by rememberSaveable { mutableStateOf("") }

OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("用户名") },
    modifier = Modifier.fillMaxWidth()
)
```

- `value` 是状态，`onValueChange` 更新状态，两者必须成对。
- 用 `rememberSaveable` 而不是 `remember`，旋转屏幕后输入不丢。

## 常用属性

| 属性                  | 说明                                                       |
| --------------------- | ---------------------------------------------------------- |
| `value` / `onValueChange` | 输入内容与回调，必填                                    |
| `label`               | 悬浮标签                                                   |
| `placeholder`         | 未输入时的占位文字                                         |
| `leadingIcon` / `trailingIcon` | 左右图标；清空按钮放 `trailingIcon`                  |
| `prefix` / `suffix`   | 固定前后缀文字（如 `¥`）                                   |
| `isError`             | `true` 时边框和文字变 error 色                             |
| `supportingText`      | 底部辅助文字，常配 `isError` 做校验提示                    |
| `singleLine`          | 单行，默认 false                                           |
| `maxLines` / `minLines` | 行数限制，多行输入时用                                   |
| `enabled` / `readOnly` | 禁用 / 只读（readOnly 可聚焦可复制）                       |
| `keyboardOptions`     | 键盘类型，如 `KeyboardOptions(keyboardType = KeyboardType.Number)` |
| `keyboardActions`     | 键盘动作，如 `KeyboardActions(onDone = { ... })`           |
| `visualTransformation`| 输入转换，如 `PasswordVisualTransformation()` 隐藏密码     |
| `shape`               | 圆角，默认 `TextFieldDefaults.shape`                       |

## 校验示例

```kotlin
var text by rememberSaveable { mutableStateOf("") }
val isTooLong = text.length > 20

OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("用户名") },
    placeholder = { Text("请输入手机号") },
    leadingIcon = { Icon(Icons.Default.Person, contentDescription = null) },
    trailingIcon = {
        if (text.isNotEmpty()) {
            IconButton(onClick = { text = "" }) {
                Icon(Icons.Default.Clear, contentDescription = "清空")
            }
        }
    },
    isError = isTooLong,
    supportingText = { Text(if (isTooLong) "最多 20 个字" else "") },
    singleLine = true,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
    modifier = Modifier.fillMaxWidth()
)
```

`isError` 配合 `supportingText` 做校验提示，比弹 Toast 友好。

## 密码框

```kotlin
OutlinedTextField(
    value = password,
    onValueChange = { password = it },
    label = { Text("密码") },
    visualTransformation = PasswordVisualTransformation(),
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
    singleLine = true
)
```

## 常见坑

**1. 状态没用 `rememberSaveable`**：旋转屏幕或进程重建后输入内容丢失。

**2. `value` / `onValueChange` 没成对**：只给回调不给 value，输入框不显示内容。

**3. 多行输入框被键盘挡住**：给内容加 `Modifier.imePadding()`。
