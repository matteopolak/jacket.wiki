[Specification](Specification) › [Expressions and operators](Specification#expressions-and-operators) › Operator precedence

Which binary operator takes its operands before which, for each pair that public code shows.

## Grouping

| Binds tighter | Binds looser | Shown by |
| --- | --- | --- |
| `/` | `-` |<sup>[\[1\]](#ref-1)</sup> |
| `&` | `==` |<sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup> |
| `<<` | `+` |<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup> |
| `*` | `-` |<sup>[\[6\]](#ref-6)</sup> |
| `&` | `!=` |<sup>[\[7\]](#ref-7)</sup> |
| `<` | `\|\|` |<sup>[\[8\]](#ref-8)</sup> |
| `>` | `\|\|` |<sup>[\[8\]](#ref-8)</sup> |
| `>=` | `&&` |<sup>[\[9\]](#ref-9)</sup> |
| `<` | `&&` |<sup>[\[9\]](#ref-9)</sup> |
| `&&` | `\|\|` |<sup>[\[10\]](#ref-10)</sup> |

## See also

- [Operators and expressions](Specification-Operators-and-expressions)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.3\_numbers.jai:84](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.3_numbers.jai#L84)
2. <a id="ref-2"></a>[ivo-balbaert/the\_way\_to\_jai, examples/06/6.4\_bitwise.jai:19](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/06/6.4_bitwise.jai#L19)
3. <a id="ref-3"></a>[52gearsent-svg/focus, modules/File\_Async/io\_uring.jai:438](https://github.com/52gearsent-svg/focus/blob/05db964d1e1ab0e5f6a41a5bd285b6ef5d83becc/modules/File_Async/io_uring.jai#L438)
4. <a id="ref-4"></a>[44434241/editool, main.jai:823](https://github.com/44434241/editool/blob/85d947d9500d99410c0e75e82128653bcb68b9c9/main.jai#L823)
5. <a id="ref-5"></a>[gmoshkin/log\_viewer, main.jai:3930](https://github.com/gmoshkin/log_viewer/blob/88b1a8166718fffad53f588fdde4d25b89df7838/main.jai#L3930)
6. <a id="ref-6"></a>[ivo-balbaert/the\_way\_to\_jai, examples/35/raylib/extras/sprite.jai:34](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/35/raylib/extras/sprite.jai#L34)
7. <a id="ref-7"></a>[wz-wahffle/gba, source/cpu-mmu.jai:780](https://github.com/wz-wahffle/gba/blob/d5fb1baeaa73c7d02f269eb230cb92aae62b1179/source/cpu-mmu.jai#L780)
8. <a id="ref-8"></a>[ivo-balbaert/the\_way\_to\_jai, examples/51/51.1\_game\_of\_life.jai:28](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/51/51.1_game_of_life.jai#L28)
9. <a id="ref-9"></a>[ivo-balbaert/the\_way\_to\_jai, examples/51/51.2\_game\_of\_life\_gui.jai:237](https://github.com/ivo-balbaert/the_way_to_jai/blob/19cb4b7acb0de2798c769f9ad73313a4d15f4056/examples/51/51.2_game_of_life_gui.jai#L237)
10. <a id="ref-10"></a>[52gearsent-svg/focus, src/langs/common.jai:60](https://github.com/52gearsent-svg/focus/blob/05db964d1e1ab0e5f6a41a5bd285b6ef5d83becc/src/langs/common.jai#L60)

---

Source: [`docs/spec/expressions/precedence.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/expressions/precedence.md), published with its references linked.
