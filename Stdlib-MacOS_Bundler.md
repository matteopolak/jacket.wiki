# MacOS_Bundler

> **API reference:** [MacOS_Bundler on the docs site](https://jacket.matteopolak.com/api/MacOS_Bundler) has every declaration with its signature, examples and source link.

Builds macOS `.app` bundles. `create_app_bundle` lays out the bundle folders, copies in the executable,
resources and icon, and writes `Info.plist`.

The bundle procedures run `cp`, `mkdir`, `sips` and `iconutil`, so they work only on macOS and assert on
other hosts. They do not sign or notarize the bundle.

## Import

```jai
#import "MacOS_Bundler";
```

## Procedures

| Name | Summary |
| --- | --- |
| `create_app_bundle` | Builds the bundle for the executable at `app_exe_path` and returns the bundle folder and its `Contents/Resources` folder. |

---

Generated from [`stdlib/MacOS_Bundler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/MacOS_Bundler/module.jai) and its doc comments. Fix the source, not this page.
