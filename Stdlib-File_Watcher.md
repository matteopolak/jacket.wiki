# File_Watcher

> **API reference:** [File_Watcher on the docs site](https://jacket.matteopolak.com/api/File_Watcher) has every declaration with its signature, examples and source link.

Being told when files in a folder are created, changed, moved or removed.

A `File_Watcher` watches folders (and, by default, everything below them) through the operating system's own
notifications: inotify on Linux, FSEvents on macOS and `ReadDirectoryChangesW` on Windows. Nothing runs in the
background for you: call `process_changes` from your own loop and it calls your callback for each change that
has settled. Changes to one path within a short window are merged into one `File_Change` with the events combined.
Other targets do not have this module.

```jai,skip_on(wasm)
on_change :: (watcher: *File_Watcher(void), change: *File_Change, data: *void) {}

watcher: File_Watcher;
assert(!init(*watcher, on_change, merge_window_seconds = -1)); // refused, nothing to release
```

## Import

```jai
#import "File_Watcher";
```

## Types

| Name | Summary |
| --- | --- |
| `File_Change` | One path that changed, handed to the callback by `process_changes`. |
| `File_Change_Event` | The kinds of change a watcher reports. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_directories` | Starts watching each folder in `dir_paths` and returns `true` when all of them were added. |
| `deinit` | Stops watching and frees everything the watcher holds, including changes that were found but not yet delivered, and leaves `watcher` empty: it can be set up again with `init`, and a second `deinit`... |
| `init` | Sets up `watcher` and returns whether that worked. |
| `process_changes` | Collects what the system has reported, calls the callback for every change whose merge window has passed, and returns `(changed, needs_wait, wait_seconds)`: whether any callback ran, whether more may... |

---

Generated from [`stdlib/File_Watcher/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/File_Watcher/module.jai) and its doc comments. Fix the source, not this page.
