# Extensions/SDL3

> **API reference:** [Extensions/SDL3 on the docs site](https://jacket.matteopolak.com/api/Extensions/SDL3) has every declaration with its signature, examples and source link.

Bindings to SDL3 3.4.18 for windows, input, audio and the GPU API, on macOS, Linux and Windows
(x64 and arm64). They are separate from the SDL2 module. The names are SDL's C names; SDL's own
documentation describes each procedure. SDL's copyright and zlib license are in `LICENSE.txt`;
`docs/extensions/sdl3.md` covers regenerating them.

## Import

```jai
#import "Extensions/SDL3";
```

## Types

| Name | Summary |
| --- | --- |
| `SDL_AppResult` | Lifecycle — values and types, then lifecycle operations. |
| `SDL_ArrayOrder` | Presentation — values and types, then lifecycle operations. |
| `SDL_AsyncIOResult` | Resources — values and types, then lifecycle operations. |
| `SDL_AudioFormat` | Audio — values and types, then lifecycle operations. |
| `SDL_Capitalization` | Interaction — values and types, then lifecycle operations. |
| `SDL_DUMMY_ENUM` | Foundation — values and types, then lifecycle operations. |
| `SDL_GPUBlendFactor` | Gpu — values and types, then lifecycle operations. |

## Constants

| Name | Summary |
| --- | --- |
| `link_cocoa` | SDL3 static dependencies. |
| `link_dl` | Optional audio/window backends are dlopened by SDL. |
| `link_user32` | Windows SDK system libraries needed by SDL3-static. |

## Procedures

| Name | Summary |
| --- | --- |
| `SDL_AtomicDecRef` | Typed wrappers of official public SDL3 macros. |

The docs site also lists 2787 declarations that have no description.

---

Generated from [`stdlib/Extensions/SDL3/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/SDL3/module.jai) and its doc comments. Fix the source, not this page.
