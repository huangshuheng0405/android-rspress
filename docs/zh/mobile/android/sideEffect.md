# 副作用

Composable 会被反复执行、可能在任意时机被跳过或取消，所以**函数体里只能描述界面，不能直接“做事”**。发请求、写数据库、弹 Toast、注册监听器，这些统称**副作用**，必须交给专门的 API，让 Compose 知道什么时候执行、什么时候清理。

一个简单的判断标准：**这段代码执行两次会不会出问题？** 会，就该放进 Effect。

## 执行时机总览

| API                      | 触发时机            | 能否挂起 | 自动清理                    | 典型场景                    |
| ------------------------ | ------------------- | -------- | --------------------------- | --------------------------- |
| `LaunchedEffect`         | 进入组合 / key 变化 | 是       | 离开组合树或 key 变化时取消 | 加载数据、动画、延时        |
| `rememberCoroutineScope` | 手动调用时          | 是       | 随 Composable 离开取消      | 点击事件里启动协程          |
| `DisposableEffect`       | 进入组合 / key 变化 | 否       | `onDispose` 回调            | 注册/注销监听、开关资源     |
| `SideEffect`             | 每次成功重组后      | 否       | 无                          | 把状态同步给非 Compose 系统 |
| `produceState`           | 进入组合 / key 变化 | 是       | 自动                        | 把回调式 API 转成 State     |
| `snapshotFlow`           | 在协程里监听状态    | —        | 随所在协程                  | 状态 → 流，做防抖/节流      |

## LaunchedEffect

进入组合时执行一次，key 变化时重新执行。

```kotlin
@Composable
fun UserScreen(userId: String, viewModel: UserViewModel) {
    LaunchedEffect(userId) {
        viewModel.load(userId)   // userId 变化时重新加载
    }
}
```

它的协程和 Composable 的生命周期绑定：**Composable 离开组合树时协程自动取消**；key 变化时，旧协程取消、新协程启动。所以可以直接在里面写 `delay`、`await`、循环。

### key 怎么给

| 写法                     | 行为                   |
| ------------------------ | ---------------------- |
| `LaunchedEffect(Unit)`   | 只在进入组合时执行一次 |
| `LaunchedEffect(userId)` | `userId` 变化时重跑    |
| `LaunchedEffect(a, b)`   | 任一 key 变化就重跑    |

关键点：**Effect 里用到的外部参数，必须出现在 key 里**，否则参数变了它不会重跑。

```kotlin
// ❌ userId 变了，这里不会重新加载
LaunchedEffect(Unit) { viewModel.load(userId) }

// ✅
LaunchedEffect(userId) { viewModel.load(userId) }
```

### 不要用它处理点击事件

`LaunchedEffect` 是“进入就执行”，而点击是“用户触发才执行”。点击逻辑应该用 `rememberCoroutineScope`。

## rememberCoroutineScope

拿一个和当前 Composable **同生命周期**的协程作用域，手动在事件回调里启动协程。

```kotlin
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch { /* 点击触发的协程 */ }
}) { Text("加载") }
```

- 不会自动执行，只在你调用 `launch` 时才跑。
- Composable 离开组合树时，这个 scope 会被取消，里面未完成的协程一起结束，不会泄漏。
- 和 `LaunchedEffect` 的分工：**进入时做 → LaunchedEffect，事件触发做 → rememberCoroutineScope**。

## DisposableEffect

需要成对操作的副作用：注册了就要注销，打开了就要关闭。

```kotlin
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -> ... }
    lifecycleOwner.lifecycle.addObserver(observer)

    onDispose {
        lifecycleOwner.lifecycle.removeObserver(observer)
    }
}
```

- `onDispose` **必须实现**，它是唯一能保证清理的地方。
- key 变化时，会先执行旧的 `onDispose`，再执行新的 Effect。
- 典型场景：`addObserver` / `removeObserver`、`registerReceiver` / `unregisterReceiver`、`MediaPlayer.release()`、相机 `open` / `close`。

## SideEffect

每次**成功重组后**同步执行。

```kotlin
SideEffect {
    // 每次重组成功后调用，适合把 Compose 状态同步给非 Compose 系统
}
```

用在“界面已经按最新状态画完了，顺手把同样的信息告诉外部”的场景，比如埋点、同步给第三方 SDK、更新外部缓存。

它不能挂起，也不该修改状态（会触发重组）。多数情况下你其实需要的是 `LaunchedEffect`，`SideEffect` 用得不多。

## produceState

把回调式、异步的数据源转成一个 `State`，内部就是封装好的 `LaunchedEffect`。

```kotlin
@Composable
fun userState(userId: String): State<User?> = produceState<User?>(initialValue = null, userId) {
    value = repo.loadUser(userId)     // 可以直接写挂起代码
}
```

- `initialValue` 决定第一帧显示什么。
- 后面的参数（这里 `userId`）就是 key，变化时重新执行。
- 需要在清理阶段取消订阅时，用 `awaitDispose { }`。

## snapshotFlow

把 `State` 变成 `Flow`，这样就能在协程里用 `debounce`、`distinctUntilChanged`、`map` 这些操作符，做“状态变化 → 触发一次副作用”。

```kotlin
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .distinctUntilChanged()
        .collect { index -> analytics.track("visible_index", index) }
}
```

它只在**读取到的 State 值真的变化**时才发射，所以比在 `LaunchedEffect` 里轮询干净得多。

## 常见坑

**1. 用 `Unit` 当 key，却依赖了外部参数**

```kotlin
// ❌ 参数变了不会重跑
LaunchedEffect(Unit) { viewModel.load(userId) }

// ✅
LaunchedEffect(userId) { viewModel.load(userId) }
```

**2. 在长期运行的 Effect 里用了过期的 lambda**

Effect 只在 key 变化时重启，而 lambda 每次重组都是新对象。想拿最新的回调又不重启，用 `rememberUpdatedState`，写法见 [State](./state.md)。

**3. 阻塞 IO 没切线程**

```kotlin
LaunchedEffect(id) {
    val data = withContext(Dispatchers.IO) { readFromDisk() }  // 别在主线程读文件
    ...
}
```

`LaunchedEffect` 默认跑在 `AndroidUiDispatcher.Main`，也就是主线程。

**4. 忘记 `onDispose` 导致监听泄漏**

`DisposableEffect` 里的注册一定要有对应的注销，否则页面退出后回调还在跑，轻则报错，重则内存泄漏。

**5. 在 Composable 函数体里直接 `launch`**

```kotlin
// ❌ 每次重组都会启动一个新协程
val scope = rememberCoroutineScope()
scope.launch { ... }
```

`rememberCoroutineScope()` 可以放在函数体里，但 `launch` 必须发生在事件回调或 Effect 中。

## 怎么选

- 进入页面就要加载 / 参数变了要重做 → `LaunchedEffect`
- 用户点击、滑动才触发 → `rememberCoroutineScope`
- 注册和注销必须成对 → `DisposableEffect`
- 每次重组后同步给外部系统 → `SideEffect`
- 回调式 API 要变成可观察状态 → `produceState`
- 监听状态变化再做点事 → `snapshotFlow`

> 一句话：**一次性“做事情”用 Effect，事件触发用 scope，成对操作用 DisposableEffect。**
