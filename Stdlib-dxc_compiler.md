# dxc_compiler

> **API reference:** [dxc_compiler on the docs site](https://jacket.matteopolak.com/api/dxc_compiler) has every declaration with its signature, examples and source link.

Bindings to the DirectX Shader Compiler.

`DXC_Compile` compiles HLSL source described by a `Dxc_Shader_Compiler_Args`.

## Import

```jai
#import "dxc_compiler";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `NINTENDO_SUPPORT` | `false` | Nintendo platform support; no declaration depends on it yet. |

## Types

| Name | Summary |
| --- | --- |
| `DXC_OUT_KIND` | Specifies the kind of output to retrieve from a `IDxcResult`. |
| `Dxc_Shader_Compiler_Args` | What `DXC_Compile` compiles and how: the HLSL source, its entry point and shader model, the stage, and the compiler options. |
| `DxcBuffer` | Structure for supplying bytes or text input to Dxc APIs. |
| `DxcCreateInstance2Proc` | Typedef for `DxcCreateInstance2` function pointer. |
| `DxcCreateInstanceProc` | Typedef for `DxcCreateInstance` function pointer. |
| `DxcDefine` | Structure for supplying defines to Dxc APIs. |
| `DxcShaderHash` | Hash digest type for ShaderHash. |
| `DxcText` | Structure for supplying bytes or text input to Dxc APIs. |
| `IDxcAssembler` | Interface to DxcAssembler. |
| `IDxcBlob` | A sized buffer that can be passed in and out of DXC APIs. |
| `IDxcBlobEncoding` | A blob that might have a known encoding. |
| `IDxcBlobUtf16` | IDxcBlobUtf16 is a legacy alias for `IDxcBlobWide` on Win32. |
| `IDxcBlobUtf8` | A blob containing a UTF-8 encoded string. |
| `IDxcBlobWide` | A blob containing a null-terminated wide string. |
| `IDxcCompiler` | **Deprecated:** Please use `IDxcCompiler3` instead. |
| `IDxcCompiler2` | **Deprecated:** Please use `IDxcCompiler3` instead. |
| `IDxcCompiler3` | Interface to the DirectX Shader Compiler. |
| `IDxcCompilerArgs` | Interface for managing arguments passed to DXC. |
| `IDxcContainerBuilder` | Interface to DXC container builder. |
| `IDxcContainerReflection` | Interface to DxcContainerReflection. |
| `IDxcExtraOutputs` | Additional outputs from a DXC operation. |
| `IDxcIncludeHandler` | Interface for handling include directives. |
| `IDxcLibrary` | **Deprecated:** `IDxcUtils` replaces IDxcLibrary; please use `IDxcUtils` insted. |
| `IDxcLinker` | DXC linker interface. |
| `IDxcOperationResult` | The results of a DXC operation. |
| `IDxcOptimizer` | Interface to DxcOptimizer. |
| `IDxcOptimizerPass` | An optimizer pass. |
| `IDxcPdbUtils` | **Deprecated:** Please use `IDxcPdbUtils2` instead. |
| `IDxcPdbUtils2` | DxcPdbUtils interface. |
| `IDxcResult` | Result of a DXC operation. |
| `IDxcUtils` | Various utility functions for DXC. |
| `IDxcValidator` | Interface to DXC shader validator. |
| `IDxcValidator2` | Interface to DXC shader validator. |
| `IDxcVersionInfo` | PDB Version information. |
| `IDxcVersionInfo2` | PDB Version Information. |
| `IDxcVersionInfo3` | PDB Version Information. |
| `Shader_Type` | The shader stage `DXC_Compile` compiles for. |

## Constants

| Name | Summary |
| --- | --- |
| `DXC_CP_ACP` | Use `DXC_CP_ACP` for: Binary; ANSI Text; Autodetect UTF with BOM |
| `DXC_CP_UTF8` | For convenience, equivalent definitions to `CP_UTF8` and `CP_UTF16`. |
| `DXC_HASHFLAG_INCLUDES_SOURCE` | Indicates that the shader hash was computed taking into account source information (-Zss). |
| `DxcVersionInfoFlags_Debug` | Matches `VS_FF_DEBUG` |

## Procedures

| Name | Summary |
| --- | --- |
| `DXC_Compile` | Compiles `args.shader_source` to a shader binary and returns its bytes. |
| `DxcCreateInstance` | Creates a single uninitialized object of the class associated with a specified CLSID. |
| `DxcCreateInstance2` | Version of `DxcCreateInstance` that takes an IMalloc interface. |

The docs site also lists 219 declarations that have no description.

---

Generated from [`stdlib/dxc_compiler/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/dxc_compiler/module.jai) and its doc comments.
