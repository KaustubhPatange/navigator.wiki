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

The `savedInstanceState` will ensure that all the necessary backstack operations are saved & will be restored after the configuration or process death.

### Define a route

Destinations can be represented as either an `enum` or a `sealed` class.

The constructor parameters becomes the arguments for the destination screen. Note, only parcelables types are supported.

```kotlin
sealed class Route : Parcelable {
    @Parcelize
    data class First(val data: String) : Route()
    @Parcelize
    data class Second(val data: String) : Route()
}
```
