# Extensions/Regex

> **API reference:** [Extensions/Regex on the docs site](https://jacket.matteopolak.com/api/Extensions/Regex) has every declaration with its signature, examples and source link.

Regular expressions with full Unicode support, whose patterns can be compiled while your
program compiles. `compile` builds one at run time; `Static` builds one at compile time and
types its named groups. `find`, `captures`, `replace` and `split` work on either.

```jai
Regex :: #import "Extensions/Regex";

// Compiled while the program compiles: a bad pattern is a compile error, and named
// groups become typed fields (an integer for a run of digits, an enum for a few words).
Date :: Regex.Static("(?<year>[0-9]{4})-(?<month>[0-9]{2})-(?<day>[0-9]{2})");
date, ok := Regex.parse(Date, "2026-10-11"); // date.year is a u16, date.month a u8

// Compiled at run time, for a pattern only known then.
user_pattern := "[a-z]+";
re, compiled, error := Regex.compile(user_pattern);
assert(compiled);
defer Regex.free_regex(*re);
words := Regex.find_all(*re, "one two");
defer array_free(words);
assert(words.count == 2 && words[1].text == "two");
```

Matching takes time linear in the text for every pattern: there are no backreferences and no
look-around, and the engines are automata, never an exponential backtracker.

Credits: the syntax and matching rules follow Rust's regex crate by Andrew Gallant and the
Rust Project developers (MIT OR Apache-2.0, https://github.com/rust-lang/regex).
The Unicode tables in `unicode_data.jai` are generated from the Unicode Character Database; its
license is `LICENSE-unicode.txt` in this folder.

## Import

```jai
#import "Extensions/Regex";
```

## Types

| Name | Summary |
| --- | --- |
| `Captures` | Where each group matched, from `captures` or `captures_all`. |
| `Error` | Why a pattern did not compile, from `compile`. |
| `Match` | One match: its byte range and a view of the matched text, from `find` or `find_all`. |
| `Options` | Pattern flags, also settable inside the pattern: (?i) (?m) (?s) (?U) (?x) (?R) (?-u). |
| `Regex` | A compiled pattern from `compile`. |

## Procedures

| Name | Summary |
| --- | --- |
| `captures` | The leftmost match at or after `start`, with where each group matched. |
| `captures_all` | `captures` for every match, as `find_all` finds them. |
| `captures_into` | Like `captures`, into your own struct (see `parse_into`). |
| `clone` | A regex for another thread: it shares the compiled pattern (parse, programs and one-pass table) with `re` and has a search cache of its own, so it costs far less than a second... |
| `compile` | Compiles `pattern`. |
| `escape` | `text` with every regex metacharacter escaped, so it matches literally. |
| `find` | The leftmost match at or after byte `start`. |
| `find_all` | Every match, left to right, not overlapping. |
| `free_regex` | Releases everything `compile` allocated for the regex: the parsed pattern, both programs and the search tables. |
| `group` | Group `index`'s text, and whether it took part in the match. |
| `is_match` | Whether the pattern matches anywhere in `text`, starting at or after byte `start`. |
| `is_one_pass` | Whether captures for this pattern are found in a single scan, which makes `captures` faster. |
| `parse` | The whole of `text` against the pattern, with its named groups parsed. |
| `parse_into` | Like parse, into your own struct: each field takes the named group of the same name, and is a string, integer, float, bool (`true` / `false`) or enum (a member's name, any case). |
| `replace` | Returns a copy of `text` with the first match replaced, allocated with the context allocator for the caller to free. |
| `replace_all` | Returns a copy of `text` with every match replaced; `replacement` and the result work as in `replace`. |
| `replace_n` | Returns a copy of `text` with the first `limit` matches replaced (all of them when limit < 0), as `replace` does. |
| `span` | Group `index`'s byte range, or -1, -1. |
| `split` | The pieces of `text` between matches, as views into `text`, in a new array the caller frees. |

---

Generated from [`stdlib/Extensions/Regex/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Regex/module.jai) and its doc comments. Fix the source, not this page.
