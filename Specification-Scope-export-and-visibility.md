[Specification](Specification) › [Basic concepts](Specification#basic-concepts) › Scope export and visibility

Exporting declarations from a scope and what is visible where.

## Export into the parent scope

Declarations are public by default, and a declaration is exported into the scope that contains it. The language also has a separate export scope for module declarations. When an overload is exported, every declaration on that overload's list is exported with it.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

## Visibility

Declarations in the export scope are visible to whoever imports or loads the file that holds them. Restoring the public scope makes the code that follows it available to `import` and `load`.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Assignment after export

Exporting the values of the current scope changes how assignments resolve. A plain assignment to a name, such as `program_name`, sets the field of that name in the enclosing flag context.<sup>[\[6\]](#ref-6)</sup>

## See also

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Demo: Renamers, Static If (Jonathan Blow, 2017), at 0:26:15](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=1575s)
2. <a id="ref-2"></a>[The Bugsnax is a little old place where (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:03:13](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=3793s)
3. <a id="ref-3"></a>[Livestream: Early-morning bug fixes, 30 May 2018 (Jonathan Blow, 2018), at 0:13:29](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=809s)
4. <a id="ref-4"></a>[Game Gramming, Pro Edition (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:49:16](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10156s)
5. <a id="ref-5"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:30:17](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1817s)
6. <a id="ref-6"></a>[My approach to Parsing Command Line Arguments (Tsoding Daily, 2026), at 0:52:32](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3152s)

---

Source: [`docs/spec/basics/scope-export.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/basics/scope-export.md), published with its references linked.
