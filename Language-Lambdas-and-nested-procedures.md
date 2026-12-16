Anonymous procedures, quick lambdas, nested and local procedures and captures.

## Anonymous procedures

A procedure is either anonymous or non-anonymous. Because anonymous procedures exist, scanning declarations alone cannot locate every procedure in a program. Lambdas, methods and functions each count as procedures. <sup>[1](https://www.youtube.com/watch?v=4waX_VgbIOo&t=1212s "jblow-2017-12-20-compiler-debugging-simplification-dec-2, 0:20:12") [2](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=1391s "jblow-stream-2021-09-16-value, 0:23:11") [3](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1083s "jblow-stream-2019-01-29-morning-compiler-work-syntax-tree-location, 0:18:03")</sup>

A lambda expression may be anonymous, and it can be handed to a procedure as an argument. A declaration can bind a name to a lambda expression, and that name binding is distinct from the anonymous declaration. A block that follows a call cannot currently be used to supply a lambda's body. <sup>[1](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=2096s "jblow-stream-2019-01-29-game-engine-programming-compile-time-checks-bhgbcjiaq8, 0:34:56") [2](https://www.youtube.com/watch?v=7Plie4N2OO4&t=1666s "jblow-2017-07-28-checking-print-calls, 0:27:46") [3](https://www.youtube.com/watch?v=X97gZ-o9Hvc&t=852s "judah-2025-05-13-jai-sessions-json-parser-from-scratch, 0:14:12") [4](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycska/ "reddit-2023-02-10-transcript-december-2022-qa-j7ycska")</sup>

## Nested and local procedures

One procedure can be declared within another, and such a nested procedure is visible only inside the procedure that encloses it. Outside its scope, a local procedure is not accessible unless it is exported. <sup>[1](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=9186s "jblow-stream-2020-06-22-programming-discussion-making-programming, 2:33:06") [2](https://www.youtube.com/watch?v=UZS406DpsHE&t=2902s "jblow-stream-2022-03-13-ui-situation-uzs406dpshe, 0:48:22")</sup>

## Captures

Anonymous procedures do not capture data automatically. Closing over a variable is not possible in a lambda, and the compiler rejects the attempt with an error. <sup>[1](https://www.youtube.com/watch?v=DnzHZHzRJq8&t=9823s "jblow-stream-2020-07-23-compiler-pro-gramming-various-operator-stuff-dnzhzhzrjq8, 2:43:43") [2](https://www.youtube.com/watch?v=9nx08aBjG5s&t=9719s "jblow-stream-2019-01-29-saturday-night-compiler-improvement-stream-party, 2:41:59") [3](https://www.reddit.com/r/Jai/comments/10yion6/transcript_of_the_december_2022_qa/j7ycska/ "reddit-2023-02-10-transcript-december-2022-qa-j7ycska")</sup>

The language has no closures. Code that names a variable belonging to an enclosing stack frame produces a compile-time error, and a compile-time `run` procedure that does so is rejected in the same way. Local procedures fall under the same restriction. <sup>[1](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=5777s "valigo-2025-10-19-test-runner-from-scratch-advanced, 1:36:17") [2](https://www.youtube.com/watch?v=KR8ugIMaGUc&t=4509s "jblow-stream-2023-07-12-treemap-viewer-part-3, 1:15:09") [3](https://www.youtube.com/watch?v=hWzga7_44dE&t=591s "jblow-stream-2019-01-29-compiler-programming-5, 0:09:51") [4](https://www.youtube.com/watch?v=ZpgjnCgsGwk&t=208s "jblow-2017-01-22-pre-stream-q-before-demo-renamers, 0:03:28")</sup>

A nested procedure may refer to constant variables of an enclosing scope. It has no access to the local variables of the enclosing procedure. Inline functions capture no local variables at present. <sup>[1](https://www.youtube.com/watch?v=yke7obG0lQU&t=11392s "jblow-stream-2021-11-30-documentapalooza-day-2, 3:09:52") [2](https://www.youtube.com/watch?v=RF06v-7h9PQ&t=7002s "jblow-stream-2021-03-21-spooky-halloween-documentating-snacks-starring, 1:56:42") [3](https://www.youtube.com/watch?v=16F0PAWNVxo&t=16117s "jblow-stream-2019-09-04-compiler-pro-gramming, 4:28:37")</sup>

## Lambda scopes and name lookup

A lambda owns four scopes: its body, its return declarations, its argument declarations and its types. These scopes are linked through inheritance. Values baked into a lambda are placed in its types scope. <sup>[1](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9106s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 2:31:46") [2](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9165s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 2:32:45")</sup>

A name used in a lambda body is searched for first in the body scope, and the return scope is passed over. After that, lookup continues through the arguments, then the types, then the enclosing scopes. Names in the return scope are resolved inside return statements. <sup>[1](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9157s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 2:32:37") [2](https://www.youtube.com/watch?v=29GUoTkn_kw&t=9154s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 2:32:34")</sup>

The constants block of a lambda is always contained within a scope. Declaring a polymorph variable within a lambda's block is forbidden. <sup>[1](https://www.youtube.com/watch?v=OXO5kjwteh8&t=1069s "jblow-stream-2019-01-29-compiler-debugging-simplification-4, 0:17:49") [2](https://www.youtube.com/watch?v=29GUoTkn_kw&t=4143s "jblow-stream-2019-01-29-compiler-programming-polymorphism-cleanup, 1:09:03")</sup>

Local variables of a lambda may live on the heap. A value that a lambda returns can refer to the lambda's own scope, and that scope is kept alive while such a value remains alive. <sup>[1](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1094s "jblow-stream-2019-01-29-morning-compiler-work-syntax-tree-location, 0:18:14") [2](https://www.youtube.com/watch?v=Tef_6J1JFfM&t=1174s "jblow-stream-2019-01-29-morning-compiler-work-syntax-tree-location, 0:19:34")</sup>

## Quick lambdas

A quick lambda is written with the `=>` operator, with the parameters on its left and the body expression (or a block) on its right. A quick lambda is a shorthand for a polymorphic lambda, and the compiler produces its code separately for the type of the argument at every call. <sup>[1](https://www.youtube.com/watch?v=l9qU4DPiazQ&t=8288s "jblow-stream-2021-11-28-delivering-bitter-herb-people, 2:18:08") [2](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2826s "jblow-stream-2019-01-29-demo-constructors-destructors, 0:47:06")</sup>

```jai
array_find(test_array, (element) => array_find(element.a, 1));
```

A quick lambda may contain more than one return statement. The compiler does not currently type-check the values given to return in a quick lambda. A quick lambda may appear in a constructor, where it can assign a generated serial number. <sup>[1](https://www.youtube.com/watch?v=uPt6CReL-ks&t=6497s "jblow-stream-2021-11-28-crank-session-quick-lambda-robustness-maybe, 1:48:17") [2](https://www.youtube.com/watch?v=uPt6CReL-ks&t=6511s "jblow-stream-2021-11-28-crank-session-quick-lambda-robustness-maybe, 1:48:31") [3](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2836s "jblow-stream-2019-01-29-demo-constructors-destructors, 0:47:16")</sup>

---

Generated from [`docs/language/lambdas.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/lambdas.md).
