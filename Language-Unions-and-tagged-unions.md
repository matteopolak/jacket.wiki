Union and tagged-union declarations and use.

## Declaration

A union is declared with the keyword `union` where a struct declaration would use `struct`. A union declaration may appear inside a procedure or at top level. Anonymous unions are supported, and a union may contain anonymous structs, including nested ones. <sup>[1](https://www.youtube.com/watch?v=FJgQudVsmYg&t=101s "absolute-bajoding-2026-11-17-you-finally-understand-what-pointer, 0:01:41") [2](https://www.youtube.com/watch?v=WCo58d1ou78&t=1654s "episode-7-unions-2026-11-24-learning-jai-programming, 0:27:34") [3](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3160s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:52:40") [4](https://www.youtube.com/watch?v=X9VuZATCA5c&t=1364s "jblow-stream-2023-08-21-compiler-x9vuzatca5c, 0:22:44") [5](https://www.youtube.com/watch?v=Q-nI_tn8b3M&t=3066s "unofficial-abner-coimbre-2019-01-11-1-jai-wednesday-language-basics, 0:51:06")</sup>

## Memory layout

The fields of a union share memory, so only one of them is active at a time. A struct, by contrast, holds all of its fields at the same time. Local variables of union type overlap one another. An empty union has a size of 4. <sup>[1](https://www.youtube.com/watch?v=WCo58d1ou78&t=1583s "episode-7-unions-2026-11-24-learning-jai-programming, 0:26:23") [2](https://www.youtube.com/watch?v=WCo58d1ou78&t=1660s "episode-7-unions-2026-11-24-learning-jai-programming, 0:27:40") [3](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3176s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:52:56") [4](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=490s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 0:08:10")</sup>

Offset union notation restarts the layout at the member it specifies. When a struct contains a union value, copying the struct copies the whole union. <sup>[1](https://www.youtube.com/watch?v=TamWO0cYRzk&t=3924s "jblow-stream-2021-08-04-harvey-dent-can-we-trust-him, 1:05:24") [2](https://www.youtube.com/watch?v=itu8DarE5tU&t=7600s "jblow-stream-2020-12-04-debug-then-maybe-lets-documenting-then, 2:06:40")</sup>

## Initialization

### Constructors and initializer lists

A union can have a constructor, and that constructor can initialize one of the union's members. The inferred type of the constructor's `x` parameter is a pointer to the union type. An initializer list for a union must contain exactly one member, and that member sets the first non-static data member of the union. <sup>[1](https://www.youtube.com/watch?v=8tMq3QZyz8s&t=771s "jblow-2018-01-06-demo-enum-flags-unions-anonymous-structs, 0:12:51") [2](https://www.youtube.com/watch?v=DAZ2naafvB4&t=3108s "jblow-stream-2019-01-29-compiler-progress-report-demo, 0:51:48") [3](https://www.youtube.com/watch?v=KKrBwpiMyFA&t=1211s "jblow-stream-2020-07-23-compiler-working-stuff, 0:20:11") [4](https://www.youtube.com/watch?v=itu8DarE5tU&t=10456s "jblow-stream-2020-12-04-debug-then-maybe-lets-documenting-then, 2:54:16")</sup>

### Unioned arrays

For unioned arrays, the compiler emits an extra overwrite. The compiler also initializes every specified member, even if an array-like member overlaps smaller ones, so storage shared by them may be initialized more than once. <sup>[1](https://www.youtube.com/watch?v=CnFF_G8wvjM&t=203s "jblow-stream-2020-06-22-programming-compiler-stuff-struct-literals, 0:03:23") [2](https://www.youtube.com/watch?v=9nx08aBjG5s&t=7820s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 2:10:20")</sup>

## Tagged unions

A tagged union is represented as a struct, and its tag value is not part of the struct's type. Code must explicitly switch on the tag to tell the variants apart. Tagged union bindings are exported. <sup>[1](https://www.youtube.com/watch?v=AtR48jdAATE&t=2497s "jblow-stream-2026-03-21-compiler-bit-then-game-debugging, 0:41:37") [2](https://www.youtube.com/watch?v=9k8m5KSc_yE&t=4893s "valigo-2025-10-22-automatic-error-handling-crazy-jai, 1:21:33") [3](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=9358s "valigo-2025-11-23-opengl-work-will-continue-until-morale, 2:35:58") [4](https://www.youtube.com/watch?v=AtR48jdAATE&t=8161s "jblow-stream-2026-03-21-compiler-bit-then-game-debugging, 2:16:01")</sup>

### Tags and literals

Each tag in a tagged union literal is resolved at compile time, which lets the compiler pick the value slot to assign. A literal that names a tag lacking a value slot in the declaration is rejected with an error. <sup>[1](https://www.youtube.com/watch?v=Q8zrLJzo1S0&t=2340s "jblow-stream-2026-06-18-compilerrrrr-q8zrljzo1s0, 0:39:00") [2](https://www.youtube.com/watch?v=Q8zrLJzo1S0&t=2041s "jblow-stream-2026-06-18-compilerrrrr-q8zrljzo1s0, 0:34:01")</sup>

## Compile-time values

A union returned by compile-time code that holds a pointer forces the compiler to choose between converting that pointer into a runtime pointer and keeping the contents as a plain number. Such a union leaves it unclear how the compiler should read its contents when a compile-time value is converted for runtime storage. <sup>[1](https://www.youtube.com/watch?v=thihT0x7THE&t=2164s "raphael-luba-2026-05-14-jai-bindings-generator-episode-69-105, 0:36:04") [2](https://www.youtube.com/watch?v=thihT0x7THE&t=2231s "raphael-luba-2026-05-14-jai-bindings-generator-episode-69-105, 0:37:11")</sup>

---

Generated from [`docs/language/unions.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/unions.md). Fix the source, not this page.
