# 图片 Image

`Image` 来自 `androidx.compose.foundation`，不是 material3 包。网络图片一般配 Coil 的 `AsyncImage`。

## 本地资源

```kotlin
Image(
    painter = painterResource(R.drawable.logo),
    contentDescription = "Logo",
    modifier = Modifier.size(80.dp)
)
```

## 网络图片（Coil）

```kotlin
// 依赖
implementation("io.coil-kt:coil-compose:2.7.0")

AsyncImage(
    model = "https://example.com/avatar.png",
    contentDescription = "头像",
    modifier = Modifier.size(48.dp).clip(CircleShape)
)
```

## 常用属性

| 属性                 | 说明                                                         |
| -------------------- | ------------------------------------------------------------ |
| `painter`            | 图片来源，本地资源用 `painterResource(R.drawable.xxx)`       |
| `contentDescription` | 无障碍朗读文本；纯装饰图传 `null`                            |
| `contentScale`       | 怎么塞进指定尺寸：`Crop` / `Fit` / `FillBounds` / `FillWidth` / `FillHeight` |
| `alignment`          | 图片在区域内的对齐，默认 `Alignment.Center`，配 `Crop` 决定裁哪边 |
| `alpha`              | 透明度 0f~1f                                                 |
| `colorFilter`        | 着色，如 `ColorFilter.tint()`                                |
| `modifier`           | 尺寸、圆角 `clip` 等                                         |

`AsyncImage` 在 `Image` 基础上还支持：

| 属性          | 说明                        |
| ------------- | --------------------------- |
| `model`       | 图片来源，传 URL 或 `ImageRequest` |
| `placeholder` | 加载中显示的 painter        |
| `error`       | 加载失败显示的 painter      |
| `fallback`    | `model` 为 null 时显示的 painter |

## 裁剪与缩放

| `contentScale` | 效果                             |
| -------------- | -------------------------------- |
| `Crop`         | 填满区域，超出裁掉（头像、banner） |
| `Fit`          | 完整显示，可能留白（商品图）     |
| `FillBounds`   | 拉伸变形，一般不用               |
| `FillWidth` / `FillHeight` | 只填满一边，另一边超出 |

```kotlin
Image(
    painter = painterResource(R.drawable.banner),
    contentDescription = null,
    contentScale = ContentScale.Crop,
    alignment = Alignment.Center,    // Crop 时决定裁哪边
    modifier = Modifier
        .fillMaxWidth()
        .height(180.dp)
        .clip(RoundedCornerShape(12.dp))
)
```

## 圆角与形状

```kotlin
Modifier.clip(RoundedCornerShape(12.dp))   // 圆角
Modifier.clip(CircleShape)                 // 圆形头像
```

## 常见坑

**1. 忘了 `contentDescription`**：lint 警告、无障碍测试过不了，装饰图明确传 `null`。

**2. 列表大图不压缩**：Coil 按控件尺寸自动采样；原生 `painterResource` 加载大图占内存，列表里优先 `AsyncImage`。

**3. `clip` 顺序**：`clip` 放在 `shadow` / `border` 之后会一起被裁掉，注意 Modifier 顺序。
