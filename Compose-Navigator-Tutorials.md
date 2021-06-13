These are small tutorials that covers some specific implementation detail.

## Table of contents

- [Navigating with animation](#navigating-with-animation)
- [Navigate with single top instance or `popUpTo`](#navigate-with-single-top-instance-or-popUpTo)

### Navigating with animation

Navigator provides some custom `enter` (_FadeIn, SlideInRight, SlideInLeft, ShrinkIn_) & `exit` (_FadeOut, SlideOutRight, SlideOutLeft, ShrinkOut_) animation.

```kotlin
controller.navigateTo(dest) {
    withAnimation {
        enter = EnterAnimation.FadeIn
        exit = ExitAnimation.FadeOut
    }
}
```

On back press/back navigation these enter, exit animation will be played in reversed order. These information is also preserved accross configuration & process death.

### Navigate with single top instance or `popUpTo`

```kotlin
controller.navigateTo(dest) {
    singleTop = true // makes sure that there is only one instance of this destination in backstack.
}
```

```kotlin
controller.navigateTo(dest) {
    popUpTo(dest) { // recursivly pops the backstack till the destination.
        inclusive = true // inclusive
        all = false // last added one will be chosen.
    }
}
```
