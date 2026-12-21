# Objective_C

> **API reference:** [Objective_C on the docs site](https://jacket.matteopolak.com/api/Objective_C) has every declaration with its signature, examples and source link.

Bindings to the Objective-C runtime and Foundation types such as `NSString`, `NSRect` and
`NSAutoreleasePool`, with helpers for describing Jai procedures to it.

`selector` and `class` look up selectors and classes. `objc_func_encode` gives the type encoding of a method.

## Import

```jai
#import "Objective_C";
```

## Types

| Name | Summary |
| --- | --- |
| `NSObject` | The root of the classes below: an `objc_object`, so a pointer to any class passes as an `id`. |

## Procedures

| Name | Summary |
| --- | --- |
| `create_objc_class_member_stub` | Returns a field declaration that reserves the bytes a native class adds beyond its superclass. |
| `objc_allocateClassPair` | The runtime's own entry points take a C string, which a wrapper here that takes a Jai string would hide. |
| `objc_func_encode` | Returns the method type encoding of `ty`: the return type followed by each argument type. |
| `type_check_objc_method_type` | Aborts unless `ty` can implement an Objective-C method. |

The docs site also lists 118 declarations that have no description.

---

Generated from [`stdlib/Objective_C/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Objective_C/module.jai) and its doc comments.
