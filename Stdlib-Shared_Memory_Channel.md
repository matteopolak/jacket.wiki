# Shared_Memory_Channel

> **API reference:** [Shared_Memory_Channel on the docs site](https://jacket.matteopolak.com/api/Shared_Memory_Channel) has every declaration with its signature, examples and source link.

A one-way message queue between two programs (or two parts of one) over shared memory.

A channel has one reader and one writer. The reader creates it by name with `reader_create_channel`, the writer attaches
with `writer_connect`. The writer sends a message by reserving room (`writer_reserve_message`), filling it in place and
committing it (`writer_commit_message`); the reader finds messages in order with `reader_poll_for_message`, reads them
in place and finishes each with `reader_done_with_message`. Nothing copies the payload and nothing blocks: a full ring
makes a reserve fail, an empty one makes a poll find nothing, and the program decides how to wait. The ring keeps messages
whole, 8-byte aligned, so a message must fit in the ring in one piece.

The pieces are lock-free and safe for exactly one reader and one writer, possibly in different processes. The other end
is not trusted to be well-behaved: a damaged header or cursor is reported as a fatal error instead of being followed.
Needs Linux, macOS or Windows. Names and the lifetime of the shared object are described on `reader_create_channel`.

```jai,skip_on(wasm)
name := tprint("jai-doc-%", to_nanoseconds(current_time_monotonic()));

ok, reader := reader_create_channel(name, 512);
assert(ok);
connected, writer := writer_connect(name);
assert(connected);

reserved_ok, reserved := writer_reserve_message(*writer, 3);
assert(reserved_ok);
memcpy(reserved.user_write_pointer, "abc".data, 3);
assert(writer_commit_message(*writer, reserved));

found, fatal, message := reader_poll_for_message(*reader);
assert(found && !fatal && message.user_read_bytes == 3);
assert(reader_done_with_message(*message));

assert(writer_disconnect(*writer));
assert(reader_release_channel(*reader));
```

## Import

```jai
#import "Shared_Memory_Channel";
```

## Types

| Name | Summary |
| --- | --- |
| `Read_Channel` | The reading end of a channel, from `reader_create_channel`. |
| `Read_Message` | A message the reader has found with `reader_poll_for_message`: `user_read_pointer` and `user_read_bytes` give its payload, which is read in place in the shared region. |
| `Write_Channel` | The writing end of a channel, from `writer_connect`. |

## Procedures

| Name | Summary |
| --- | --- |
| `reader_create_channel` | Creates the channel called `name` with a region of `bytes` bytes and returns it as `(success, channel)`. |
| `reader_done_with_message` | Marks the message as read and frees its space for the writer; the payload must not be used afterwards. |
| `reader_poll_for_message` | Looks for the next message without waiting and returns `(found, fatal_error, message)`. |
| `reader_release_channel` | Closes the reading end and removes the channel's name, so no writer can connect afterwards; a connected writer sees the reader as gone and its reserves fail. |
| `writer_commit_message` | Publishes a reserved message: from this call on the reader can find it. |
| `writer_connect` | Connects to the channel called `name` as its writer and returns `(success, channel)`. |
| `writer_disconnect` | Disconnects the writer: the channel marks the writer as gone, the mapping is closed and `channel.header` is cleared. |
| `writer_reserve_message` | Claims room for a message of `data_bytes` bytes and returns `(success, reserved)`; write the payload into `reserved.user_write_pointer`, then call `writer_commit_message`. |

---

Generated from [`stdlib/Shared_Memory_Channel/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Shared_Memory_Channel/module.jai) and its doc comments. Fix the source, not this page.
