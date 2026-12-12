# Extensions/Web

> **API reference:** [Extensions/Web on the docs site](https://jacket.matteopolak.com/api/Extensions/Web) has every declaration with its signature, examples and source link.

Compile-time HTML components and a concurrent static-site writer.
Templates preserve literal bytes and escape value holes for their HTML context.

```jai
out: Out;
defer free(*out);
title := "A & B";
html(*out, "<h1>{title}</h1>");
assert(as_string(*out) == "<h1>A &amp; B</h1>");
```

## Import

```jai
#import "Extensions/Web";
```

## Types

| Name | Summary |
| --- | --- |
| `Html` | Markup that the caller has checked is safe for its insertion context. |
| `Link_Check` | How far `check_links` checks each internal link. |
| `Out` | Reusable page storage. |
| `Site_Writer` | Concurrent output-tree metadata and collected errors. |
| `Template` | Implementation entry points used by generated templates. |

## Procedures

| Name | Summary |
| --- | --- |
| `append` | Appends bytes verbatim; use html or the escaping helpers for untrusted text. |
| `append_html` | Appends checked markup. |
| `as_string` | A borrowed string with the same lifetime as `bytes`; nothing is copied. |
| `bytes` | A borrowed contiguous view, valid until the next append, reset or deinit. |
| `check_links` | Reports sorted, unique internal-link problems with the API site's resolution rules. |
| `compact_css` | Removes CSS block comments and blank/edge whitespace, preserving quoted strings. |
| `compact_js` | Drops indentation, blank lines and whole-line // comments, preserving other JS bytes. |
| `content_stamp` | Eight lowercase hex digits: the high half of FNV-1a 64, matching API-site asset URLs. |
| `escape_attribute` | Escapes quoted attributes, including both quote styles. |
| `escape_text` | Escapes ampersands and angle brackets, copying safe runs together. |
| `free` | Releases the page's storage and zeroes the page. |
| `html` | Compiles a constant template in the caller's scope. |
| `init` | Prepares a writer for `out_dir`, where links resolve against `base_url`. |
| `render_parallel` | Renders jobs on a Thread_Group. |
| `reset` | Clears a page while retaining array capacity for the next page. |
| `write_file` | Writes an asset, which also counts as a link target. |
| `write_page` | Writes a page as `<path>.html` (the root page, with an empty path, as `index.html`) and copies its unescaped links into writer-owned storage. |

---

Generated from [`stdlib/Extensions/Web/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Web/module.jai) and its doc comments.
