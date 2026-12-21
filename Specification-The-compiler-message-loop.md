[Specification](Specification) › [Compile-time execution and metaprogramming](Specification#compile-time-execution-and-metaprogramming) › The compiler message loop

`compiler_wait_for_message`, message kinds and intercepting a build.

## Retrieving messages

`compiler_wait_for_message()` returns the next message from the compiler to its caller. Each call releases the message delivered by the previous call. The returned value is intended to identify the workspace that produced the message, and the call receives events from every workspace.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

A caller normally invokes the function repeatedly inside a loop. A returned value that tests false means that no messages remain, so the loop stops at that point.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

```jai
while true {
    message := compiler_wait_for_message();
    if !message break;
}
```

## Message kinds

Each message has a kind that a caller can test to choose how to handle it. The kind `.COMPLETE` marks the end of compilation, but on its own it does not show whether compilation passed or failed.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[1\]](#ref-1)</sup>

### Completion

Once a `COMPLETE` message has arrived, the compiler's data structures are finished and an executable may be produced from them. Status report values are available to a metaprogram while it handles the `COMPLETE` message.<sup>[\[4\]](#ref-4)</sup><sup>[\[8\]](#ref-8)</sup>

### Phase messages

Each time compilation reaches a new step of the compilation phase enum, the compiler sends a phase message. The steps include the point at which all source code has been parsed, the point at which type checking has covered everything it can, and the point at which all target code has been built. Other messages report individual stages, such as parsing a procedure, generating bytecode, or producing an executable. When custom linking is enabled, the compiler also sends a `READY_FOR_CUSTOM_LINK_COMMAND` phase message.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup><sup>[\[12\]](#ref-12)</sup>

### Declaration messages

A `CODE_TYPECHECKED` message is sent each time some code finishes type checking, and that code's declarations can then be inspected. A `FILE` message is sent once for each file loaded for compilation, so importing one module usually produces one or more `FILE` messages. Other messages provide the syntax tree of a type-checked procedure, with type annotations, and some report that the executable is being written.<sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

### Type checking completion

The `TYPECHECKED_ALL_WE_CAN` message includes `num_items_waiting_to_typecheck`. A value of 0 means nothing is waiting, and the target workspace has no remaining work. If a metaprogram adds code while compilation runs, the compiler parses and type checks that code and then reports the phase again.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup>

## Message order

The compiler delivers messages in a defined order through a conceptual interface that is separate from its internal implementation. Message handlers are not guaranteed to run ahead of other ready-to-compile expressions. After type checking, a message lists what exists in the program for metaprograms. After the compiler sends a message, it waits until its recipients have seen and acknowledged it.<sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup>

## Intercepting a build

Compilation and type-checking events can be hooked by a build script, which processes them while the compiler runs. Through the messages it receives, a metaprogram can read or change code. A metaprogram can also follow status reports about the target program during the build.<sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

The default metaprogram begins interception by calling `compiler_begin_intercept`. Interception can be restricted to declarations that have notes, or it can cover every message.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup>

A build script can have the compiler supply messages each time code is type checked. A metaprogram can request messages, route them to modules, and finish compilation when the message announcing completion arrives.<sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

User code can run a routine on each message to check for errors. Messages can be intercepted while a separate file compiles. A wait for messages can also be bounded by a set time, after which the build script continues if nothing has arrived. The compiler presents non-declarations to an external program as declarations, so that program always receives a declaration.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup><sup>[\[31\]](#ref-31)</sup>

## Ending interception

If a metaprogram leaves the message loop before receiving `COMPLETE`, the call clears the messages that are still waiting. Calling `compiler.compiler_end_intercept` with a workspace ends interception for that workspace.<sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

```jai
compiler.compiler_end_intercept(p.tests_workspace);
```

## See also

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [Workspaces](Specification-Workspaces)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Value go brrrrrrr (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:13:44](https://www.youtube.com/watch?v=4MBXWFfGYpo&t=824s)
2. <a id="ref-2"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:03:24](https://www.youtube.com/watch?v=VUvYxlHDWV0&t=3804s)
3. <a id="ref-3"></a>[Compiler, and Game, Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:24:00](https://www.youtube.com/watch?v=-qH0E7YVPSs&t=1440s)
4. <a id="ref-4"></a>[Try Editor (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:36:13](https://www.youtube.com/watch?v=7pGsRz48yjM&t=2173s)
5. <a id="ref-5"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:22](https://www.youtube.com/watch?v=9nx08aBjG5s&t=4342s)
6. <a id="ref-6"></a>[4. Jai Wednesday - Tagging Your Code (UNOFFICIAL Abner Coimbre, 2019), at 0:15:07](https://www.youtube.com/watch?v=poAKh6c3GYI&t=907s)
7. <a id="ref-7"></a>[The Joy of Programming in Jai - Part 11: Advanced Compilation (Nuno Afonso, 2020), at 0:07:31](https://www.youtube.com/watch?v=7T-dlAlQ0J8&t=451s)
8. <a id="ref-8"></a>[Highlight: Programming Language Beta Q\&A (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:32:20](https://www.youtube.com/watch?v=8PknIuByV2k&t=1940s)
9. <a id="ref-9"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:29:55](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5395s)
10. <a id="ref-10"></a>[Compiler De-buge (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:17:04](https://www.youtube.com/watch?v=PfxuaSOdWBg&t=1024s)
11. <a id="ref-11"></a>[4. Jai Wednesday - Tagging Your Code (UNOFFICIAL Abner Coimbre, 2019), at 0:14:32](https://www.youtube.com/watch?v=poAKh6c3GYI&t=872s)
12. <a id="ref-12"></a>[Short pre workday livestream custom link command message (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:20:00](https://www.youtube.com/watch?v=8C7zHWchkxo&t=1200s)
13. <a id="ref-13"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:31:34](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5494s)
14. <a id="ref-14"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:32:54](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5574s)
15. <a id="ref-15"></a>[Jai's Goal: 1 Million Lines per Second (Jonathan Blow Clips, 2026), at 0:15:58](https://www.youtube.com/watch?v=XRxg7sOHOfE&t=958s)
16. <a id="ref-16"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:09:30](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=4170s)
17. <a id="ref-17"></a>[The power and simplicity of Jai (Valigo, 2026), at 0:14:11](https://www.youtube.com/watch?v=V5M9tVMfOUE&t=851s)
18. <a id="ref-18"></a>[Programming. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:52:13](https://www.youtube.com/watch?v=ywtiRIcta-I&t=6733s)
19. <a id="ref-19"></a>[Compiler Programming (UNOFFICIAL Jonathan Blow stream archive, 2021), at 4:16:40](https://www.youtube.com/watch?v=y1iH90Q6AS0&t=15400s)
20. <a id="ref-20"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:21:01](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8461s)
21. <a id="ref-21"></a>[Programming Discussion: Making Programming Language Parsers, and whatever else. (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:21:22](https://www.youtube.com/watch?v=hgvI3VKxhDA&t=8482s)
22. <a id="ref-22"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 1:06:36](https://www.youtube.com/watch?v=jda3wgZxlgA&t=3996s)
23. <a id="ref-23"></a>[Productive Programming with the JAI Programming Language (NWCPP - Northwest C++ Users Group, 2024), at 0:34:59](https://www.youtube.com/watch?v=bsxFnOMKkgE&t=2099s)
24. <a id="ref-24"></a>[Finest Worksong, Exhuming McCarthy, Strange, The One I Love, Lightnin' Hopkins... (2) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:25:44](https://www.youtube.com/watch?v=m5GhHQ8WLEc&t=5144s)
25. <a id="ref-25"></a>[Jonathan Blow - Jai Demo and Design Explanation (KEYNOTE) - Updated (LambdaConf, 2025), at 0:12:17](https://www.youtube.com/watch?v=IdpD5QIVOKQ&t=737s)
26. <a id="ref-26"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:55:21](https://www.youtube.com/watch?v=DAZ2naafvB4&t=6921s)
27. <a id="ref-27"></a>[It doesn't have to be this bad (Valigo, 2026), at 0:07:43](https://www.youtube.com/watch?v=JPqcew5Ki8M&t=463s)
28. <a id="ref-28"></a>[#Gamelab2018 - Jon Blow's Design decisions on creating Jai a new language for game programmers (Gamelab Conference, 2018), at 0:35:06](https://www.youtube.com/watch?v=uZgbKrDEzAs&t=2106s)
29. <a id="ref-29"></a>[Game Engine Programming: Compile-Time Checks in user code #programming #gamedev (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:11:00](https://www.youtube.com/watch?v=bh_GBcJIAq8&t=660s)
30. <a id="ref-30"></a>[4. Jai Wednesday - Tagging Your Code (UNOFFICIAL Abner Coimbre, 2019), at 0:14:26](https://www.youtube.com/watch?v=poAKh6c3GYI&t=866s)
31. <a id="ref-31"></a>[I'm not sleeping right now, so let's speed up the compiler more. (2) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:53:15](https://www.youtube.com/watch?v=UgFl5mwpBzk&t=3195s)
32. <a id="ref-32"></a>[Systems programming On Linux with Jai, test runner edition (Valigo, 2025), at 0:35:17](https://www.youtube.com/watch?v=Y_FArSsm5OU&t=2117s)
33. <a id="ref-33"></a>[Shipping the Beta (Bugsnax may be involved) (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:09:02](https://www.youtube.com/watch?v=EWSdHR2Ft24&t=4142s)

---

Source: [`docs/spec/compile-time/messages.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/compile-time/messages.md), published with its references linked.
