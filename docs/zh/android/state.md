# State

Compose 里的“状态”指的是**能触发重组的可观察数据**。普通变量改了不会通知 Compose，只有 `State` 类型的数据变化，Compose 才知道要重新执行读取它的函数。

## State 是什么

`State<T>` 是一个只读接口，内部就一个 `.value`；`MutableState<T>` 在它基础上加了可写能力。

```kotlin
val count = mutableStateOf(0)   // MutableState<Int>

Text("${count.value}")          // 读取 → 订阅：count 变了，这个 Text 所在函数会重组
count.value = 1                 // 写入 → 触发重组
```

关键机制是**读取即订阅**：Compose 在执行 Composable 时会记录“谁读了哪个 State”，等这个 State 变化，只重组读过它的那部分。

底层是快照（Snapshot）系统：同一帧内多次修改会合并提交，保证一次重组里读到的数据是一致的，不会出现读到一半被人改掉的情况。

## 创建状态

| API                         | 返回类型                 | 说明                                                                     |
| --------------------------- | ------------------------ | ------------------------------------------------------------------------ |
| `mutableStateOf(0)`         | `MutableState<Int>`      | 通用写法，会装箱                                                         |
| `mutableIntStateOf(0)`      | `MutableIntState`        | 基本类型专用，避免装箱；`Long`/`Float`/`Double`/`Boolean` 也各有对应版本 |
| `mutableStateListOf<T>()`   | `SnapshotStateList<T>`   | 可观察的列表，增删改会触发重组                                           |
| `mutableStateMapOf<K, V>()` | `SnapshotStateMap<K, V>` | 可观察的 Map                                                             |

**新代码优先用专用版本**（`mutableIntStateOf` 这类），省掉装箱开销。

## remember 家族

状态对象必须能在重组之间存活，否则每次重组都是新的，值就丢了。

### remember

```kotlin
var count by remember { mutableIntStateOf(0) }
```

只在**重组之间**记住。屏幕旋转、Activity 重建时 `remember` 会丢。

### remember(key)

key 变化时重新计算，适合派生数据：

```kotlin
val formatted = remember(user.id) { formatUser(user) }
```

`user.id` 不变就不重复计算；变了就丢掉旧结果重算。

### rememberSaveable

需要跨配置变更、甚至跨进程重建时用：

```kotlin
var keyword by rememberSaveable { mutableStateOf("") }
```

|                    | `remember`   | `rememberSaveable`            |
| ------------------ | ------------ | ----------------------------- |
| 跨重组             | ✅           | ✅                            |
| 跨配置变更（转屏） | ❌           | ✅                            |
| 跨进程重建         | ❌           | ✅（存进 Bundle）             |
| 存储位置           | Compose 内部 | `SavedStateRegistry` / Bundle |
| 适合               | 临时 UI 状态 | 输入框文字、开关、滚动位置    |

只适合**少量、可序列化**的数据。数据一多、或者逻辑复杂，就该放进 ViewModel。

### rememberUpdatedState

在长时间运行的 Effect 里想拿到**最新的** lambda，又不希望它变化时重启 Effect：

```kotlin
@Composable
fun Timer(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    LaunchedEffect(Unit) {          // 只启动一次
        delay(1000)
        currentOnTimeout()          // 调用的是最新的 onTimeout
    }
}
```

如果直接把 `onTimeout` 写进 `LaunchedEffect(onTimeout)`，每次重组回调都是新对象，Effect 会被反复取消重启。

## State Hoisting

把状态从 Composable 内部“提升”到它的调用者，让 Composable 变成无状态的。

```kotlin
// ❌ 有状态：自己管 text，外部拿不到，也难预览和测试
@Composable
fun SearchBar() {
    var text by remember { mutableStateOf("") }
    OutlinedTextField(value = text, onValueChange = { text = it })
}

// ✅ 无状态：状态和事件都由外部传入
@Composable
fun SearchBar(
    query: String,                         // 状态向下流
    onQueryChange: (String) -> Unit,       // 事件向上流
    modifier: Modifier = Modifier
) {
    OutlinedTextField(value = query, onValueChange = onQueryChange, modifier = modifier)
}
```

标准模式是 `value` + `onValueChange`，布尔类控件用 `checked` + `onCheckedChange`。

**为什么要提升：**

- **单一数据源**：状态只有一份，不会出现子组件和父组件各存一份、互相不同步。
- **可复用**：`SearchBar` 不再绑定死具体状态，换成搜索历史、筛选框都能用。
- **可测试、可预览**：直接传参数就能渲染各种情况，`@Preview` 里不用起 ViewModel。
- **可提升到 ViewModel**：状态继续往上走一步，就变成 `StateFlow`，跨配置变更也不丢。

**提升到哪一层：** 到**所有需要读它的 Composable 的最近共同父级**。只有一处用，就留在原地（状态提升不是越多越好）；跨页面共享，就提到 ViewModel。

状态向下流动，事件向上流动，这就是**单向数据流**。

## 状态容器

多个相关状态零散地定义，会让函数签名膨胀。用一个数据类把界面状态打包：

```kotlin
data class UiState(
    val loading: Boolean = false,
    val items: List<Item> = emptyList(),
    val error: String? = null
)

@Composable
fun ListScreen(state: UiState, onRetry: () -> Unit) {
    when {
        state.loading -> Loading()
        state.error != null -> ErrorView(state.error, onRetry)
        else -> ItemList(state.items)
    }
}
```

这种 `UiState` 通常由 ViewModel 里的 `StateFlow` 提供，写法见 [ViewModel](./viewModel.md)。

## derivedStateOf

当“依赖的状态变了，但计算结果没变”时，`derivedStateOf` 可以避免多余的重组。

```kotlin
val listState = rememberLazyListState()

// 只有 true/false 翻转时才触发重组，而不是每次滚动都触发
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}

if (showButton) {
    ScrollToTopButton { scope.launch { listState.animateScrollToItem(0) } }
}
```

不加 `derivedStateOf` 的话，`firstVisibleItemIndex` 每变一次，读取它的地方就重组一次。

## 常见坑

**1. 直接改 List 里的内容不会触发重组**

```kotlin
// ❌ 列表内容变了，但 State 对象没变，Compose 不知道
var items by remember { mutableStateOf(mutableListOf<String>()) }
items.add("new")

// ✅ 要么换一个新列表（data class / 不可变集合的思路）
items = items + "new"

// ✅ 要么用可观察集合
val items = remember { mutableStateListOf<String>() }
items.add("new")
```

**2. 状态读取的位置决定重组范围**

```kotlin
// ❌ 在父层读取，滚动时整个父函数重组
val offset = listState.firstVisibleItemScrollOffset
Box(Modifier.offset(y = (-offset).dp)) { LazyColumn(state = listState) { ... } }

// ✅ 把读取推迟到 lambda 里，只重组布局阶段需要的那部分
Box(Modifier.offset { IntOffset(0, -listState.firstVisibleItemScrollOffset) }) {
    LazyColumn(state = listState) { ... }
}
```

**3. 不要在 Composable 函数体里写状态**

```kotlin
// ❌ 重组时又写状态 → 无限重组
@Composable
fun Bad() {
    var count by remember { mutableIntStateOf(0) }
    count++
}
```

写状态只能发生在事件回调、Effect 里。

**4. `by` 要用在 `var` 上**

```kotlin
var count by remember { mutableIntStateOf(0) }          // ✅
val count by remember { mutableIntStateOf(0) }          // ❌ 编译不过，val 不能委托给可写属性
```

**5. 传对象时保持不可变**

`data class` 的字段用 `val`，改状态时整体替换（`state.copy(x = 1)`）。可变对象被原地修改，Compose 察觉不到。
