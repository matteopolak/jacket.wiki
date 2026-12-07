# d3d_compiler

> **API reference:** [d3d_compiler on the docs site](https://jacket.matteopolak.com/api/d3d_compiler) has every declaration with its signature, examples and source link.

Bindings to the Direct3D HLSL compiler.

`D3DCompile` compiles shader source held in a string, `D3DCompileFromFile` compiles a file, and
`D3DReflect` inspects compiled bytecode.

## Import

```jai
#import "d3d_compiler";
```

## Types

| Name | Summary |
| --- | --- |
| `D3D11_CBUFFER_TYPE` | These are defined as version-neutral in d3dcommon.h |

## Procedures

| Name | Summary |
| --- | --- |
| `D3DCompile` | Reviewed string overloads deliberately ignore define slices. |
| `D3DCompileFromFile` | Compiles the HLSL file `file_name` for `target`, starting at `entry_point`. |

The docs site also lists 328 declarations that have no description.

---

Generated from [`stdlib/d3d_compiler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/d3d_compiler/module.jai) and its doc comments. Fix the source, not this page.
