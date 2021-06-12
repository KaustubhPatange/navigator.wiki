The code sets up bottom navigation in a fragment (the same can be followed for activity).

The snippet covers a very small part of the actual setup. Check the [navigation sample](https://github.com/KaustubhPatange/navigator/tree/master/samples/navigation-sample) for complete example.

```kotlin
class MainFragment : ValueFragment(), FragmentNavigator.Transmitter {
    private lateinit var navigator: FragmentNavigator

    // The host must implement FragmentNavigator.Transmitter interface so
    // that all it's child fragment get the same Navigator instance.
    override fun getNavigator(): FragmentNavigator = navigator

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        ...
        navigator = Navigator.with(this, savedInstanceState)
            .setNavigator(FragmentNavigator::class)
            .initialize(binding.container)

        // Actual bottom navigation setup. Rest is handled for you including selection change,
        // animations, many more.
        navigator.install(object : FragmentNavigator.BottomNavigation(){
            // The @IdRes of the BottomNavigationView
            override val bottomNavigationViewId: Int = R.id.bottom_nav

            // Map of Ids of bottom navigation menu resource item to Fragment.
            //
            // Simply means the menu resource which is set on BottomNavigationView
            // has Id eg: R.id.fragment_home which when selected HomeFragment will
            //  be shown or brought to front.
            override val bottomNavigationFragments: Map<Int, KClass<out Fragment>> =
                mapOf(
                    R.id.fragment_home to HomeFragment::class,
                    R.id.fragment_backup to BackupFragment::class,
                    R.id.fragment_settings to SettingFragment::class,
                )

            // Slide from left/right animation when selection is changed.
            override val fragmentNavigationTransition = Animation.SlideHorizontally
        })
    }
}
```

```kotlin
class HomeFragment() : ValueFragment() // or ValueFragment
class BackupFragment() : ValueFragment()
class SettingFragment() : ValueFragment()
```
