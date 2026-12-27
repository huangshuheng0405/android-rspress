# 图标 Icon

Compose 的图标用 `Icon` 组件 + `Icons` 内置图标集。图标是矢量（`ImageVector`），任意尺寸缩放不糊，默认跟随文字颜色。

## 添加依赖

图标库是 `material` 包（和 M2 共用，M3 没有单独的图标库），版本由 compose-bom 锁定：

| 库                                           | 内容                        | 什么时候用                     |
| -------------------------------------------- | --------------------------- | ------------------------------ |
| `material-icons-core`                        | 约 100 个常用图标           | 默认只加这个                   |
| `material-icons-extended`                    | 约 2000 个全量图标          | 用到冷门图标才加               |

```kotlin
implementation("androidx.compose.material:material-icons-core")
// 用到冷门图标（如 QrCodeScanner）再加：
// implementation("androidx.compose.material:material-icons-extended")
```

extended 全量较大，但 release 构建会被 R8 压缩、只保留用到的图标；代价是 debug 构建变慢，所以按需加。

## 基础用法

```kotlin
Icon(
    imageVector = Icons.Filled.Search,
    contentDescription = "搜索"
)
```

每个图标有五种风格，通过不同命名空间区分：

```kotlin
Icons.Filled.Home       // 实心，默认最常用
Icons.Outlined.Home     // 描边
Icons.Rounded.Home      // 圆角
Icons.Sharp.Home        // 直角
Icons.TwoTone.Home      // 双色
```

图标名和 [Material Icons 官网](https://fonts.google.com/icons) 一致，比如官网上叫 `delete_forever`，代码里就是 `Icons.Filled.DeleteForever`（下划线转驼峰）。

## 常用属性

| 属性               | 说明                                                     |
| ------------------ | -------------------------------------------------------- |
| `imageVector`      | 图标本体，`Icons.风格.图标名`                            |
| `contentDescription` | 无障碍描述，必填；纯装饰图标填 `null`                    |
| `tint`             | 着色，默认跟随文字色，改色用 `tint = Color(0xFFFF0000)`  |
| `modifier`         | 尺寸、内边距等，常用 `Modifier.size(24.dp)`              |

```kotlin
Icon(
    imageVector = Icons.Filled.Warning,
    contentDescription = "警告",
    tint = MaterialTheme.colorScheme.error,
    modifier = Modifier.size(32.dp)
)
```

改图标颜色优先用主题角色（`error`、`primary` 这种），不要 `Color(0x...)` 硬编码。

## 图标按钮

单独一个图标可点击时，用 `IconButton` 而不是给 `Icon` 包一层 `clickable`——它自带 48dp 最小点击区和涟漪效果：

```kotlin
IconButton(onClick = { /* 删除 */ }) {
    Icon(Icons.Filled.Delete, contentDescription = "删除")
}
```

带文字和图标一起点，就用普通 `Button`，把图标放在 `Text` 前面：

```kotlin
Button(onClick = {}) {
    Icon(Icons.Filled.Add, contentDescription = null)  // 文字已说明，图标算装饰
    Spacer(Modifier.width(8.dp))
    Text("新增")
}
```

## 常见坑

**1. 图标找不到（`Unresolved reference: Home`）**

`material-icons-core` 只带约 100 个最常用的，冷门图标在 `extended` 里（见上面「添加依赖」）。查图标名去 [Material Icons 官网](https://fonts.google.com/icons)。

**2. 图标用得少就别加 extended**

只为两三个图标引入全量库不划算，可以改用 `painterResource(R.drawable.xxx)` 引用自己的矢量资源（Android Studio 的 Vector Asset 可以导入 Material 图标生成 xml）。

**3. 不写 `contentDescription` 有 lint 警告**

有实际含义的图标（如"删除"按钮）一定要写，读屏软件会读它；装饰性的填 `null` 明确声明"这个图标不用读"，两样都不能省。

**4. 图标颜色不对**

`Icon` 默认用 `LocalContentColor`，也就是跟着父容器的内容色走。在 `Button` 里自动变白字、在 `Card` 里自动变黑字——发现颜色不对先检查 `tint` 是不是被显式覆盖了，或者父容器 `contentColor` 设置有问题。

**5. 尺寸别乱设**

图标按 dp 设计：AppBar 里 24dp、FAB 里 24dp、列表项 24dp。用 `Modifier.size()` 缩放即可，矢量不会糊，但别小于 18dp，可读性差。
