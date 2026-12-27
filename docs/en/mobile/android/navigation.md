# Navigation

`Navigation Compose` is the Jetpack Compose implementation of the Navigation component. No Fragments, no XML navigation graph: **each screen is a `@Composable`, and the navigation graph is declared in Kotlin code**.

| Concept             | Role                                                                            |
| ------------------- | ------------------------------------------------------------------------------- |
| `NavController`     | Controls navigation: `navigate()`, `popBackStack()`, etc.; created via `rememberNavController()` |
| `NavHost`           | Navigation container that shows the screen at the top of the back stack         |
| `NavGraph`          | The set of routes declared with `composable<T>{}` in the `NavHost` lambda      |
| `NavBackStackEntry` | A record in the back stack; holds the screen's arguments, lifecycle and ViewModel scope |

## Add dependencies

```kotlin
// build.gradle.kts (module)
plugins {
    id("org.jetbrains.kotlin.plugin.serialization") // required for type-safe routes
}

dependencies {
    implementation("androidx.navigation:navigation-compose:$nav_version") // 2.8.0+ recommended
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
}
```

## Basic usage

2.7 and earlier (string concatenation, easy to get wrong):

```kotlin
composable("detail/{itemId}") { ... }
navController.navigate("detail/$id")
```

2.8.0+: routes can be represented directly by `@Serializable` objects or data classes, replacing string concatenation.

```kotlin
@Serializable object Home
@Serializable data class Detail(val itemId: Int)

composable<Detail> { entry ->
    val args = entry.toRoute<Detail>()   // auto deserialized; errors caught at compile time
}
navController.navigate(Detail(1))
```

Building the NavHost:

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
            val args: Detail = backStackEntry.toRoute() // parse arguments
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

Using it in an Activity:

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

Common navigation operations:

```kotlin
navController.navigate(Detail(1))        // navigate
navController.popBackStack()             // go back
navController.navigateUp()               // navigate up

// return to a specific screen
navController.popBackStack<Home>(inclusive = false)

// configure the back stack while navigating
navController.navigate(Home) {
    popUpTo<Login> { inclusive = true }  // clear the login screen after a successful login
    launchSingleTop = true               // don't create a duplicate if it's already on top
}
```

### Passing arguments

Simple arguments go directly in the route:

```kotlin
@Serializable data class Detail(val itemId: Int, val title: String? = null)
```

Supported: primitives, String, enums, `@Serializable` types and lists of them. Optional parameters just need default values.

Reading arguments in a ViewModel:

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

## Bottom navigation bar

```kotlin
@Serializable object HomeTab
@Serializable object SearchTab
@Serializable object ProfileTab

data class TabItem<T : Any>(val label: String, val route: T, val icon: ImageVector)

@Composable
fun MainScreen() {
    val navController = rememberNavController()
    val tabs = listOf(
        TabItem("Home", HomeTab, Icons.Default.Home),
        TabItem("Search", SearchTab, Icons.Default.Search),
        TabItem("Profile", ProfileTab, Icons.Default.Person),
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
                                    saveState = true      // save state of the tab being left
                                }
                                launchSingleTop = true    // avoid duplicate entries
                                restoreState = true       // restore previously saved state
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

If you switch tabs with plain `navigate`, switching back and forth keeps pushing onto the stack and the back button must be pressed many times, so `popUpTo` is recommended.

For login/logout, not using `popUpTo` lets the user go back to the login page or the previous account's screen, so use `popUpTo` + `inclusive = true`.

## popUpTo

When navigating, first remove the screens above a given screen in the back stack, then navigate to the new screen.

Suppose the back stack is currently:

```
Comment
Detail
Home
```

Now you want to navigate to the Cart screen, but do not want to keep the comment and detail screens:

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute>()
}
```

After execution:

```
Cart
Home
```

:::warning

`popUpTo` is not a standalone navigation method; it is usually written inside the navigation options of `navigate()`.

:::

### inclusive

This is one of `popUpTo`'s most important parameters.

By default `inclusive = false`: remove the screens above the target, but keep the target itself.

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute> {
        inclusive = false
    }
}
```

If `inclusive = true`, the screen specified by `popUpTo` is removed as well.

For the example above:

```kotlin
navController.navigate(CartRoute) {
    popUpTo<HomeRoute> {
        inclusive = true
    }
}
```

The resulting stack is:

```
Cart
```

i.e. Home is removed too.

### Scenario

Clearing the login page after a successful login.

On the login page, navigating to Home directly with:

```kotlin
navController.navigate(HomeRoute)
```

makes the stack:

```
Home
Login
```

If the user presses back on Home, they return to the login page, which is usually not desired. The correct approach:

```kotlin
navController.navigate(HomeRoute) {

    popUpTo<LoginRoute> {
        inclusive = true
    }

}
```
