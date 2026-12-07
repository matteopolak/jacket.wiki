# Extensions/Uuid

> **API reference:** [Extensions/Uuid on the docs site](https://jacket.matteopolak.com/api/Extensions/Uuid) has every declaration with its signature, examples and source link.

UUIDs as defined by RFC 9562: parsing, formatting, comparing and generating versions 3, 4, 5 and 7.
A `Uuid` is 16 bytes with no owned memory, stored in network byte order.

```jai
#import "Extensions/Uuid";

id, error := parse_uuid("123e4567-e89b-12d3-a456-426614174000");
assert(error.kind == .NONE && uuid_version(id) == 1);
assert(format_uuid(id) == "123e4567-e89b-12d3-a456-426614174000");
```

## Import

```jai
#import "Extensions/Uuid";
```

## Types

| Name | Summary |
| --- | --- |
| `Uuid` | A 128-bit universally unique identifier. |
| `Uuid_Error` | Messages are static; offsets are zero-based bytes. |
| `Uuid_Error_Kind` | Why parsing or generating a UUID failed. |
| `Uuid_Variant` | The layout family a UUID belongs to, from its top bits. |

## Constants

| Name | Summary |
| --- | --- |
| `UUID_MAX` | The all-ones UUID. |
| `UUID_NIL` | The all-zero UUID. |

## Procedures

| Name | Summary |
| --- | --- |
| `append_uuid` | Appends lowercase canonical text; e.g. `append_uuid(*builder, UUID_NIL)`. |
| `format_uuid` | Returns owned canonical text; e.g. `text := format_uuid(id); defer free(text)`. |
| `operator==` | Value equality operator; e.g. `id == UUID_NIL`. |
| `parse_uuid` | Reads canonical hex, urn:uuid:hex, or {hex}; e.g. `id, err := parse_uuid(text)`. |
| `uuid_compare` | Network-byte lexicographic order (-1/0/1); e.g. `uuid_compare(UUID_NIL, UUID_MAX) == -1`. |
| `uuid_equal` | Value equality; e.g. `Map.Map(Uuid, int, uuid_hash, uuid_equal)`. |
| `uuid_hash` | Hashes all 16 bytes; e.g. `Map.Map(Uuid, int, uuid_hash, uuid_equal)`. |
| `uuid_json_decode` | Json with=uuid_json decoder; e.g. `uuid_json_decode :: U.uuid_json_decode` in the struct. |
| `uuid_json_encode` | Json with=uuid_json encoder; e.g. `id: Uuid; @json(with=uuid_json)` with aliases in the struct. |
| `uuid_v4` | System CSPRNG v4; e.g. `id, err := uuid_v4()`; failure returns nil. |
| `uuid_v7` | Process-monotonic v7, RFC method 1; e.g. `id, err := uuid_v7()`. |
| `uuid_variant` | Classifies the variant prefix; e.g. `uuid_variant(UUID_NIL) == .NCS`. |
| `uuid_version` | Reads the version nibble even for reserved variants; e.g. `uuid_version(UUID_NIL) == 0`. |

The docs site also lists 2 declarations that have no description.

---

Generated from [`stdlib/Extensions/Uuid/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Uuid/module.jai) and its doc comments. Fix the source, not this page.
