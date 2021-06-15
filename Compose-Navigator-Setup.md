This setup is an excerpt from [Basic Sample](/samples/basic-sample) app.

### Initialize `ComposeNavigator` in the Activity

```kotlin
class MainActivity : ComponentActivity() {
    private lateinit var navigator: ComposeNavigator
    override fun onCreate(savedInstanceState: Bundle?) {
        ...
        navigator = ComposeNavigator(this, savedInstanceState)
        setContent {
            ...
            MainScreen(navigator)
        }
    }
}

@Composable
fun MainScreen(navigator: ComposeNavigator) {
    // starts here...
}
```

This will automatically manage back navigation whenever a backpress occurs. Navigator provides a property to temporarily disable back navigation on backpress using `navigator.isBackPressedEnabled`.

The `savedInstanceState` will ensure that all the necessary backstack operations are saved (when appropriate lifecycle occurs) & will be restored after the configuration or process death.

### Define a route

Destinations can be represented as children of a `sealed` class.

The constructor parameters becomes the arguments for the destination screen. Note, only data types that can be stored in a bundle are supported.

```kotlin
sealed class MainRoute : Parcelable {
    @Parcelize
    data class First(val data: String) : MainRoute(), Route
    @Parcelize
    data class Second(val data: String) : MainRoute(), Route
}

@Composable // associated with MainRoute.First
fun FirstScreen(data: String, changed: (screen: Route) -> Unit) {...}

@Composable // associated with MainRoute.Second
fun SecondScreen() {...}
```

You must also implement `com.kpstv.navigator.compose.Route` interface on each destination to ensure the correct working of `SaveStateProvider` across recomposition.

The `Route` is parcelable as it will ensure that the state of navigation will persist accross configuration change.

### Setup Navigation in MainScreen

```kotlin
@Composable
fun MainScreen(navigator: ComposeNavigator) {
    navigator.Setup(initial = MainRoute.First as MainRoute) { controller, dest ->
        val onChanged: (screen: MainRoute) -> Unit = { value ->
            controller.navigateTo(value)
        }
        when (dest) {
            is MainRoute.First -> FirstScreen(dest.data, onChanged)
            is MainRoute.Second -> SecondScreen()
        }
    }
}
```

Navigation to other destination is managed within the respective `@Composable` screens. To go back programmatically you can call `controller.goBack()`.

Each `Setup` provides a unique instance of `Controller<T>` for managing destination & can be accessed by using `findController()` within child composables.

A when statement is used to switch between different `@Composable` screens based on the target destination `dest`.

---
