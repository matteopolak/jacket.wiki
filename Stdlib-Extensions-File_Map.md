# Extensions/File_Map

> **API reference:** [Extensions/File_Map on the docs site](https://jacket.matteopolak.com/api/Extensions/File_Map) has every declaration with its signature, examples and source link.

Releasing a file that `File`'s `map_entire_file_start` returned.

`unmap_entire_file` takes the `Map_File_Info` back: it unmaps the view on Windows and frees the text elsewhere.

```jai
#import "File";
#import "Extensions/Environment";
#import "Extensions/File_Map";
base := environment_variable("TMPDIR");
if base == "" base = environment_variable("TEMP");
if base == "" base = "/tmp";
path := tprint("%/jai-doc-file-map.txt", base);
defer file_delete(path);

assert(write_entire_file(path, "mapped"));
info, ok := map_entire_file_start(path);
assert(ok && info.data == "mapped");
unmap_entire_file(*info);
assert(info.data.count == 0);
```

## Import

```jai
#import "Extensions/File_Map";
```

## Procedures

| Name | Summary |
| --- | --- |
| `unmap_entire_file` | Releases what `map_entire_file_start` returned and leaves `data` empty: it unmaps the view on Windows and frees the text elsewhere. |

---

Generated from [`stdlib/Extensions/File_Map/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/File_Map/module.jai) and its doc comments. Fix the source, not this page.
