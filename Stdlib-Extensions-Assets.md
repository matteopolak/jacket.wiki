# Extensions/Assets

> **API reference:** [Extensions/Assets on the docs site](https://jacket.matteopolak.com/api/Extensions/Assets) has every declaration with its signature, examples and source link.

Load a file a program ships with (a texture, a sound, a level) by a relative path, from
disk natively and over fetch() in the browser playground.

```jai
#import "Extensions/Assets";

bytes, ok := load_asset("assets/texture.png");
defer array_free(bytes);
```

Natively the path is tried as given (from the working directory), then next to the executable.
In the browser the page answers `jai_asset_fetch` by fetching the path relative to the asset
base URL it was set up with; without that host function (a page with no asset base, a WASI
command) the path is read from the program's file system instead. The bytes are allocated with
context.allocator.

## Import

```jai
#import "Extensions/Assets";
```

## Procedures

| Name | Summary |
| --- | --- |
| `asset_path_is_relative` | A relative path that stays inside the asset folder: no leading '/', no drive or URL scheme, no '..' component and no backslashes. load_asset refuses anything else on every platform, so a program... |
| `load_asset` | Returns the bytes of the file at `path`, relative to the program, and true; or false when `path` is absolute or the file is missing. |

---

Generated from [`stdlib/Extensions/Assets/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Assets/module.jai) and its doc comments. Fix the source, not this page.
