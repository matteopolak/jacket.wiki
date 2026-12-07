# Extensions/Simple_Package

> **API reference:** [Extensions/Simple_Package on the docs site](https://jacket.matteopolak.com/api/Extensions/Simple_Package) has every declaration with its signature, examples and source link.

Releasing a package that `Simple_Package` read. `Simple_Package` has no deinitializer for a
`Load_Package`; `free_package` is the one this module adds.

```jai,no_run
#import "Simple_Package";
#import "Extensions/Simple_Package";

pack: Load_Package;
assert(init_from_file(*pack, "assets.pack"));
free_package(*pack);
```

## Import

```jai
#import "Extensions/Simple_Package";
```

## Procedures

| Name | Summary |
| --- | --- |
| `free_package` | Frees what reading `package` allocated: its entries, its lookup table and, for a package read by [init_from_file](Stdlib-Simple_Package), the bytes in `package.data`. |

---

Generated from [`stdlib/Extensions/Simple_Package/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Simple_Package/module.jai) and its doc comments. Fix the source, not this page.
