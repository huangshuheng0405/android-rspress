# Navigation

`Navigation Compose` 是 Navigation 组件在 Jetpack Compose 中的实现。没有 Fragment、没有 XML 导航图:**每个页面是一个 `@Composable`,导航图用 Kotlin 代码声明**。

| 概念                | 作用                                                                           |
| ------------------- | ------------------------------------------------------------------------------ |
| `NavController`     | 控制导航:`navigate()`、`popBackStack()` 等,通过 `rememberNavController()` 创建 |
| `NavHost`           | 导航容器,根据当前返回栈栈顶显示对应页面                                        |
| `NavGraph`          | 由 `NavHost` 的 lambda 里 `composable<T>{}` 声明的路由集合                     |
| `NavBackStackEntry` | 返回栈中的一条记录,持有该页面的参数、生命周期、ViewModel 作用域                |

## 添加依赖

```kotlin
// build.gradle.kts (module)
plugins {
    id("org.jetbrains.kotlin.plugin.serialization") // 类型安全路由需要
}

dependencies {
    implementation("androidx.navigation:navigation-compose:$nav_version") // 建议 2.8.0+
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
}
```

## 基本用法

2.7及以前（字符串拼接，容易写错）

```kotlin
composable("detail/{itemId}") { ... }
navController.navigate("detail/$id")
```

2.8.0+，定义路由可以直接用 `@Serializable` 的对象或数据类表示,取代以前的字符串拼接。

```kotlin
@Serializable object Home
@Serializable data class Detail(val itemId: Int)

composable<Detail> { entry ->
    val args = entry.toRoute<Detail>()   // 自动反序列化,编译期就能查错
}
navController.navigate(Detail(1))
```

搭建NavHost

```kotlin
@Composable
fun AppNavHost() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = Home) {

        composable<Home> {
            HomeScreen(
                onItemClick = { id -> navController.navigate(Detail(itemId = id)) },
                onSettingsClick = { navController.navigate(Settings) }
            )
        }

        composable<Detail> { backStackEntry ->
            val args: Detail = backStackEntry.toRoute() // 解析参数
            DetailScreen(
                itemId = args.itemId,
                onBack = { navController.popBackStack() }
            )
        }

        composable<Settings> {
            SettingsScreen(onBack = { navController.popBackStack() })
        }
    }
}
```

在 Activity 中使用

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme { AppNavHost() }
        }
    }
}
```

常用导航操作

```kotlin
navController.navigate(Detail(1))        // 跳转
navController.popBackStack()             // 返回上一页
navController.navigateUp()               // 向上导航

// 回到指定页面
navController.popBackStack<Home>(inclusive = false)

// 跳转时配置返回栈
navController.navigate(Home) {
    popUpTo<Login> { inclusive = true }  // 登录成功后清除登录页
    launchSingleTop = true               // 栈顶已是该页面时不重复创建
}
```

### 参数传递

简单参数直接放进路由

```kotlin
@Serializable data class Detail(val itemId: Int, val title: String? = null)
```

支持基本类型、String、枚举、`@Serializable` 类型以及它们的列表等。可选参数给默认值即可。

在ViewModel中读取参数

```kotlin
@HiltViewModel
class DetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repo: ItemRepository
) : ViewModel() {

    private val route = savedStateHandle.toRoute<Detail>()

    val item = repo.observeItem(route.itemId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), null)
}
```

## 底部导航栏

```kotlin
@Serializable object HomeTab
@Serializable object SearchTab
@Serializable object ProfileTab

data class TabItem<T : Any>(val label: String, val route: T, val icon: ImageVector)

@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val tabs = listOf(
        TabItem("首页", HomeTab, Icons.Default.Home),
        TabItem("搜索", SearchTab, Icons.Default.Search),
        TabItem("我的", ProfileTab, Icons.Default.Person),
    )

    Scaffold(
        bottomBar = {
            NavigationBar {
                val backStackEntry by navController.currentBackStackEntryAsState()
                val destination = backStackEntry?.destination

                tabs.forEach { tab ->
                    NavigationBarItem(
                        selected = destination?.hasRoute(tab.route::class) == true,
                        onClick = {
                            navController.navigate(tab.route) {
                                popUpTo(navController.graph.findStartDestination().id) {
                                    saveState = true      // 保存离开 Tab 的状态
                                }
                                launchSingleTop = true    // 避免重复入栈
                                restoreState = true       // 恢复之前保存的状态
                            }
                        },
                        icon = { Icon(tab.icon, contentDescription = tab.label) },
                        label = { Text(tab.label) }
                    )
                }
            }
        }
    ) { padding ->
        NavHost(
            navController = navController,
            startDestination = HomeTab,
            modifier = Modifier.padding(padding)
        ) {
            composable<HomeTab> { HomeScreen() }
            composable<SearchTab> { SearchScreen() }
            composable<ProfileTab> { ProfileScreen() }
        }
    }
}
```

如果用`navigate` 做Tab切换，那么来回切换会不断压栈，返回键要点击很多次，所以推荐用`popUpTo`

登录/退出不用`popUpTo`，用户能返回到登录页或上一个账号的界面，所以要用`popUpTo`+`inclusive = true`

## popUpTo

在页面跳转时，先把返回栈中指定页面上方的页面移除，然后再跳转到新页面

假设此时的返回栈是

```
Comment
Detail
Home
```

现在你要跳转到购物车Cart，但是不希望保留商品评论和商品详情，那么可以这样写

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute>()
}
```

执行后

```
Cart
Home
```

:::warning

`popUpTo`并不是单独执行页面的跳转方法，通常写在`navigate()`的导航选项中

:::

### inclusive

这是`popUpTo`最重要的参数之一

默认情况`inclusive = false`，表示移除目标页面上方的页面，但保留目标页面本身

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute> {
        inclusive = false
    }
}
```

如果设置了`inclusive = true`，那么就连`popUpTo`指定的页面也一起移除

例如上述的例子，如果这样写

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute> {
        inclusive = true
    }
}
```

那么，执行后的栈会是

```
Cart
```

也就是连Home页也被移除了

### 场景

登录成功后清空登录页面

在登录页面，进入首页后，如果直接写

```kotlin
navController.navigate(HomeRoute)
```

栈就会变成

```
Home
Login
```

如果用户在首页，按手机的返回键就会回到登录页面，这通常不是我们想要的结果

于是，正确的做法

```kotlin
navController.navigate(HomeRoute) {

    popUpTo<LoginRoute> {
        inclusive = true
    }

}
```

