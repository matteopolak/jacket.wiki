# Extensions/Variant

> **API reference:** [Extensions/Variant on the docs site](https://jacket.matteopolak.com/api/Extensions/Variant) has every declaration with its signature, examples and source link.

A tagged union. Each case has a name and a type; two cases may share a type. `which` says
which case is live, and the zero value is the first case with every payload byte zero.

```jai
#import "Extensions/Variant";

Leaf :: struct {
    value: s64;
}
Branch :: struct {
    children: [..] *Tree;
}

Contact :: Variant(struct {
    email: string;
    phone: string;
}); // named cases
Tree :: Variant(Leaf, *Branch); // cases named after their types

c: Contact; // c.which == .EMAIL, c.email == ""
c.which = .PHONE;
c.phone = "555"; // the cases are fields

t: Tree;
set(*t, Leaf.{ 1 }); // by type, when only one case has it
if t.which == .LEAF print("%\n", t.leaf);

if #complete c.which == {
    case .EMAIL; print("mail %\n", c.email);
    case .PHONE; print("call %\n", c.phone);
}
```

A case of type `void` has no payload; it is how a Variant says "nothing". In a type list it is
named `none` (tag `.NONE`): `Variant(void, s64, string)`. In the named form it is a `void` field:
`Variant(struct { none: void; email: string; })`. Put it first and the zero value is the empty
one. `variant(V)` and `set(*v)` select it.

A type list names each case after its type: `HttpRequest` and `Http_Request` become
`http_request`, `*Branch` becomes `branch`, and a built-in type gets a trailing `_` (`s64_`,
`string_`). The tag is the name in upper case without that `_`: `.HTTP_REQUEST`, `.S64`.

## Import

```jai
#import "Extensions/Variant";
```

## Procedures

| Name | Summary |
| --- | --- |
| `free_variant` | Releases the memory the live case owns, with `free`: strings, resizable arrays (and what their elements own), and the same inside structs and nested variants. |
| `get_pointer` | A pointer to the `T` case inside the variant, or null when another case is live. |
| `is_variant_type` | Whether `info` is an instantiation of Variant. |
| `operator!=` | The negation of `==`. |
| `operator==` | The same case is live and its values are equal. |
| `set` | Stores `value` in the case of type `T` and makes it live, replacing whatever was there without releasing it (see free_variant). |
| `use_variant_printing` | Makes `print("%", variant)` write the payload, from now on in this context. |
| `variant` | Makes a Variant holding `value`; its type picks the case, which must be the only case of that type. |
| `variant_case_infos` | The types of the cases of a Variant, in order. |
| `variant_case_names` | The names of the cases of a Variant, in order. |
| `variant_struct_printer` | A `Print_Style` `struct_printer` that writes a Variant as its live case (a `void` case as its name, `none`), and passes everything else to the printer that was installed before use_variant_printing... |
| `variant_to_string` | The live case as text (a `void` case as its name, `none`), allocated with `context.allocator`. |

---

Generated from [`stdlib/Extensions/Variant/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Variant/module.jai) and its doc comments. Fix the source, not this page.
