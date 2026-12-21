[Specification](Specification) › [Context and memory](Specification#context-and-memory) › Allocators and temporary storage

Allocators, `new`, `alloc`, heap and temporary storage.

## Allocator model

Jai never allocates implicitly and has no automatic memory management. Allocation and initialization are separate operations. An allocator takes the form of one procedure pointer, not a bundle of individual function pointers. Types are not intended to own allocators.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup><sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

Allocators come in several kinds, and the caller picks the allocator, so the allocation behaviour of a string varies with that choice.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup>

## Allocator lifetime

An allocator may be stopped and later brought back up. The first time it starts, it supplies allocator data for the first heap. Calls made to a stopped allocator are illegal until it is started again.<sup>[\[8\]](#ref-8)</sup><sup>[\[9\]](#ref-9)</sup>

## Freeing

Freeing memory through an allocator other than the one that allocated it is flagged by the compiler. Exempt from this check are `temporary_allocator_proc` and `pool_allocator_proc`.<sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

## Heaps and pools

Jai allows a heap to be cleared once it is no longer required. Heap memory allocated ahead of time is handled by the allocator that is in effect at that moment. A program may use the temporary allocator as its main allocator, which is not the usual arrangement, and a pooled allocator may serve as the heap's main allocator.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup><sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

A pool allocator draws blocks from a slower allocator and then portions them out rapidly. Releasing every allocation in a pool returns the pool to its initial state. Resetting a pool allocator releases everything allocated within it.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup>

## Temporary storage

### Structure

Temporary storage is a regional memory area for data with brief lifetimes, such as intermediate results. It is held inside the context, which refers to the default temporary storage through a pointer. Its core is a fixed-size buffer that serves as an arena, and its allocations sit in a separate arena that includes overflow pages. A program may create temporary storages in any quantity.<sup>[\[19\]](#ref-19)</sup><sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup>

Temporary storage lies outside the stack. Requesting n bytes moves the cursor n bytes forward and returns the block that begins at the earlier position. The temporary allocator uses a linear strategy, advancing its pointer while free memory is available.<sup>[\[25\]](#ref-25)</sup><sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup>

The context holds temporary storage, which makes it available to the standard library and to third-party code. The temporary allocator and its infrastructure are implemented entirely in user space. Temporary storage may be used at any point.<sup>[\[28\]](#ref-28)</sup><sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Lifetime and reset

Unlike stack-frame memory, which ends when its procedure returns, a temporary storage allocation may be returned from the procedure that made it. Memory obtained with `alloc A` in a procedure's stack frame cannot leave that procedure as its result. Temporary storage is also unsuitable for data that must outlive the current frame or be observed by another thread.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup><sup>[\[34\]](#ref-34)</sup>

Temporary storage keeps its state from one frame to the next unless it is reset, and resetting it wrongly can introduce a bug. The caller must reset it, because temporary storage cannot detect the end of the main loop. Using a saved mark and a deferred reset with temporary storage inside a procedure gives that procedure the effect of a secondary stack.<sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup><sup>[\[38\]](#ref-38)</sup><sup>[\[39\]](#ref-39)</sup>

The temporary allocator does not free memory on its own; the program decides when memory is released. A dynamic array that uses the temporary allocator needs no explicit free. Individual allocations may be released periodically while the storage itself stays intact.<sup>[\[34\]](#ref-34)</sup><sup>[\[40\]](#ref-40)</sup><sup>[\[23\]](#ref-23)</sup>

### Overflow and fallback

Once temporary storage is exhausted, allocation falls to its overflow allocator. The behavior when a temporary allocator page fills up can be configured, and by default another page is obtained and linked into a list. A context that is created without its own temporary storage makes the temporary allocator fall back to the default allocator, which is the general heap allocator.<sup>[\[41\]](#ref-41)</sup><sup>[\[42\]](#ref-42)</sup><sup>[\[43\]](#ref-43)</sup><sup>[\[44\]](#ref-44)</sup>

### Threads

A thread's temporary storage starts out as a copy of the storage it began from, so modifying it leaves the original storage's fields untouched. Each thread keeps its own temporary storage, and the thread that is executing is the only one that should alter it. Pointers into temporary storage should not be passed to another thread. A thread may replace the allocator of its temporary storage, and cleanup then releases only the initial data and overflow pages owned by the earlier allocator.<sup>[\[45\]](#ref-45)</sup><sup>[\[46\]](#ref-46)</sup><sup>[\[47\]](#ref-47)</sup><sup>[\[48\]](#ref-48)</sup><sup>[\[49\]](#ref-49)</sup>

## Compile-time allocation

Allocations made during compilation last for the whole compilation and are released when the compiler exits. None of them is carried into the program at run time. The compiler guarantees that individual compile-time allocations sit together in memory. Compile-time metaprograms are permitted to invoke procedures that draw on temporary storage.<sup>[\[50\]](#ref-50)</sup><sup>[\[51\]](#ref-51)</sup><sup>[\[52\]](#ref-52)</sup><sup>[\[53\]](#ref-53)</sup>

## See also

- [The context](Specification-The-context)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Late Night Compiler Fixprovements (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:17:52](https://www.youtube.com/watch?v=nnEyR5DleQs&t=4672s)
2. <a id="ref-2"></a>[Compiler Progress Report (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:31](https://www.youtube.com/watch?v=1b6dWlmc6pA&t=4351s)
3. <a id="ref-3"></a>[Q\&A: Compiler Progress Report, July 2019 (Jonathan Blow, 2019), at 0:21:06](https://www.youtube.com/watch?v=RuNr092aXIw&t=1266s)
4. <a id="ref-4"></a>[Jonathan Blow on Solving Dependency Hell and Memory Management in Jai (Jonathan Blow Clips, 2026), at 0:13:33](https://www.youtube.com/watch?v=ccV9aae8DIc&t=813s)
5. <a id="ref-5"></a>[Sub-Only Night-Time Undo UI Programming and Chill (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:52:00](https://www.youtube.com/watch?v=HzNrKL3Rr78&t=3120s)
6. <a id="ref-6"></a>[Game Pro Gramming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:52:02](https://www.youtube.com/watch?v=Pwxvl2UFq7M&t=6722s)
7. <a id="ref-7"></a>[Refactoring portions of the code generator. (Jonathan Blow, 2019), at 1:07:01](https://www.youtube.com/watch?v=ndRrSGttlus&t=4021s)
8. <a id="ref-8"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 1:15:28](https://www.youtube.com/watch?v=jda3wgZxlgA&t=4528s)
9. <a id="ref-9"></a>[The Jai situation is insane! (Tsoding Daily, 2025), at 1:15:54](https://www.youtube.com/watch?v=jda3wgZxlgA&t=4554s)
10. <a id="ref-10"></a>[Short Compiler Stream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:07:25](https://www.youtube.com/watch?v=eoKU0Nm2wf8&t=445s)
11. <a id="ref-11"></a>[Short Compiler Stream (UNOFFICIAL Jonathan Blow stream archive, 2023), at 0:16:06](https://www.youtube.com/watch?v=eoKU0Nm2wf8&t=966s)
12. <a id="ref-12"></a>[Let's Documenting about Memory Management for Compiler and also What Else? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:04:00](https://www.youtube.com/watch?v=4O5DT1TEDYQ&t=7440s)
13. <a id="ref-13"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:32:01](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=1921s)
14. <a id="ref-14"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:25:57](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=12357s)
15. <a id="ref-15"></a>[Finishing + Documenting Compiler Stuff in a Starbucks, Yay (UNOFFICIAL Jonathan Blow stream archive, 2022), at 3:26:05](https://www.youtube.com/watch?v=t9XQ-d3chmo&t=12365s)
16. <a id="ref-16"></a>[Demo: Implicit Context (Jonathan Blow, 2015), at 0:04:44](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=284s)
17. <a id="ref-17"></a>[Demo: Implicit Context (Jonathan Blow, 2015), at 0:08:36](https://www.youtube.com/watch?v=ciGQCP6HgqI&t=516s)
18. <a id="ref-18"></a>[Making Adaptable Music Player (Tsoding Daily, 2026), at 1:04:18](https://www.youtube.com/watch?v=S7FvdaMUTdc&t=3858s)
19. <a id="ref-19"></a>[Learning Jai Programming – Episode 2 (Compiler Options \& Memory Basics, 2026), at 1:34:09](https://www.youtube.com/watch?v=uM3MVgmin-s&t=5649s)
20. <a id="ref-20"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:44:26](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=9866s)
21. <a id="ref-21"></a>[Programming Language Q\&A, December 2022 (Jonathan Blow, 2022), at 1:36:08](https://www.youtube.com/watch?v=OAIqCpqszVw&t=5768s)
22. <a id="ref-22"></a>[Jai's Alternative to Garbage Collection (Jonathan Blow Clips, 2026), at 0:02:29](https://www.youtube.com/watch?v=sEax8CQmgwo&t=149s)
23. <a id="ref-23"></a>[Native desktop programming with immediate mode UI with Jai on Linux LIVE (Valigo, 2025), at 0:37:40](https://www.youtube.com/watch?v=goMRxCarlbg&t=2260s)
24. <a id="ref-24"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:42:58](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=2578s)
25. <a id="ref-25"></a>[Game Engine Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:40](https://www.youtube.com/watch?v=Aah9E_DdcrA&t=3040s)
26. <a id="ref-26"></a>[Jai's Alternative to Garbage Collection (Jonathan Blow Clips, 2026), at 0:02:37](https://www.youtube.com/watch?v=sEax8CQmgwo&t=157s)
27. <a id="ref-27"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 2:50:42](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=10242s)
28. <a id="ref-28"></a>[Demo: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:02:43](https://www.youtube.com/watch?v=SSVHWrYG974&t=163s)
29. <a id="ref-29"></a>[OpenGL work will continue until morale improves - live Jai programming on Linux (Valigo, 2025), at 0:43:01](https://www.youtube.com/watch?v=eWnbN2ZdLdE&t=2581s)
30. <a id="ref-30"></a>[Compilermas (UNOFFICIAL Jonathan Blow stream archive, 2022), at 0:14:37](https://www.youtube.com/watch?v=HZZzZuvPGcc&t=877s)
31. <a id="ref-31"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:35:10](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=12910s)
32. <a id="ref-32"></a>[Q\&A: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:14:51](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=891s)
33. <a id="ref-33"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:30:21](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=12621s)
34. <a id="ref-34"></a>[Compiler Programming: Game Code Cleanup (no camera today) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:50:15](https://www.youtube.com/watch?v=AioxhBrA6rs&t=3015s)
35. <a id="ref-35"></a>[Let's Documenting about Memory Management for Compiler and also What Else? (UNOFFICIAL Jonathan Blow stream archive, 2021), at 2:35:54](https://www.youtube.com/watch?v=4O5DT1TEDYQ&t=9354s)
36. <a id="ref-36"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:33:38](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=12818s)
37. <a id="ref-37"></a>[Demo: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:07:03](https://www.youtube.com/watch?v=SSVHWrYG974&t=423s)
38. <a id="ref-38"></a>[Q\&A: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:01:51](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=111s)
39. <a id="ref-39"></a>[Q\&A: Temporary Storage, Expandable Context, Placeholders (Jonathan Blow, 2017), at 0:14:35](https://www.youtube.com/watch?v=FCbUV8oSDgI&t=875s)
40. <a id="ref-40"></a>[Compiler Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:07:58](https://www.youtube.com/watch?v=mEXk8gnX2u0&t=4078s)
41. <a id="ref-41"></a>[ChowDSP Coding LIvestream #9 (Jai and Real-Time Contexts) (The Audio Programmer, 2023), at 1:31:25](https://www.youtube.com/watch?v=5lMzqgrzOpw&t=5485s)
42. <a id="ref-42"></a>[OpenGL bindings from scratch in Jai \[part2\] (Valigo, 2025), at 1:10:55](https://www.youtube.com/watch?v=hFl7IyxbuE4&t=4255s)
43. <a id="ref-43"></a>[OpenGL bindings from scratch in Jai \[part2\] (Valigo, 2025), at 1:11:07](https://www.youtube.com/watch?v=hFl7IyxbuE4&t=4267s)
44. <a id="ref-44"></a>[OpenGL bindings from scratch in Jai \[part2\] (Valigo, 2025), at 1:11:38](https://www.youtube.com/watch?v=hFl7IyxbuE4&t=4298s)
45. <a id="ref-45"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:24:47](https://www.youtube.com/watch?v=Hc54pB7IXak&t=5087s)
46. <a id="ref-46"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:28:11](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=12491s)
47. <a id="ref-47"></a>[Debug then maybe Let's Documenting then SHIP \*\*private\*\* beta! (UNOFFICIAL Jonathan Blow stream archive, 2020), at 1:24:05](https://www.youtube.com/watch?v=itu8DarE5tU&t=5045s)
48. <a id="ref-48"></a>[Compiler: Let's Documenting! (2) (UNOFFICIAL Jonathan Blow stream archive, 2020), at 3:29:47](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=12587s)
49. <a id="ref-49"></a>[Bugsnax from the Mailbag (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:47:20](https://www.youtube.com/watch?v=Hc54pB7IXak&t=2840s)
50. <a id="ref-50"></a>[Delivering Value to The People (UNOFFICIAL Jonathan Blow stream archive, 2021), at 1:14:07](https://www.youtube.com/watch?v=2a0LbqdZzd4&t=4447s)
51. <a id="ref-51"></a>[The World Is Not Ready For Jai (Valigo, 2026), at 0:39:21](https://www.youtube.com/watch?v=7xrskLZe0OY&t=2361s)
52. <a id="ref-52"></a>[Late Night, Tired but Making GAINS. (UNOFFICIAL Jonathan Blow stream archive, 2021), at 0:16:56](https://www.youtube.com/watch?v=z_LUH58tDBY&t=1016s)
53. <a id="ref-53"></a>[Game Engine Programming (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:02](https://www.youtube.com/watch?v=Aah9E_DdcrA&t=4322s)

---

Source: [`docs/spec/memory/allocators.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/memory/allocators.md), published with its references linked.
