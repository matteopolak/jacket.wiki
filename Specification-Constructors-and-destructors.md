[Specification](Specification) › [Structs](Specification#structs) › Constructors and destructors

Struct constructors and destructors and when they run.

## Constructors and initializers

A constructor is a procedure that the user declares, and it can perform arbitrary actions. An initializer is compiler-generated, while a constructor is user-specified, so the two are different things.<sup>[\[1\]](#ref-1)</sup><sup>[\[2\]](#ref-2)</sup><sup>[\[3\]](#ref-3)</sup>

The compiler always generates a constructor for a struct. Constructor slots are separate, so program introspection can distinguish compiler-generated constructors from user-specified ones.<sup>[\[4\]](#ref-4)</sup><sup>[\[5\]](#ref-5)</sup>

## Declaring constructors

### Declaration and arguments

A struct can specify at most one destructor. The constructor receives a pointer to the value it constructs. If a constructor has more than one argument, the compiler also generates a one-argument forwarding constructor that fills in the defaults and calls the original constructor.<sup>[\[6\]](#ref-6)</sup><sup>[\[7\]](#ref-7)</sup><sup>[\[8\]](#ref-8)</sup>

### Default constructors

A constructor that takes no parameters is the default constructor. Declaring a constructor disables the default constructor. Jai does not have copy constructors.<sup>[\[9\]](#ref-9)</sup><sup>[\[10\]](#ref-10)</sup><sup>[\[11\]](#ref-11)</sup>

### Errors

Declaring multiple constructors is an error when the compiler cannot disambiguate the procedure call. When a constructor has a type mismatch, the compiler does not report the construction site.<sup>[\[12\]](#ref-12)</sup><sup>[\[13\]](#ref-13)</sup>

## Invocation

A constructor can be called like an ordinary procedure after construction. Constructor and destructor invocation ignores procedure return values.<sup>[\[14\]](#ref-14)</sup><sup>[\[15\]](#ref-15)</sup>

## Construction

### Automatic construction and `construct`

A constructor runs automatically only when an object is declared on the stack. `construct` is polymorphic and can run on any type. It runs a struct's initializer when one exists, and otherwise sets the memory to zero. The constructor runs after that step. For a struct, the initializer and constructor are inlined at the construction site.<sup>[\[16\]](#ref-16)</sup><sup>[\[17\]](#ref-17)</sup><sup>[\[18\]](#ref-18)</sup><sup>[\[19\]](#ref-19)</sup>

### `new`

[`new`](Specification-Allocators-and-temporary-storage) is not a macro and is not a built-in language construct; it is a procedure whose type must be known at compile time. `new` uses a custom allocator when one has been set. It allocates on the heap, initializes the value, and runs the constructor, and the caller must free the memory.<sup>[\[20\]](#ref-20)</sup><sup>[\[21\]](#ref-21)</sup><sup>[\[22\]](#ref-22)</sup><sup>[\[23\]](#ref-23)</sup><sup>[\[24\]](#ref-24)</sup><sup>[\[25\]](#ref-25)</sup>

### Arrays

A constructor runs for each element of an array declared on the stack, including the elements of multidimensional arrays. `construct` on an array runs the element constructor and initializer for each element.<sup>[\[26\]](#ref-26)</sup><sup>[\[27\]](#ref-27)</sup><sup>[\[28\]](#ref-28)</sup>

```jai
construct(memory_type_of a)
```

When `constructor of` is requested for an array type, the compiler builds an array constructor on demand. The compiler does not build an array constructor when the element type has no constructor.<sup>[\[29\]](#ref-29)</sup><sup>[\[30\]](#ref-30)</sup>

### Order of construction

A struct's constructor calls the constructors of its substructs, and those run before the containing struct's constructor. Global constructors run in an arbitrary order.<sup>[\[31\]](#ref-31)</sup><sup>[\[32\]](#ref-32)</sup><sup>[\[33\]](#ref-33)</sup>

## Destruction

### Destructors

A destructor runs at the end of the scope in which its object is declared, including when the value has already been released manually. Destructor code is separate from memory deallocation, so memory can be released without calling the destructor, and calling a destructor does not free memory.<sup>[\[34\]](#ref-34)</sup><sup>[\[35\]](#ref-35)</sup><sup>[\[36\]](#ref-36)</sup><sup>[\[37\]](#ref-37)</sup>

### `delete`

`delete` is polymorphic and can run on any type. When applied to a pointer, it inlines the struct's destructor if one exists, and then frees the pointer.<sup>[\[17\]](#ref-17)</sup><sup>[\[38\]](#ref-38)</sup>

## See also

- [Structs](Specification-Structs)
- [Struct members and access](Specification-Struct-members-and-access)
- [Struct literals and initialization](Specification-Struct-literals-and-initialization)
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout)
- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

## References

1. <a id="ref-1"></a>[Compiler Progress Report + Demo (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:17:44](https://www.youtube.com/watch?v=DAZ2naafvB4&t=4664s)
2. <a id="ref-2"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:46:52](https://www.youtube.com/watch?v=RWQhXr24vr8&t=10012s)
3. <a id="ref-3"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:28:55](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8935s)
4. <a id="ref-4"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:28:37](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8917s)
5. <a id="ref-5"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:22:10](https://www.youtube.com/watch?v=RWQhXr24vr8&t=15730s)
6. <a id="ref-6"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:37:00](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2220s)
7. <a id="ref-7"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:22:31](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4951s)
8. <a id="ref-8"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:09:05](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4145s)
9. <a id="ref-9"></a>[Compiler: Working on Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:16:02](https://www.youtube.com/watch?v=KKrBwpiMyFA&t=962s)
10. <a id="ref-10"></a>[Compiler: Working on Stuff (UNOFFICIAL Jonathan Blow stream archive, 2020), at 0:19:49](https://www.youtube.com/watch?v=KKrBwpiMyFA&t=1189s)
11. <a id="ref-11"></a>[Editing Text Files (UNOFFICIAL Jonathan Blow stream archive, 2021), at 6:10:53](https://www.youtube.com/watch?v=4skAOGAcFjE&t=22253s)
12. <a id="ref-12"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:22:55](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4975s)
13. <a id="ref-13"></a>[Saturday Night Compiler Improvement Stream PARTY (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:24:49](https://www.youtube.com/watch?v=9nx08aBjG5s&t=15889s)
14. <a id="ref-14"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:51:37](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=3097s)
15. <a id="ref-15"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:22:06](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4926s)
16. <a id="ref-16"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:55:53](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=3353s)
17. <a id="ref-17"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:22:36](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=1356s)
18. <a id="ref-18"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:56:03](https://www.youtube.com/watch?v=RWQhXr24vr8&t=6963s)
19. <a id="ref-19"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:07](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2647s)
20. <a id="ref-20"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:50](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=1670s)
21. <a id="ref-21"></a>[Compiler Programming (7) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:27:32](https://www.youtube.com/watch?v=rtzoDHc3PWw&t=1652s)
22. <a id="ref-22"></a>[Slideshow Program, part 2: Input Handling, File Format, Text and Background Colors (Jonathan Blow, 2017), at 0:07:45](https://www.youtube.com/watch?v=H-QUTUyje1k&t=465s)
23. <a id="ref-23"></a>[Demo: Code Modification (Jonathan Blow, 2016), at 0:21:54](https://www.youtube.com/watch?v=59lKAlb6cRg&t=1314s)
24. <a id="ref-24"></a>[Compiler Bug Divestment Program (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:17:50](https://www.youtube.com/watch?v=xsnw-cFcbRE&t=1070s)
25. <a id="ref-25"></a>[Learning Jai Programming – Episode 5 | Pointers \& Scope Directives (Steven McCauley, 2026), at 0:55:04](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=3304s)
26. <a id="ref-26"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:56:01](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=3361s)
27. <a id="ref-27"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:34:01](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=2041s)
28. <a id="ref-28"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 4:26:31](https://www.youtube.com/watch?v=RWQhXr24vr8&t=15991s)
29. <a id="ref-29"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:26:19](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8779s)
30. <a id="ref-30"></a>[Christmastream: Compiler Programming (1) (UNOFFICIAL Jonathan Blow stream archive, 2019), at 2:26:49](https://www.youtube.com/watch?v=RWQhXr24vr8&t=8809s)
31. <a id="ref-31"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:11:59](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4319s)
32. <a id="ref-32"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:35:11](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=2111s)
33. <a id="ref-33"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:31:02](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=5462s)
34. <a id="ref-34"></a>[Jai enterprizzze xml opengl edition part 3 \[live 2025-02-11\] (Valigo, 2025), at 3:24:28](https://www.youtube.com/watch?v=kv3vV9Fc1bU&t=12268s)
35. <a id="ref-35"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:23:37](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=5017s)
36. <a id="ref-36"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 1:12:30](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=4350s)
37. <a id="ref-37"></a>[Constructors, Destructors (Jonathan Blow, 2017), at 0:50:30](https://www.youtube.com/watch?v=8C6zuDDGU2w&t=3030s)
38. <a id="ref-38"></a>[Demo: Constructors, Destructors (UNOFFICIAL Jonathan Blow stream archive, 2019), at 0:44:33](https://www.youtube.com/watch?v=HVxM4-i_vZc&t=2673s)

---

Source: [`docs/spec/structs/constructors.md`](https://github.com/matteopolak/jacket/blob/main/docs/spec/structs/constructors.md), published with its references linked.
