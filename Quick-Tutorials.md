## Table of contents

- [Navigate to a Fragment](#navigate-to-fragment)
- [Navigate to a Fragment but remember the transaction](#navigate-to-a-Fragment-but-remember-the-transaction)
- [Navigation with typed arguments](#navigation-with-typed-arguments)
- [Navigation with animation](#navigation-with-animation)
- [Navigation with single top instance or `popUpTo`](#navigation-with-single-top-instance-or-popUpTo)
- [Navigate to a BottomSheet or Dialog Fragment](#navigate-to-a-bottomSheet-or-dialog-fragment)

### Navigate to Fragment

```kotlin
// initialize Navigator
val navigator = Navigator(fragmentManager, findViewById(R.id.fragment_container))
// actual call
navigator.navigate(MyFragment::class)
```

### Navigate to a Fragment but remember the transaction

Why? Because **Navigator** does not add your fragment transaction to `backstack`. You must explicitly specify this, so that on pressing back button (or navigating up) would take you back to the previous fragment.

```kotlin
navigator.navigate(MyFragment::class, NavOptions(remember = true))
```

### Navigation with typed arguments

- Create an argument class (typically a data class).

```kotlin
@Parcelize
data class MyArgs(
    val name: String,
    val age: Int
    // any other types that can be parceled or serialized.
) : BaseArgs(), Parcelable
```

- Create the args & navigate to the destination fragment.

```kotlin
val args = MyArgs(
    name = "John",
    age = 20
)
navigator.navigate(MyFragment::class, NavOptions(args = args))
```

- Parse the arguments in the destination fragment. The destination fragment must extend from `ValueFragment`.

```kotlin
class MyFragment : ValueFragment() {
    override fun onViewCreated(...) {
        ...
        if (hasKeyArgs()) {
            val args = getKeyArgs<MyArgs>()
            println("Name: ${args.name}, Age: ${args.age}")
        }
    }
}
```

### Navigation with animation

- There are some built-in animation as well as support for custom animation.
- This includes the traditional `anim` transition to the new `animator` one as well as `transition`. However, if you don't want to create them, **Navigator** provides some [default ones](https://github.com/KaustubhPatange/navigator/blob/master/navigator/src/main/java/com/kpstv/navigation/AnimationDefinition.kt) built on top of this.
- Check [`CircularTransform`](https://github.com/KaustubhPatange/navigator/tree/master/samples/backpress-sample) custom animation to circular reveal fragments during a transaction.

```kotlin
// A simple fade transition.
val options = NavOptions(
    animation = Animation.Fade // or SlideInRight, SlideInLeft, etc.
)

// TODO: Write docs for custom one.

/**
 * Shared element transition.
 * - In xml set android:transitionName on the view eg: cardView (Fragment A)
 * - (Fragment B) set android:transitionName on the view to share the transition eg: "heroCard".
 */
val options = NavOptions(
    animation = Animation.Shared(
        elements = mapOf(
            binding.cardView to "heroCard"
        )
        // optional enter/exit transition (defaults to fade).
    )
)

// Navigate...
navigator.navigate(MyFragment::class, options)
```

### Navigation with single top instance or `popUpTo`

- If you've used Jetpack Navigation Component, there is a concept of single top instance or `popUpTo` when defining action. Basically, it helps you to clear backstack upto certain fragments.
- In case of `singleTopInstance` only one instance of such fragment are allowed in backstack. If there are multiple instance of this fragment the previous one will be removed & the current one will be placed. This behavior is default in **Navigator**, however it can be changed by providing a custom unique backstack name everytime.

- **Clearing all previous backstack when navigating,**

```kotlin
val options = NavOptions(
    clearAllHistory = true
)

navigator.navigateTo(MyFragment::class, options)
```

- **Multiple instances of same fragment,** This is done by providing unique backstack name.

```kotlin
class MyFragment : ValueFragment() {
    override val backStackName: String = "MyFragment_base_${Random.nextInt(0, 1000)}" // In future releases this might be auto-generated.
    ...
}

navigator.navigateTo(MyFragment::class, ...) // unique instance 1
navigator.navigateTo(MyFragment::class, ...) // unique instance 2
```

### Navigate to a BottomSheet or Dialog Fragment

- **From the host**

```kotlin
navigator.show(MyBottomSheetDialog::class, ...)
```

- **From the child fragment**

```kotlin
getParentNavigator().show(MyBottomSheetDialog::class, ...) // this uses parent's FragmentManager.
getSimpleNavigator().show(MyBottomSheetDialog::class, ...) // this uses child's FragmentManager (recommended).
```

```kotlin
class MyBottomSheetDialog : BottomSheetDialogFragment() {
    override fun onViewCreated(...) {
        ...
        // optional arguments you can pass when calling navigator.show()
        if (hasKeyArgs()) {
            val args = getKeyArgs<MyArgs>()
            // process arguments..
        }
    }
}
```
