The `Code_*` node types, getting nodes and modifying syntax trees.

## Code nodes

Code nodes can be seen only at compile time by default. The compiled program omits them, so by default a running program cannot reach its own syntax tree. <sup>[1](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=6000s "jblow-stream-2021-07-21-discussion-about-notes, 1:40:00") [2](https://www.youtube.com/watch?v=h3qI5XPjfRU&t=4413s "jblow-stream-2021-12-10-documenting-continued, 1:13:33")</sup>

## Syntax tree nodes

Each syntax tree node holds the information the parser produced for it, along with information that later stages add, such as the result of type checking. Each node records its own type directly. Generating the tree does not require any type to be known, and every node keeps a pointer to its load directive. <sup>[1](https://www.youtube.com/watch?v=dphFII2exy4&t=442s "jblow-clips-2026-10-24-hidden-cost-sharing-compilers-syntax-tree, 0:07:22") [2](https://www.youtube.com/watch?v=lF1fR0CaGns&t=5758s "jblow-stream-2019-01-29-compiler-programming-splitting-atom-table-remove, 1:35:58") [3](https://www.youtube.com/watch?v=4q0cgjXhhTo&t=2395s "jblow-2015-04-09-rewriting-dependency-system, 0:39:55") [4](https://www.youtube.com/watch?v=UgFl5mwpBzk&t=8831s "jblow-stream-2019-01-29-im-not-sleeping-right-now-so, 2:27:11")</sup>

## Getting syntax trees

`compiler_get_nodes` accepts a requested value and returns its code as a syntax tree. It can be applied to a macro expansion. When the value is a procedure header, the returned nodes are those of the header's body, reachable through `body`, and the result is a null pointer if that body has already been compiled. <sup>[1](https://www.youtube.com/watch?v=b42YANnRsns&t=8101s "jblow-stream-2026-01-27-compilersgiving, 2:15:01") [2](https://www.youtube.com/watch?v=iQNB3-vFjU4&t=5251s "jblow-stream-2022-03-10-twitch-partner-swag-unboxing, 1:27:31")</sup>

Each call returns a new copy of the code it was given, and that copy may be modified destructively. The expressions of the code tree are returned as a flattened array, and the call produces two results. <sup>[1](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=14024s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 3:53:44") [2](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=14598s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 4:03:18") [3](https://www.youtube.com/watch?v=7Uf4fnu6qyM&t=16849s "valigo-2024-12-26-metaprogramming-jai-implementing-odins-else-jai, 4:40:49")</sup>

```jai
dummy, dummy_exprs := Compiler.compiler_get_nodes(result_code);
```

## Modifying syntax trees

The compiler lets code read and modify a procedure's syntax tree and then recompile that procedure. User code can intercept code after inference, alter its syntax tree, and pass it back to the inference stage. A procedure can also take the syntax tree of a function, change it, and return it to the compiler. <sup>[1](https://www.youtube.com/watch?v=N2UdveBwWY4&t=12191s "jblow-2017-01-31-game-engine-programming-console-commands-cool, 3:23:11") [2](https://www.youtube.com/watch?v=59lKAlb6cRg&t=492s "jblow-2016-03-04-demo-code-modification, 0:08:12") [3](https://www.youtube.com/watch?v=rq1DRuB9p7w&t=2280s "jblow-2020-04-06-programming-discussion-speed-w-special-guest, 0:38:00")</sup>

### Sources of syntax trees

Syntax trees can reach the compiler from sources besides the parser. A user-submitted tree may skip parsing entirely. <sup>[1](https://www.youtube.com/watch?v=rq1DRuB9p7w&t=2291s "jblow-2020-04-06-programming-discussion-speed-w-special-guest, 0:38:11") [2](https://www.youtube.com/watch?v=F98DvzBbZOo&t=3788s "jblow-stream-2020-12-03-compiler-bug-fixin-maybe-string-surgery, 1:03:08")</sup>

### Metaprogram representation

Changing the syntax tree inside a metaprogram makes compilation slower. The compiler gives metaprograms a remapped representation of the syntax tree. It exports a protocol-stable form so that the compiler can evolve while programs built on it keep working. <sup>[1](https://www.youtube.com/watch?v=Eq3PZi-12oE&t=8377s "jblow-stream-2021-07-21-discussion-about-notes, 2:19:37") [2](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8914s "jblow-stream-2020-06-22-programming-discussion-making-programming, 2:28:34") [3](https://www.youtube.com/watch?v=PbVHBToltXk&t=257s "jblow-clips-2026-09-29-jonathan-blow-visualizing-code-complexity, 0:04:17")</sup>

---

Generated from [`docs/language/syntax-trees.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/syntax-trees.md). Fix the source, not this page.
