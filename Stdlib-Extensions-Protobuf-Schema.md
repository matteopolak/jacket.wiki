# Extensions/Protobuf/Schema

> **API reference:** [Extensions/Protobuf/Schema on the docs site](https://jacket.matteopolak.com/api/Extensions/Protobuf/Schema) has every declaration with its signature, examples and source link.

Compile-time protobuf schema graphs, or call protobuf_generate to obtain Jai source.

`Api :: #import "Extensions/Protobuf/Schema"(TEXT = "syntax = 'proto3'; message Ping {}");`

## Import

```jai
#import "Extensions/Protobuf/Schema";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `PATH` | `""` | A single schema path, relative to the compiler working directory or absolute. |
| `TEXT` | `""` | Inline schema text. Omit PATH when using TEXT. |
| `DIR` | `""` | Recursively generate every .proto under one directory into a shared module. |
| `IMPORT_PATHS` | `""` | Semicolon-separated import search paths, after the importing file directory. |
| `MAP` | `Map_Mode.HASH_MAP` | Map container, defaulting to Extensions/Hash_Map. |
| `MAP_MODULE` | `""` | Module providing a custom map type and iteration. |
| `MAP_TYPE` | `""` | Polymorphic custom map type name. |
| `MAP_INSERT` | `""` | Custom insert procedure name. |
| `MAP_DEINIT` | `""` | Custom deinitialization procedure name. |
| `STRIP_ENUM_PREFIX` | `false` | Strip ENUM_NAME_ from enum values where a valid identifier remains. |
| `GRPC` | `false` | Emit typed native gRPC services using this same message graph. |

## Types

| Name | Summary |
| --- | --- |
| `Generate_Options` | Configuration for the standalone source generator. path is used in diagnostics. |
| `Map_Mode` | The generated map representation; ARRAY preserves duplicate entries. |
| `Schema_Error` | Schema failure at a one-based line and column. |

## Procedures

| Name | Summary |
| --- | --- |
| `protobuf_generate` | Generates one module for a protobuf schema and its imports, or options.dir. |

---

Generated from [`stdlib/Extensions/Protobuf/Schema/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Protobuf/Schema/module.jai) and its doc comments. Fix the source, not this page.
