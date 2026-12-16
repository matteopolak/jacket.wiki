Pointers, dereferencing, relative pointers and null.

## Pointer types

The `*` symbol is placed in front of the pointed-to type to form a pointer type. Declaring such a pointer type does not require knowing the size of the type it points to. A pointer type can be built on a type that is fixed at compile time. The example declares `manager` as a variable of pointer type to `Entity_Manager`. <sup>[1](https://www.youtube.com/watch?v=aHyxcGo-Ipw&t=7166s "jblow-stream-2026-07-08-mirror-beam-stream-maybe-pizza, 1:59:26") [2](https://www.youtube.com/watch?v=ZjWx6HoFcos&t=5990s "jblow-stream-2019-05-15-working-that-compiler-stuff-4, 1:39:50") [3](https://www.youtube.com/watch?v=xH3SuCgJZeA&t=2960s "jblow-stream-2019-01-29-compiler-demo-small-features-improvements, 0:49:20")</sup>

```jai
manager: *Entity_Manager
```

Every pointer occupies 8 bytes. A void pointer accepts any other pointer through an implicit conversion, so assigning one to it needs no explicit cast. <sup>[1](https://www.youtube.com/watch?v=wgBubNXQlZw&t=4513s "jblow-stream-2020-12-04-programming-oceananigans-8, 1:15:13") [2](https://www.youtube.com/watch?v=jo6gAwy4xcE&t=2882s "jblow-stream-2020-07-23-compiler-lets-documenting-2, 0:48:02")</sup>

## Addresses and parameters

Jai uses one symbol for both pointers and taking addresses. Taking a pointer to a value allows code to modify the value through it, while otherwise the code works on a copy. <sup>[1](https://www.youtube.com/watch?v=LZ0GZU7mcwc&t=3772s "andreherman-2026-11-18-pong-from-scratch-jai-1, 1:02:52") [2](https://www.youtube.com/watch?v=Ovan3HbYuW8&t=4687s "jblow-stream-2025-02-07-drilling-holes-ocean, 1:18:07")</sup>

Calls must supply a pointer for every parameter declared with a pointer type. Passing a pointer lets the callee change the value it refers to. A parameter that lets a procedure alter an array's contents takes the form of a fixed-size array reached through a pointer. <sup>[1](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3198s "andreherman-2026-11-26-pong-from-scratch-jai-2-final, 0:53:18") [2](https://www.youtube.com/watch?v=iLemkiSEyhU&t=3190s "andreherman-2026-11-26-pong-from-scratch-jai-2-final, 0:53:10") [3](https://www.youtube.com/watch?v=q5k4ZGFBbxw&t=324s "judah-2024-07-03-random-compile-time-bindings-generator-jai, 0:05:24")</sup>

## Dereferencing

The postfix `.*` operator dereferences a pointer (`*x` takes an address, and `<<p` is a deprecated older spelling of `p.*`). Placing a dereference on the left of an assignment stores into the pointed-to value. The example below reads the value through `value_pointer`, replaces a negative value with zero, and writes the result back through the same pointer. <sup>[1](https://www.youtube.com/watch?v=7xrskLZe0OY&t=1841s "valigo-2026-05-19-world-not-ready-jai, 0:30:41") [2](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1336s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 0:22:16") [3](https://www.youtube.com/watch?v=As5XL0C4rR4&t=3891s "jblow-2023-05-09-improving-invaders, 1:04:51")</sup>

```jai
value := value_pointer.*;
if value < 0 value = 0;
value_pointer.* = value;
```

## Implicit dereference

An implicit dereference is associated with a call to a function whose parameter is automatically dereferenced. In an assignment, an implicit dereference takes the form of an implicit cast combined with a pointer-dereference operation. An expression of type `u8` used where `[] u8` is expected is reported as a mismatch in levels of indirection. Only structs are auto-dereferenced. <sup>[1](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=4470s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 1:14:30") [2](https://www.youtube.com/watch?v=_7CYiaOyzUo&t=1330s "valigo-2025-02-02-jai-metaprogramming-detecting-implicit, 0:22:10") [3](https://www.youtube.com/watch?v=hx8laU_uyB4&t=15002s "jblow-stream-2021-03-22-sidney-coleman-tuesdays-2, 4:10:02") [4](https://www.youtube.com/watch?v=sz6M4lZvnEc&t=572s "jblow-2023-05-11-improving-invaders, 0:09:32")</sup>

## Pointer arithmetic

Subtracting one pointer from another may produce an integer giving the distance between them. The `+=` operator can be applied to `cursor.data`, as the example below shows. <sup>[1](https://www.youtube.com/watch?v=0mQbBayzDPI&t=987s "jblow-2020-01-15-compiler-livestream-using-metaprogramming-scan, 0:16:27") [2](https://www.youtube.com/watch?v=-ebAElUDnfc&t=17652s "jblow-stream-2021-10-02-line-must-be-drawn-here-jean, 4:54:12")</sup>

```jai
cursor.data += one
```

## Constant pointers

A pointer counts as known at compile time if its value is fixed at that point, or if the linker will later rewrite it. Adding a constant to a pointer, or subtracting one, produces a constant. An offset added to a constant pointer may still keep that pointer known during compilation. Casting a constant pointer to another pointer type keeps the result constant. <sup>[1](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26333s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:18:53") [2](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:39:24") [3](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=26402s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:20:02") [4](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=25233s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:00:33")</sup>

Dereferencing a constant pointer does not produce a constant. The result of subtracting one pointer from another is not constant either. <sup>[1](https://www.youtube.com/watch?v=Jd2e4MpNdao&t=27564s "jblow-stream-2020-12-03-programming-compiler-stuff-maybe-ship, 7:39:24")</sup>

## Ownership

The ownership mark is not part of the language: `*!` is rejected. It was an early design idea in which a pointer carrying an exclamation mark denotes ownership and the compiler can find some ownership errors statically. Jai has no smart pointer types. <sup>[1](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=3224s "jblow-2014-09-19-ideas-about-new-programming-language-games, 0:53:44") [2](https://www.youtube.com/watch?v=TH9VCN6UkyQ&t=3212s "jblow-2014-09-19-ideas-about-new-programming-language-games, 0:53:32") [3](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=2506s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:41:46")</sup>

## Relative pointers

jaic does not implement relative pointers yet: `*~` is rejected by the parser, so the rules below describe Jai but are not checked by the spec tests.

### Representation

A relative pointer holds a signed integer offset, measured from the address of the pointer's own storage, to its target. Because the offset is signed, the target can lie before or after the pointer. Its stored form is an integer, so no fix-up is needed once the data has been loaded or sent. No value that lacks a memory location can be a relative pointer. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5637s "jblow-stream-2022-01-10-delivering-value-people, 1:33:57") [2](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=3002s "jblow-stream-2022-01-10-delivering-value-people, 0:50:02") [3](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=6257s "jblow-stream-2022-01-10-delivering-value-people, 1:44:17") [4](https://www.youtube.com/watch?v=OXO5kjwteh8&t=3451s "jblow-stream-2019-01-29-compiler-debugging-simplification-4, 0:57:31")</sup>

### Range

Writing `*~$32` before the pointed-to type makes the offset a signed 32-bit value. With that offset, the target can lie up to 2GB before or after the pointer's storage location, and a signed 16-bit offset reaches 32767 bytes in either direction. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2821s "jblow-stream-2022-01-10-delivering-value-people, 0:47:01") [2](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5637s "jblow-stream-2022-01-10-delivering-value-people, 1:33:57")</sup>

```jai
p: *~$32 float;
```

### Dereference and casts

The result of dereferencing a relative pointer is the value it targets. A relative pointer kept in a struct yields a non-relative pointer when dereferenced. Relative pointers are unavailable for fixed arrays. A relative pointer cast to a pointer to `float` yields the value a full-size pointer would give. Taking the address of `p` with `*` and casting it to `*s32` exposes the stored integer. <sup>[1](https://www.youtube.com/watch?v=Hc54pB7IXak&t=7230s "jblow-stream-2021-05-15-bugsnax-from-mailbag, 2:00:30") [2](https://www.youtube.com/watch?v=RIJtKO8Bywc&t=558s "jblow-clips-2026-11-20-jonathan-blow-why-cs-declaration-syntax, 0:09:18") [3](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=8779s "jblow-stream-2022-01-10-delivering-value-people, 2:26:19") [4](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5377s "jblow-stream-2022-01-10-delivering-value-people, 1:29:37") [5](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=3002s "jblow-stream-2022-01-10-delivering-value-people, 0:50:02")</sup>

```jai
spy := cast(*s32) *p;
```

### Overflow

At present, assigning through a relative pointer is not checked for overflow. An out-of-range assignment can go unnoticed, and its effect surfaces only when a later read occurs. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7602s "jblow-stream-2022-01-10-delivering-value-people, 2:06:42") [2](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=7625s "jblow-stream-2022-01-10-delivering-value-people, 2:07:05")</sup>

### Null

A relative pointer whose stored integer is zero points at null. Printing a relative pointer gives the same output as printing an ordinary pointer, and printing a null relative pointer prints `null`. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=4389s "jblow-stream-2022-01-10-delivering-value-people, 1:13:09") [2](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=2842s "jblow-stream-2022-01-10-delivering-value-people, 0:47:22")</sup>

## Relative strings

A string or an array may use a relative representation when it contains pointers. A full-sized string can be turned into a relative string and returned to full size. A relative string converts implicitly to an absolute string, as the example below shows. <sup>[1](https://www.youtube.com/watch?v=SVYTvxGA1Yo&t=5693s "jblow-stream-2022-01-10-delivering-value-people, 1:34:53") [2](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=15175s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 4:12:55") [3](https://www.youtube.com/watch?v=EJXXbgNfsc0&t=9979s "jblow-stream-2019-01-29-compiler-debugging-simplification-programming, 2:46:19")</sup>

```jai
s: string = holder.names[2];
```

---

Generated from [`docs/language/pointers.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/pointers.md).
