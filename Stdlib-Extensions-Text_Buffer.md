# Extensions/Text_Buffer

> **API reference:** [Extensions/Text_Buffer on the docs site](https://jacket.matteopolak.com/api/Extensions/Text_Buffer) has every declaration with its signature, examples and source link.

An editable UTF-8 text buffer with undo, for editors.

The text sits in a piece table, so inserting or deleting in a large file costs the number of edits
made so far, not the size of the file. Lines are found by binary search. Offsets are byte offsets;
move the cursor on character boundaries with `next_grapheme` and `previous_grapheme`.

```jai
#import "Extensions/Text_Buffer";

buffer: Text_Buffer;
defer free_buffer(*buffer);
set_text(*buffer, "hello\nworld");
insert(*buffer, 5, ", there");
erase(*buffer, 0, 1);
assert(line_text(*buffer, 0) == "ello, there");
undo(*buffer);
assert(line_text(*buffer, 0) == "hello, there");
```

## Import

```jai
#import "Extensions/Text_Buffer";
```

## Types

| Name | Summary |
| --- | --- |
| `Change_Proc` | A procedure told that `removed` bytes at `offset` were replaced by `inserted` bytes. |
| `Edit` | One recorded change: `removed` was replaced by `inserted` at `offset`. |
| `History` | A buffer's undo and redo stacks. |
| `Piece` | A run of bytes in one of the buffer's two backing arrays. |
| `Text_Buffer` | The text being edited. |
| `Watcher` | One registered change callback and the `data` it is called with; see `watch_changes`. |
| `Word_Class` | What a code point counts as when moving by words. |

## Procedures

| Name | Summary |
| --- | --- |
| `begin_group` | Makes every edit until the matching `end_group` undo as one step. |
| `buffer_to_string` | The whole text as a new string, made with `allocator`. |
| `byte_at` | The byte at `offset`, or 0 outside the text. |
| `can_redo` | Whether `redo` has anything to redo. |
| `can_undo` | Whether `undo` has anything to undo. |
| `copy_range` | A copy of the bytes from `start` up to `end`, made with `allocator`. |
| `decode_at` | Decodes the code point at byte `index`. |
| `end_group` | Ends the group that `begin_group` started. |
| `erase` | Deletes `count` bytes from `offset`. |
| `find_text` | The offset of the first `needle` at or after `from`, or -1. |
| `free_buffer` | Frees everything the buffer owns and leaves it empty. |
| `free_history` | Frees the stacks and the text of every edit in them. |
| `insert` | Inserts `text` at `offset`. |
| `line_count` | The number of lines: one more than the newlines, so an empty buffer has one empty line. |
| `line_end` | The offset just past the last byte of `line`, before its line break (`\n` or `\r\n`). |
| `line_of_offset` | The line that holds `offset`, or the last line for an offset at the end. |
| `line_start` | The offset of the first byte of `line`. |
| `line_text` | The text of `line` without its line break. |
| `moved_offset` | Where `position` is after `removed` bytes at `offset` were replaced by `inserted` bytes. |
| `next_word` | The offset where the word right of `index` ends. |
| `previous_code_point` | The start of the code point that ends at `index`, the inverse of the steps `decode_at` takes forward: a byte that is not part of a well-formed sequence ending at `index` is a code point of its own. |
| `previous_word` | The offset where the word left of `index` starts. |
| `redo` | Redoes the last undone step. |
| `replace` | Replaces `count` bytes at `offset` with `text`, as one undo step. |
| `seal_undo` | Stops the next typed character from merging into the previous undo step. |
| `set_text` | Replaces the whole text with a copy of `text` and forgets the undo history. |
| `stop_watching` | Stop calling the watcher that was given `data`. |
| `text_range` | The bytes from `start` up to `end`. |
| `undo` | Undoes the last step. |
| `watch_changes` | Have `changed` called, with `data`, after every change to the text. |
| `word_class` | The class of a code point for word movement. |

---

Generated from [`stdlib/Extensions/Text_Buffer/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Text_Buffer/module.jai) and its doc comments.
