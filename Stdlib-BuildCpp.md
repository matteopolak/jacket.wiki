# BuildCpp

> **API reference:** [BuildCpp on the docs site](https://jacket.matteopolak.com/api/BuildCpp) has every declaration with its signature, examples and source link.

Compiles C and C++ sources into object files, libraries and executables while the program compiles, using
the host's native toolchain.

`build_cpp` is the general entry point; `build_cpp_static_lib`, `build_cpp_dynamic_lib` and
`build_cpp_executable` fix the output kind. `build_universal_macos_binary` builds for arm64 and x86_64 and merges
the results.

Each build reports failure as a compile error at the caller and returns false. Only the host's own operating
system can be targeted. The compiler and archiver come from the `CC`, `CXX` and `AR` environment variables,
or from the platform's default tools.

## Import

```jai
#import "BuildCpp";
```

## Types

| Name | Summary |
| --- | --- |
| `Build_Type` | What `build_cpp` produces. |

## Procedures

| Name | Summary |
| --- | --- |
| `build_cpp` | Compiles `files` and writes `<output_basename>` plus the extension for `type` (see `Build_Type`), returning whether it succeeded. |
| `build_universal_macos_binary` | Builds `files` once for arm64 and once for x86_64, merges the two with `lipo` and writes the result to `lib_path`, returning whether it succeeded. |

The docs site also lists 3 declarations that have no description.

---

Generated from [`stdlib/BuildCpp/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/BuildCpp/module.jai) and its doc comments. Fix the source, not this page.
