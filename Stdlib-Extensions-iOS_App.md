# Extensions/iOS_App

> **API reference:** [Extensions/iOS_App on the docs site](https://jacket.matteopolak.com/api/Extensions/iOS_App) has every declaration with its signature, examples and source link.

What an iPhone or iPad app written in Jai needs from UIKit: the program's entry point, a window with a Metal layer in
it, and the unified log.

The program gives the module the app's procedure (`MAIN`). The module defines the program's `main`, which hands the
main thread to UIKit (`UIApplicationMain`); UIKit makes a window and calls the module back, and the module runs `MAIN`
on its own thread so the app never blocks the main thread's run loop. When `MAIN` returns the app exits. Import the
module without a name, so its `main` is the program's:

```jai,no_run,only(ios)
#import "Basic";
#import "Extensions/iOS_App"(MAIN = app_main);

// An example needs a `main` of its own to build; an app that imports the module as above gets the module's.
main :: () {}

app_main :: () {
    log_write(.INFO, "game", "the app is up");

    layer := metal_layer();
    if !layer return;

    log_write(.INFO, "game", tprint("the layer is % pixels wide", drawable_size().width));
}
```

`print` and `log` still write to standard output and error, which `simctl launch --console` shows, and also to the
unified log (the subsystem `jai`, the category `stdout` or `stderr`), which `log stream` shows.

This code builds only for iOS: `jacket build --target ios-simulator` makes the app, and `jacket check --target ios`
type-checks it. The UIKit classes it uses are reached through the Objective-C runtime, so the module declares none of
UIKit; `Metal` has the layer's and the device's methods.

## Import

```jai
#import "Extensions/iOS_App";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `MAIN` | `null` | The procedure to run as the app's main. The module defines the program's `main` and calls it once the app has a window. |

## Types

| Name | Summary |
| --- | --- |
| `Log_Level` | How serious a message in the unified log is. |

## Procedures

| Name | Summary |
| --- | --- |
| `drawable_size` | The size of the layer's drawables in pixels: the screen's size in points times its scale. |
| `log_write` | Writes `text` to the unified log, in the subsystem `jai` and the category `category`, which `log stream --predicate 'category == "game"'` selects. |
| `main` | The program's entry point: it gives UIKit the main thread. |
| `metal_layer` | The `CAMetalLayer` that fills the screen, or null before UIKit has launched the app. |
| `pop_autorelease_pool` | Ends the pool `push_autorelease_pool` started, freeing what was handed back while it was the newest. |
| `push_autorelease_pool` | Starts an autorelease pool on this thread and returns it. |
| `UIApplicationMain` | If nil is specified for principalClassName, the value for NSPrincipalClass from the Info.plist is used. |

---

Generated from [`stdlib/Extensions/iOS_App/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/iOS_App/module.jai) and its doc comments.
