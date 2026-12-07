The `Scope` type, `#scope_caller`, `#scope_bind`, `#scope_make`, `#insert,scope` and member lookup on a scope value.

## Scope values

Code scopes are first-class values whose type is `Scope`, a built-in type keyword that sits alongside `Code` and `Type`. Accessing a member of a `Scope` value, such as `c1.value`, resolves the identifier starting in that scope and then searches its enclosing scopes outward. <sup>[1](https://x.com/valigo/status/2128815100828217607 "x-2026-12-04-2128815100828217607") [2](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea "corpus-commits-2026-12-04-update-jai-syntax-highlighting-version-version-focus-editor") [3](https://github.com/lungsin/advent-of-code/commit/17174cd79829c3dcef002cc36d655e11eda7354d "corpus-commits-2026-12-04-2026-day-3-lungsin-advent") [4](https://github.com/IrvingWash/metal/commit/c6f004e90ffc860c6a91cbec36c4d7804e47f0f0 "corpus-commits-2026-12-04-use-new-macro-stuff-irvingwash-metal")</sup>

## Scope directives

`#scope_ident(x)` yields a `Scope` for the scope in which the identifier `x` is declared, and that value can be given to `defer,scope(...)` to defer a statement into that scope. `#scope_make(parent)` creates a new `Scope` value whose parent is `parent`. `#scope_parent(body)` yields the scope in which a `Code` value was written. `#scope_bind(scope)(a, b)` makes the named local variables visible in `scope`. <sup>[1](https://github.com/hgranthorner/Jails/commit/9968fed5c737ce85edf5bc36a1f3899e6bf3b1f0 "corpus-commits-2026-12-04-support-jai-version-first-class-scopes-hgranthorner-jails") [2](https://github.com/rezich/Enumerated_Array/commit/a45ae6114f84a4fc1b7930d834c7acadcdfa56ae "corpus-commits-2026-12-04-use-jai-version-iterator-scopes-order-rezich-enumerated")</sup>

## Caller scope

A parameter of a `#expand` macro whose default value is `#scope_caller` is bound, at each call, to the scope of the calling code. Ordinary parameters may come before it, as in `(path: string, caller := #scope_caller)`, and the macro may declare a return type, as in `-> bool #expand`. When such a macro is declared inside a procedure body, it reaches the caller's local variables through that scope parameter. <sup>[1](https://github.com/gabrielmfern/forbear/commit/e57de170ba320db34b6dc8979cf0fd52b6ec80ec "corpus-commits-2026-12-04-basic-clipping-through-glscissor-gabrielmfern-forbear") [2](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075 "corpus-commits-2026-12-04-update-big-jai-version-kevinw-peel") [3](https://github.com/hgranthorner/Jails/commit/5bfe4d58fe07bef5d2ecbc1bd9a6daf336cefcec "corpus-commits-2026-12-04-update-jai-parser-jai-version-hgranthorner-jails") [4](https://github.com/lungsin/advent-of-code/commit/17174cd79829c3dcef002cc36d655e11eda7354d "corpus-commits-2026-12-04-2026-day-3-lungsin-advent")</sup>

## Passing scopes

A `Scope` value can be given as an argument to another macro whose parameter has type `Scope`, as in `Beta(c1)` when `Beta` is declared as `Beta :: (c1: Scope, c2 := #scope_caller) #expand`. The receiving macro then looks up identifiers in two scopes: the scope it was handed and its own `#scope_caller` scope. A `Scope` value received through `#scope_caller` may also be passed on again. <sup>[1](https://x.com/valigo/status/2128815100828217607 "x-2026-12-04-2128815100828217607") [2](https://github.com/hgranthorner/Jails/commit/9968fed5c737ce85edf5bc36a1f3899e6bf3b1f0 "corpus-commits-2026-12-04-support-jai-version-first-class-scopes-hgranthorner-jails")</sup>

## Inserting code

`#insert,scope(S) body;` inserts the `Code` value `body` so that its identifiers resolve in the scope `S`. The `(remove=...)` argument list follows the scope argument. In a `for_expansion`, the loop body is run with `#insert,scope(body_scope) body;`, which follows `#scope_bind(iterators)(it, it_index);`, where `body_scope` is the scope of the loop body. A `Code` parameter can also serve as the target scope: `#insert,scope(filter_code) #code ...` inserts the following code block into the scope from which the `filter_code` argument came. <sup>[1](https://github.com/hgranthorner/Jails/commit/9968fed5c737ce85edf5bc36a1f3899e6bf3b1f0 "corpus-commits-2026-12-04-support-jai-version-first-class-scopes-hgranthorner-jails") [2](https://github.com/rezich/Enumerated_Array/commit/a45ae6114f84a4fc1b7930d834c7acadcdfa56ae "corpus-commits-2026-12-04-use-jai-version-iterator-scopes-order-rezich-enumerated") [3](https://github.com/Stuart-Mouse/jai-code-format/commit/c3b14547474240e75eb4019c3258f6d72158a59a "corpus-commits-2026-12-02-validate-quick-lambda-stuart-mouse")</sup>

---

Generated from [`docs/language/scope-values.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/scope-values.md). Fix the source, not this page.
