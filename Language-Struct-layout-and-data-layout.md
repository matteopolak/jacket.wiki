Alignment, padding, packing, size, placement, SOA and bitfields.

## Field order

Jai does not optimize struct layout. The compiler may insert padding between fields but does not reorder them, so the declared field order is the memory order. The order of members can affect alignment. <sup>[1](https://www.youtube.com/watch?v=K45J_9jns7w&t=1110s "jblow-2014-12-11-q-iteration-arrays-uninitialized-values-enums, 0:18:30") [2](https://www.youtube.com/watch?v=WptjbQ0kf1k&t=9503s "valigo-2025-10-19-test-runner-from-scratch-advanced, 2:38:23") [3](https://www.youtube.com/watch?v=RWQhXr24vr8&t=23168s "jblow-stream-2019-01-29-christmastream-compiler-programming-1, 6:26:08") [4](https://www.youtube.com/watch?v=cmvLQWdukh0&t=1477s "jblow-stream-2020-06-22-compiler-lets-documenting, 0:24:37") [5](https://www.youtube.com/watch?v=qdFzCKriWuM&t=1811s "jblow-stream-2019-01-29-game-engine-programming-animation-improvements, 0:30:11")</sup>

## Padding and alignment

Structs are padded so that their fields are aligned. The padding is C-style, so a field can occupy existing padding without increasing the size of the struct. Compiler directives can control struct padding and alignment manually. <sup>[1](https://www.youtube.com/watch?v=UYLHA_Ey8Ys&t=5408s "tsoding-daily-2023-06-27-do-we-even-need-garbage-collector, 1:30:08") [2](https://www.youtube.com/watch?v=l0ayvWL3Gog&t=11134s "jblow-stream-2021-12-08-new-rewind-ui-streaming-as-long, 3:05:34") [3](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5474s "jblow-stream-2020-06-22-compiler-lets-documenting, 1:31:14")</sup>

## Size

The byte size of a struct counts the storage for every member plus any padding between members. The target platform does not determine that size. A struct cannot be sized until the types of all its members are known, and the compiler derives the size from those member types. <sup>[1](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5382s "jblow-stream-2020-06-22-compiler-lets-documenting, 1:29:42") [2](https://www.youtube.com/watch?v=cmvLQWdukh0&t=5407s "jblow-stream-2020-06-22-compiler-lets-documenting, 1:30:07") [3](https://www.youtube.com/watch?v=ZNIF_QEgjaQ&t=13336s "jblow-stream-2019-09-04-working-that-compiler-stuff-3, 3:42:16") [4](https://www.youtube.com/watch?v=juXdhS_erNQ&t=12651s "jblow-stream-2021-11-25-compiler-work-sorry-fake-news-marathon, 3:30:51")</sup>

## Placement

`#place` places a struct field at a specified storage location, and it can also place a contained struct. <sup>[1](https://www.youtube.com/watch?v=DN6kY5iH8ys&t=12785s "jblow-2023-05-15-treemap-viewer-part-3, 3:33:05") [2](https://www.youtube.com/watch?v=rau24i4w0V4&t=1742s "jblow-stream-2022-07-09-lets-experiment-most-scary-tearunners-flavors-rau24i4w0v4, 0:29:02")</sup>

```jai
#place _11; floats: [9]
```

A `#place a` directive within a struct makes the following declaration overlap the storage starting at member `a`, which gives a second view of that same storage. <sup>[1](https://www.reddit.com/r/Jai/comments/18cv6ed/im_porting_a_piece_of_code_that_was_written_in/kcdcdrs/ "reddit-2023-12-07-im-porting-piece-code-that-was-kcdcdrs")</sup>

jaic still accepts `#place` but warns that it is deprecated. The current spelling is `#overlay(a)` written before the member that shares the storage, as in `#overlay(_11) floats: [9] float;`.

## Packing and bit fields

Smaller member types are not packed together. Bit fields in the C style are absent from the language. <sup>[1](https://www.youtube.com/watch?v=K45J_9jns7w&t=1123s "jblow-2014-12-11-q-iteration-arrays-uninitialized-values-enums, 0:18:43") [2](https://www.reddit.com/r/Jai/comments/1s4srr8/does_jai_have_anything_like_bit_fields_or_bit_sets/ocqemk0/ "reddit-2026-03-27-does-jai-have-anything-like-bit-ocqemk0")</sup>

## Internal and exposed layout

The compiler keeps an internal layout for struct values and converts between it and a separately defined layout that the language exposes. The offsets of struct fields must match the offsets that type info reports. <sup>[1](https://www.youtube.com/watch?v=tP3T5cJ8Jo4&t=3852s "jblow-stream-2021-09-16-value, 1:04:12") [2](https://www.youtube.com/watch?v=1PhTtrRfnW8&t=7391s "jblow-stream-2019-09-04-compiler-big-structural-changes, 2:03:11")</sup>

## Struct of arrays

The language has no built-in struct-of-arrays or array-of-structs layout, because the original SOA/AOS feature was removed. <sup>[1](https://www.youtube.com/watch?v=aD9gdTr98YU&t=1394s "jblow-stream-2025-02-27-we-have-been-kicking-compiler-butt, 0:23:14") [2](https://www.youtube.com/watch?v=f9VZpoRsq_Q&t=5917s "jblow-stream-2025-03-17-documentholio, 1:38:37")</sup>

---

Generated from [`docs/language/struct-layout.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/struct-layout.md).
