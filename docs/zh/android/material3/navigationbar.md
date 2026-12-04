# 底部导航 NavigationBar

M3 里叫 `NavigationBar`，不是 M2 的 `BottomNavigation`。一般配 `NavHost` 用，写法见 [Navigation](../navigation.md)。

## 基础用法

```kotlin
data class TabItem(val label: String, val icon: ImageVector)

val items = listOf(
    TabItem("首页", Icons.Default.Home),
    TabItem("我的", Icons.Default.Person)
)
var selectedIndex by rememberSaveable { mutableIntStateOf(0) }

NavigationBar {
    items.forEachIndexed { index, item ->
        NavigationBarItem(
            selected = selectedIndex == index,
            onClick = { selectedIndex = index },
            icon = { Icon(item.icon, contentDescription = item.label) },
            label = { Text(item.label) }
        )
    }
}
```

## 常用属性

`NavigationBar`：

| 属性              | 说明         |
| ----------------- | ------------ |
| `containerColor`  | 底栏背景     |
| `tonalElevation`  | 底栏抬升阴影 |
| `modifier`        | 宽高等       |

`NavigationBarItem`：

| 属性              | 说明                                                       |
| ----------------- | ---------------------------------------------------------- |
| `selected`        | 是否选中，选中态文字变色 + 图标填充                        |
| `onClick`         | 点击回调，必填                                             |
| `icon`            | 图标，选中/未选中都传，内部自动切换填充样式                |
| `label`           | 文字，可传 null                                            |
| `alwaysShowLabel` | `true` 时未选中也显示文字                                  |
| `enabled`         | 禁用态                                                     |
| `colors`          | `NavigationBarItemDefaults.colors(selectedIconColor = ..., indicatorColor = ...)`，`indicatorColor` 是选中项的胶囊背景 |

## 常见坑

**1. 用了 M2 的 `BottomNavigation`**：和 M3 主题不兼容，颜色对不上。

**2. 箭头类图标没镜像**：用 `Icons.AutoMirrored.*` 系列。

**3. 切换页面状态丢失**：底栏切换一般用 `NavHost` 管页面；自己用 `when(selectedIndex)` 切换时，注意页面状态用 `rememberSaveable` 保存。
