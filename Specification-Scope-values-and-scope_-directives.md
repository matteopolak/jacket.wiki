[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Scope values and #scope_* directives

The `Scope` type, `#scope_caller`, `#scope_bind`, `#scope_make`, [`#insert,scope`](Specification-insert-and-body-text#insert) and member lookup on a scope value.

## Scope values

Code scopes are first-class values whose type is `Scope`, a built-in type keyword that sits alongside `Code` and `Type`. Accessing a member of a `Scope` value, such as `c1.value`, resolves the identifier starting in that scope and then searches its enclosing scopes outward.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup>

## Scope directives

`#scope_ident(x)` yields a `Scope` for the scope in which the identifier `x` is declared, and that value can be given to `defer,scope(...)` to defer a statement into that scope. `#scope_make(parent)` creates a new `Scope` value whose parent is `parent`. `#scope_parent(body)` yields the scope in which a `Code` value was written. `#scope_bind(scope)(a, b)` makes the named local variables visible in `scope`.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Scope directives in code nodes

A metaprogram reads `#scope_bind(scope)(a, b)` as a `Code_Directive_Bind_Scope` node (`scope_argument` and `idents`), and `#scope_current`, `#scope_caller`, `#scope_ident(x)`, `#scope_parent(x)` and `#scope_make(parent)` as `Code_Directive_Get_Scope` nodes (`get_scope_type` and `argument`). [`#scope_file`](Specification-Imports-loads-and-file-scopes#scope-directives), [`#scope_export`](Specification-Imports-loads-and-file-scopes#scope-directives) and [`#scope_module`](Specification-Imports-loads-and-file-scopes#scope-directives) are `Code_Directive_Set_Scope` nodes, also named `Code_Directive_Scope`. Code built from these nodes compiles back to the same directives.

## Caller scope

A parameter of a [`#expand`](Specification-Macros#declaration) macro whose default value is `#scope_caller` is bound, at each call, to the scope of the calling code. Ordinary parameters may come before it, as in `(path: string, caller := #scope_caller)`, and the macro may declare a return type, as in `-> bool #expand`. When such a macro is declared inside a procedure body, it reaches the caller's local variables through that scope parameter.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup><sup>[\[3\]](#ref-3)</sup>

## Passing scopes

A `Scope` value can be given as an argument to another macro whose parameter has type `Scope`, as in `Beta(c1)` when `Beta` is declared as `Beta :: (c1: Scope, c2 := #scope_caller) #expand`. The receiving macro then looks up identifiers in two scopes: the scope it was handed and its own `#scope_caller` scope. A `Scope` value received through `#scope_caller` may also be passed on again.<sup>[\[1\]](#ref-1)</sup><sup>[\[5\]](#ref-5)</sup>

## Inserting code

[`#insert,scope(S) body;`](Specification-insert-and-body-text#insert) inserts the `Code` value `body` so that its identifiers resolve in the scope `S`. The `(remove=...)` argument list follows the scope argument. In a `for_expansion`, the loop body is run with `#insert,scope(body_scope) body;`, which follows `#scope_bind(iterators)(it, it_index);`, where `body_scope` is the scope of the loop body. A `Code` parameter can also serve as the target scope: `#insert,scope(filter_code) #code ...` inserts the following code block into the scope from which the `filter_code` argument came.<sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup><sup>[\[10\]](#ref-10)</sup>

## Lookups through a scope

A name is looked up when the macro that holds the scope is expanded, so it finds what is declared at that point in the scope's code: a name declared after the call is not found, and one declared between taking the scope and the call is. Each instantiation of a polymorphic procedure has its own scopes, so `#scope_caller` in a macro called from it names that instance's locals.

A scope is only reachable from the procedure it was written in. Code in a nested procedure that uses a scope of the outer one is rejected, as is any use of a `Scope` that would keep it at run time: a variable, a struct member, a procedure result or an argument to an ordinary procedure.

## Names a macro hides and binds

Code inserted with [`#insert,scope(S)`](Specification-insert-and-body-text#insert) sees `S` and its enclosing scopes, never the locals of the macro that inserts it, whatever the number of macro levels between the macro and the code. A name in `S` wins over the same name in the caller or in a macro that passed the code on.

`#scope_bind(S)(name)` makes `name` visible in `S` from then on. When `S` already has that name, the bound one replaces it for the lookups that follow.

## Insertions end like blocks

An insertion into a scope ends like a block: a [`defer`](Specification-defer#syntax) in the inserted code runs when that insertion ends, once per insertion, and names that a braced [`#code`](Specification-Code-values-and-code#code-directive) declares are not visible afterwards. A `Code` without braces that declares a name declares it in the scope it is inserted into, so inserting it twice into one scope, or inserting it where the name is already declared, is an error that points at the second insertion.

An error in text produced by [`#insert`](Specification-insert-and-body-text#insert) on a string is reported against `<#insert at file>`, with a note at the `#insert` that produced it. Two inserted strings that declare the same name in one scope are an error in the second, and a procedure name may repeat only when the parameter types differ.

## See also

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Backticks](Specification-Backticks)
- [Code values and #code](Specification-Code-values-and-code)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[valigo post on the new Jai beta (code scopes and macros) (valigo, 2026)](https://x.com/valigo/status/2128815100828217607)
2. <a id="ref-2"></a>[Update jai syntax highlighting for version \<version\> (unknown, 2026)](https://github.com/focus-editor/focus/commit/c6cf21a8304a0fae5a7d37f0e56964e39dcd26ea)
3. <a id="ref-3"></a>[2026 day 3 (Kwee Lung Sin, 2026)](https://github.com/lungsin/advent-of-code/commit/17174cd79829c3dcef002cc36d655e11eda7354d)
4. <a id="ref-4"></a>[Use new macro stuff (Washington Irving, 2026)](https://github.com/IrvingWash/metal/commit/c6f004e90ffc860c6a91cbec36c4d7804e47f0f0)
5. <a id="ref-5"></a>[Support Jai \<version\> first-class scopes (Grant Horner, 2026)](https://github.com/hgranthorner/Jails/commit/9968fed5c737ce85edf5bc36a1f3899e6bf3b1f0)
6. <a id="ref-6"></a>[Use Jai \<version\> iterator scopes and order sparse enum keys correctly (Adam Rezich, 2026)](https://github.com/rezich/Enumerated_Array/commit/a45ae6114f84a4fc1b7930d834c7acadcdfa56ae)
7. <a id="ref-7"></a>[basic clipping through glScissor (gabriel miranda, 2026)](https://github.com/gabrielmfern/forbear/commit/e57de170ba320db34b6dc8979cf0fd52b6ec80ec)
8. <a id="ref-8"></a>[update for big jai beta \<version\> (Kevin Watters, 2026)](https://github.com/kevinw/peel/commit/c94c182cff8c36f127ec5371050f993b85e91075)
9. <a id="ref-9"></a>[Update jai\_parser for Jai beta \<version\> (Grant Horner, 2026)](https://github.com/hgranthorner/Jails/commit/5bfe4d58fe07bef5d2ecbc1bd9a6daf336cefcec)
10. <a id="ref-10"></a>[validate quick lambda (Noah Wilson, 2026)](https://github.com/Stuart-Mouse/jai-code-format/commit/c3b14547474240e75eb4019c3258f6d72158a59a)

---

Source: [`docs/spec/macros/scope-values.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/scope-values.md), published with its references linked.
