[Specification](Specification) › [Macros and code](Specification#macros-and-code) › Syntax trees and code nodes

The `Code_*` node types, getting nodes and modifying syntax trees.

## Code nodes

Code nodes can be seen only at compile time by default. The compiled program omits them, so by default a running program cannot reach its own syntax tree.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup>

## Syntax tree nodes

Each syntax tree node holds the information the parser produced for it, along with information that later stages add, such as the result of type checking. Each node records its own type directly. Generating the tree does not require any type to be known, and every node keeps a pointer to its load directive.<sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup><sup>[\[6\]](#ref-6)</sup>

## Getting syntax trees

`compiler_get_nodes` accepts a requested value and returns its code as a syntax tree. It can be applied to a macro expansion. When the value is a procedure header, the returned nodes are those of the header's body, reachable through `body`, and the result is a null pointer if that body has already been compiled.<sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

Each call returns a new copy of the code it was given, and that copy may be modified destructively. The expressions of the code tree are returned as a flattened array, and the call produces two results.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

```jai
dummy, dummy_exprs := Compiler.compiler_get_nodes(result_code);
```

## Modifying syntax trees

The compiler lets code read and modify a procedure's syntax tree and then recompile that procedure. User code can intercept code after inference, alter its syntax tree, and pass it back to the inference stage. A procedure can also take the syntax tree of a function, change it, and return it to the compiler.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup>

### Sources of syntax trees

Syntax trees can reach the compiler from sources besides the parser. A user-submitted tree may skip parsing entirely.<sup>[\[15\]](#ref-15)</sup><sup>[\[16\]](#ref-16)</sup>

### Metaprogram representation

Changing the syntax tree inside a metaprogram makes compilation slower. The compiler gives metaprograms a remapped representation of the syntax tree. It exports a protocol-stable form so that the compiler can evolve while programs built on it keep working.<sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

## See also

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Backticks](Specification-Backticks)
- [Code values and #code](Specification-Code-values-and-code)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:40:00](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6000s)
2. <a id="ref-2"></a>[Documenting, continued. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:13:33](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=4413s)
3. <a id="ref-3"></a>[The Hidden Cost of Sharing a Compiler's Syntax Tree (Jonathan Blow Clips, 2026), at 0:07:22](https://www.youtube.com/watch?v=dphFII2exy4&t=442s)
4. <a id="ref-4"></a>[Compiler programming: Splitting the Atom Table to remove contention. (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:35:58](https://www.youtube.com/watch?v=lF1fR0CaGns&t=5758s)
5. <a id="ref-5"></a>[Rewriting the Dependency System (Jonathan Blow, 2015), at 0:39:55](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2395s)
6. <a id="ref-6"></a>[I'm not sleeping right now, so let's speed up the compiler more. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:27:11](https://www.youtube.com/watch?v=UgFl5mwpBzk&t=8831s)
7. <a id="ref-7"></a>[Compilersgiving (UNOFFICIAL Jonathan Blow stream archive, 2026), at 2:15:01](https://www.youtube.com/watch?v=b42YANnRsns&t=8101s)
8. <a id="ref-8"></a>[TWITCH PARTNER SWAG UNBOXING (UNOFFICIAL Jonathan Blow stream archive, 2022), at 1:27:31](https://www.youtube.com/watch?v=iQNB3-vFjU4&t=5251s)
9. <a id="ref-9"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 3:53:44](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=14024s)
10. <a id="ref-10"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 4:03:18](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=14598s)
11. <a id="ref-11"></a>[Metaprogramming in Jai - implementing Odin's or\_else in Jai userspace (Valigo, 2024), at 4:40:49](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=16849s)
12. <a id="ref-12"></a>[Game Engine Programming: Console commands, Cool metaprogramming (Jonathan Blow, 2017), at 3:23:11](https://www.youtube.com/watch?v=N2UdveBwWY4&t=12191s)
13. <a id="ref-13"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:08:12](https://www.youtube.com/watch?v=59lKAlb6cRg&t=492s)
14. <a id="ref-14"></a>[Programming Discussion: Speed, w/ special guest Sean Barrett (Jonathan Blow, 2020), at 0:38:00](https://www.youtube.com/watch?v=rq1DRuB9p7w&t=2280s)
15. <a id="ref-15"></a>[Programming Discussion: Speed, w/ special guest Sean Barrett (Jonathan Blow, 2020), at 0:38:11](https://www.youtube.com/watch?v=rq1DRuB9p7w&t=2291s)
16. <a id="ref-16"></a>[Compiler Bug Fixin', maybe String Surgery if we get that far. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:03:08](https://www.youtube.com/watch?v=F98DvzBbZOo&t=3788s)
17. <a id="ref-17"></a>[Discussion about Notes (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:19:37](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=8377s)
18. <a id="ref-18"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:28:34](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8914s)
19. <a id="ref-19"></a>[Jonathan Blow on Visualizing Code Complexity (Jonathan Blow Clips, 2026), at 0:04:17](https://www.youtube.com/watch?v=PbVHBToltXk&t=257s)

---

Source: [`docs/spec/macros/syntax-trees.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/macros/syntax-trees.md), published with its references linked.
