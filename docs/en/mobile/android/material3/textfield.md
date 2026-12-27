# TextField

M3 has two text field components: `OutlinedTextField` (outlined style, most common) and `TextField` (filled style). Both are driven by `value` + `onValueChange`.

## Basic usage

```kotlin
var text by rememberSaveable { mutableStateOf("") }

OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Username") },
    modifier = Modifier.fillMaxWidth()
)
```

- `value` is the state and `onValueChange` updates it; the two must come as a pair.
- Use `rememberSaveable` rather than `remember`, so input survives rotation.

## Common properties

| Property                  | Description                                                |
| ------------------------- | ---------------------------------------------------------- |
| `value` / `onValueChange` | Input content and callback, required                       |
| `label`                   | Floating label                                             |
| `placeholder`             | Placeholder text shown when empty                          |
| `leadingIcon` / `trailingIcon` | Left/right icons; put clear button in `trailingIcon`  |
| `prefix` / `suffix`       | Fixed prefix/suffix text (e.g. `¥`)                        |
| `isError`                 | When `true`, border and text turn error color              |
| `supportingText`          | Helper text below, often paired with `isError` for validation |
| `singleLine`              | Single line, defaults to false                             |
| `maxLines` / `minLines`   | Line limits for multiline input                            |
| `enabled` / `readOnly`    | Disabled / read-only (readOnly can focus and copy)         |
| `keyboardOptions`         | Keyboard type, e.g. `KeyboardOptions(keyboardType = KeyboardType.Number)` |
| `keyboardActions`         | Keyboard actions, e.g. `KeyboardActions(onDone = { ... })` |
| `visualTransformation`    | Input transformation, e.g. `PasswordVisualTransformation()` hides the password |
| `shape`                   | Corner shape, default `TextFieldDefaults.shape`            |

## Validation example

```kotlin
var text by rememberSaveable { mutableStateOf("") }
val isTooLong = text.length > 20

OutlinedTextField(
    value = text,
    onValueChange = { text = it },
    label = { Text("Username") },
    placeholder = { Text("Enter your phone number") },
    leadingIcon = { Icon(Icons.Default.Person, contentDescription = null) },
    trailingIcon = {
        if (text.isNotEmpty()) {
            IconButton(onClick = { text = "" }) {
                Icon(Icons.Default.Clear, contentDescription = "Clear")
            }
        }
    },
    isError = isTooLong,
    supportingText = { Text(if (isTooLong) "Max 20 characters" else "") },
    singleLine = true,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
    modifier = Modifier.fillMaxWidth()
)
```

`isError` with `supportingText` gives validation feedback, friendlier than a Toast.

## Password field

```kotlin
OutlinedTextField(
    value = password,
    onValueChange = { password = it },
    label = { Text("Password") },
    visualTransformation = PasswordVisualTransformation(),
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
    singleLine = true
)
```

## Common pitfalls

**1. State not using `rememberSaveable`**: input is lost on rotation or process recreation.

**2. `value` / `onValueChange` not paired**: providing only the callback without `value` results in an empty field.

**3. Multiline field covered by the keyboard**: add `Modifier.imePadding()` to the content.
