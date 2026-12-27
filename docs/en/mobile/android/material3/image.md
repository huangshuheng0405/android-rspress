# Image

`Image` comes from `androidx.compose.foundation`, not material3. Network images usually use Coil's `AsyncImage`.

## Local resources

```kotlin
Image(
    painter = painterResource(R.drawable.logo),
    contentDescription = "Logo",
    modifier = Modifier.size(80.dp)
)
```

## Network images (Coil)

```kotlin
// dependency
implementation("io.coil-kt:coil-compose:2.7.0")

AsyncImage(
    model = "https://example.com/avatar.png",
    contentDescription = "Avatar",
    modifier = Modifier.size(48.dp).clip(CircleShape)
)
```

## Common properties

| Property             | Description                                                  |
| -------------------- | ------------------------------------------------------------ |
| `painter`            | Image source; for local resources use `painterResource(R.drawable.xxx)` |
| `contentDescription` | Accessibility text; pass `null` for purely decorative images |
| `contentScale`       | How to fit into the given size: `Crop` / `Fit` / `FillBounds` / `FillWidth` / `FillHeight` |
| `alignment`          | Alignment inside the bounds, default `Alignment.Center`; with `Crop`, determines which side is kept |
| `alpha`              | Opacity 0f–1f                                                |
| `colorFilter`        | Tinting, e.g. `ColorFilter.tint()`                           |
| `modifier`           | Size, rounded corners via `clip`, etc.                       |

`AsyncImage` adds on top of `Image`:

| Property      | Description                                      |
| ------------- | ------------------------------------------------ |
| `model`       | Image source: URL or `ImageRequest`              |
| `placeholder` | Painter shown while loading                      |
| `error`       | Painter shown when loading fails                 |
| `fallback`    | Painter shown when `model` is null               |

## Cropping and scaling

| `contentScale` | Effect                                                |
| -------------- | ----------------------------------------------------- |
| `Crop`         | Fill the bounds, crop the overflow (avatars, banners) |
| `Fit`          | Show the whole image, may leave blank space (product images) |
| `FillBounds`   | Stretch and distort; rarely used                      |
| `FillWidth` / `FillHeight` | Fill only one dimension, overflowing the other |

```kotlin
Image(
    painter = painterResource(R.drawable.banner),
    contentDescription = null,
    contentScale = ContentScale.Crop,
    alignment = Alignment.Center,    // determines which side is kept when cropping
    modifier = Modifier
        .fillMaxWidth()
        .height(180.dp)
        .clip(RoundedCornerShape(12.dp))
)
```

## Rounded corners and shapes

```kotlin
Modifier.clip(RoundedCornerShape(12.dp))   // rounded corners
Modifier.clip(CircleShape)                 // circular avatar
```

## Common pitfalls

**1. Forgetting `contentDescription`**: lint warnings and accessibility tests fail; explicitly pass `null` for decorative images.

**2. Large images in lists without compression**: Coil samples automatically based on view size; raw `painterResource` loads large images into memory, so prefer `AsyncImage` in lists.

**3. `clip` ordering**: a `clip` placed after `shadow` / `border` clips them too; mind Modifier order.
