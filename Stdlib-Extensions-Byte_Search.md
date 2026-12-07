# Extensions/Byte_Search

> **API reference:** [Extensions/Byte_Search on the docs site](https://jacket.matteopolak.com/api/Extensions/Byte_Search) has every declaration with its signature, examples and source link.

Fast searches for bytes and substrings, with vector instructions.

```jai
Byte_Search :: #import "Extensions/Byte_Search";

text := "id,name;note\nneedle in a/haystack";
at := Byte_Search.find(text, #char "\n"); // the first newline, or -1
at = Byte_Search.find_any(text, .[#char ",", #char ";"]);
at = Byte_Search.find(text, "needle"); // the first "needle", or -1
at = Byte_Search.find_last(text, #char "/");

// A needle searched for many times: its analysis is done once.
finder := Byte_Search.make_finder("needle");
at = Byte_Search.find(*finder, text, start = at + 1);
```

Every search takes `start` and returns a position in the whole text, or -1. Every search is
linear in the text, including substring search with a needle built to defeat it.

## Import

```jai
#import "Extensions/Byte_Search";
```

## Types

| Name | Summary |
| --- | --- |
| `Byte_Set` | A set of bytes to search for, any number of them. |
| `Finder` | A needle prepared for repeated searches. |

## Procedures

| Name | Summary |
| --- | --- |
| `contains` | Whether `byte` is in the set. |
| `count` | How many times `byte` occurs in the text. |
| `find` | The first `byte` at or after `start`, or -1. |
| `find_any` | The first of any of `bytes` at or after `start`, or -1. |
| `find_last` | The last `byte` before `end` (-1: the end of the text), or -1. |
| `find_last_any` | The last of any of `bytes` before `end` (-1: the end of the text), or -1. |
| `find_pair` | The first i at or after `start` where text[i] is in `first` and text[i + gap] is in `second`, or -1. |
| `find_triple` | The same with three sets: text[i] in `first`, text[i + gap_2] in `second`, text[i + gap_3] in `third`, with gap_3 the largest gap. |
| `make_byte_set` | Builds the `Byte_Set` holding `bytes`. |
| `make_finder` | Analyses `needle` once so that `find` and `find_last` on the `Finder` skip that work. |

---

Generated from [`stdlib/Extensions/Byte_Search/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Byte_Search/module.jai) and its doc comments. Fix the source, not this page.
