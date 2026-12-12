# MacOS_Bundler

> **API reference:** [MacOS_Bundler on the docs site](https://jacket.matteopolak.com/api/MacOS_Bundler) has every declaration with its signature, examples and source link.

Builds macOS `.app` bundles. `create_app_bundle` lays out the bundle folders, copies in the executable,
resources and icon, and writes `Info.plist`.

`plist_start`, `plist_write_key_value` and `plist_end` prepare a custom `Info.plist` for the two-argument
`create_app_bundle`; `codesign` signs a bundle or file and `create_dmg` packs a bundle into a disk image.

The bundle procedures run `cp`, `mkdir`, `sips`, `iconutil`, `codesign` and `hdiutil`, so they work only on
macOS and assert on other hosts. Nothing is notarized.

## Import

```jai
#import "MacOS_Bundler";
```

## Procedures

| Name | Summary |
| --- | --- |
| `codesign` | Signs the bundle or file at `path` with the keychain identity `certificate` using `codesign`, replacing an existing signature. |
| `create_app_bundle` | Builds the bundle for the executable at `app_exe_path` and returns the bundle folder and its `Contents/Resources` folder. |
| `create_dmg` | Packs the folder at `app_path` into the compressed disk image `<name>.dmg` in the current directory, using `hdiutil`, and replaces an image with that name. |
| `plist_end` | Closes the plist started by `plist_start`. |
| `plist_start` | Starts the `Info.plist` that the next two-argument `create_app_bundle` writes, replacing any plist started before. |
| `plist_write_key_value` | Adds `key` to the plist started by `plist_start`. |

---

Generated from [`stdlib/MacOS_Bundler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/MacOS_Bundler/module.jai) and its doc comments.
