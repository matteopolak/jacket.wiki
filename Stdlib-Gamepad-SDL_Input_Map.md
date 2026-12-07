# Gamepad/SDL_Input_Map

> **API reference:** [Gamepad/SDL_Input_Map on the docs site](https://jacket.matteopolak.com/api/Gamepad/SDL_Input_Map) has every declaration with its signature, examples and source link.

Parses SDL game controller mapping strings, the `guid,name,a:b0,leftx:a0,...` lines of the SDL
controller database.

`parse_gamepad_mapping_string` turns one line into an `SDL_Gamepad_Mapping`.

```jai
mapping, ok := parse_gamepad_mapping_string("030000005e040000,Pad,a:b0,leftx:a0,dpup:h0.1,platform:Mac OS X");
assert(ok && mapping.name == "Pad" && mapping.mappings.count == 3);
assert(mapping.mappings[0].target == .A && mapping.mappings[0].type == .BUTTON);
```

## Import

```jai
#import "Gamepad/SDL_Input_Map";
```

## Types

| Name | Summary |
| --- | --- |
| `SDL_Gamepad_Mapping` | A controller's mapping: its `guid`, `name`, `platform` and the list of entries. |
| `SDL_Input_Map` | One mapping entry: the physical input (`type`, `index`, and `subindex` for a hat) that drives `target`. |
| `SDL_Input_Target` | The part of a standard controller an input is mapped onto. |
| `SDL_Input_Type` | Whether a mapped input is a button, an axis or a hat (d-pad) direction. |

## Constants

| Name | Summary |
| --- | --- |
| `SDL_PLATFORM_MACOS` | The platform name that marks macOS mappings. |
| `SDL_PLATFORM_WINDOWS` | The platform name that marks Windows mappings. |

## Procedures

| Name | Summary |
| --- | --- |
| `get_guid_string` | Builds the 32-character SDL GUID for a device from its bus type, vendor, product and version. |
| `input_name_to_input_target` | The target for a mapping-string name such as `leftx` or `dpup`, or `.UNINITIALIZED` for an unknown name. |
| `parse_gamepad_mapping_string` | Parses one SDL mapping line. |

---

Generated from [`stdlib/Gamepad/SDL_Input_Map/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Gamepad/SDL_Input_Map/module.jai) and its doc comments. Fix the source, not this page.
