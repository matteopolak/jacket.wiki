# Windows_Resources

> **API reference:** [Windows_Resources on the docs site](https://jacket.matteopolak.com/api/Windows_Resources) has every declaration with its signature, examples and source link.

Windows executable resources and toolchain discovery: set an icon, embed an application manifest,
build a GUI program without a console, and find the Windows SDK and the Visual C++ tools.

The module exports nothing on other platforms. It is for build scripts: `set_icon_by_filename`,
`add_manifest_to_executable` and `disable_runtime_console` change the executable or the build,
and `find_windows_kit_root` and `find_visual_studio_in_a_ridiculous_garbage_way` read a developer prompt's
variables, the Visual Studio install records and the registry.

## Import

```jai
#import "Windows_Resources";
```

## Types

| Name | Summary |
| --- | --- |
| `ICONDIRENTRY` | One image entry that follows the [ICONDIR] header in an `.ico` file. |
| `Manifest_Options` | What `generate_manifest` puts in the manifest. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_manifest_to_executable` | Embeds the manifest that `generate_manifest` makes for `options` into the executable `exe_filename`. |
| `disable_runtime_console` | Makes the program being compiled a Windows GUI program that doesn't open a console. |
| `find_visual_studio_in_a_ridiculous_garbage_way` | Finds the x64 Visual C++ runtime library and linker directories. |
| `find_windows_kit_root` | Finds the installed Windows SDK, as `find_windows_kit_root(version)` or `find_windows_kit_root()`. |
| `generate_manifest` | Returns the application manifest XML for `options`. |
| `set_icon_by_data` | Sets the icon of the executable `exe_filename` from the contents of an `.ico` file. |
| `set_icon_by_filename` | Sets the icon of the executable `exe_filename` from the `.ico` file `icon_filename`. |

---

Generated from [`stdlib/Windows_Resources/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Windows_Resources/module.jai) and its doc comments.
