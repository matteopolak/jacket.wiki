# Extensions/Android_App

> **API reference:** [Extensions/Android_App on the docs site](https://jacket.matteopolak.com/api/Extensions/Android_App) has every declaration with its signature, examples and source link.

What an Android app written as one native activity needs from the system: the entry point the system calls, waiting
for the app's window, reading the files it shipped as assets, and writing to the system log. It is built on `Android`,
the bindings to the NDK.

The program gives the module the app's procedure (`MAIN`), which runs on its own thread once the activity is in the
foreground and finishes the activity when it returns. The module's state is private; read it through the
procedures below.

```jai,no_run,only(android)
#import "Basic";
Android :: #import "Android";
App :: #import "Extensions/Android_App"(MAIN = app_main);

// The program needs a `main` to be built as an example; the app starts in `app_main`.
main :: () {}

app_main :: () {
    App.log_write(.INFO, "game", "waiting for the window");
    window := App.wait_for_window();
    if !window return;

    size := Android.ANativeWindow_getWidth(window);
    App.log_write(.INFO, "game", tprint("the window is % wide", size));

    level, ok := App.read_asset("level.txt");
    if ok App.log_write(.INFO, "game", cast(string) level);
}
```

This code builds only for Android: `jacket build --target android` makes the app, and
`jacket check --target android` type-checks it.

## Import

```jai
#import "Extensions/Android_App";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `MAIN` | `null` | The procedure to run as the app's main. The module defines the Android entry points and calls it. |
| `WAIT_FOR_FOREGROUND` | `true` | Waits until the app is in the foreground before calling `MAIN`. |

## Types

| Name | Summary |
| --- | --- |
| `Log_Priority` | How serious a message in the system log is. |

## Procedures

| Name | Summary |
| --- | --- |
| `current_window` | Returns the app's window without waiting: null before the system makes one and after it takes it away (the app was sent to the background, or is closing). |
| `log_write` | Writes `text` to the system log with a priority and a `tag` that `adb logcat -s tag` selects. |
| `read_asset` | Reads the asset `name`, a path relative to the app's `assets` folder (`jacket build --target android` packs `android/assets` there), and returns its bytes and true; or an empty array and false when... |
| `wait_for_window` | Waits until the app has a window and returns it, or returns null when the activity is being destroyed first. |

---

Generated from [`stdlib/Extensions/Android_App/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Android_App/module.jai) and its doc comments.
