# System

> **API reference:** [System on the docs site](https://jacket.matteopolak.com/api/System) has every declaration with its signature, examples and source link.

Asks the operating system about the machine, the user and the running program.

- `get_username`, `get_home_directory` and `get_machinename` for who and where.
- `get_path_of_running_executable` for the program's own path.
- `get_number_of_processors` for how many cores there are.
- `get_error_value` and `get_error_string` for the last OS error.

Strings returned here live in temporary storage; copy one to keep it.

```jai
path := get_path_of_running_executable();
assert(path.count > 0);
```

## Import

```jai
#import "System";
```

## Procedures

| Name | Summary |
| --- | --- |
| `get_error_string` | Returns the system's message for an error code, such as "No such file or directory". |
| `get_error_value` | Returns the last error code the operating system set: `errno` on Unix, `GetLastError` on Windows. |
| `get_error_value_and_string` | Returns the last OS error code together with its message. |
| `get_home_directory` | Returns the home directory of `username`, or of the current user when it is empty, and whether the lookup worked. |
| `get_machinename` | Returns the machine's host name, or an empty string if it cannot be read. |
| `get_number_of_processors` | How many processors of a kind the machine has. |
| `get_passwd_for_user` | Returns the user database entry for `username`, or for the current user when it is empty. |
| `get_path_of_running_executable` | Returns the full path of the running program, or an empty string if it cannot be found. |
| `get_username` | Returns the name of the current user and whether the lookup worked. |
| `read_cpu_counter` | Returns a fast, monotonic tick count for timing short spans. |

---

Generated from [`stdlib/System/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/System/module.jai) and its doc comments. Fix the source, not this page.
