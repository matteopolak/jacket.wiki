# Extensions/Io

> **API reference:** [Extensions/Io on the docs site](https://jacket.matteopolak.com/api/Extensions/Io) has every declaration with its signature, examples and source link.

Fibers and non-blocking IO. `io_run` starts a scheduler on the calling thread; inside it `spawn`
starts fibers, which wait for sleeps, channels, sockets and files without blocking the thread.
`make_channel`, `Wait_Group` and `Fiber_Mutex` coordinate fibers, `tcp_listen`, `accept` and
`connect` do TCP, and `Reader` and `Writer` give files, sockets and pipes one shape. A
`Line_Reader` reads any of them a line at a time.

```jai
Io :: #import "Extensions/Io";

results: *Io.Channel(int); // a fiber's procedure cannot capture locals: share through a global or pass data

main :: () {
    Io.io_run(() { // the scheduler runs on this thread
        results = Io.make_channel(int, 4);
        defer Io.free(results);

        for 1..4 Io.spawn((n: int) {
            Io.sleep(10 * n);
            Io.send(results, n);
        }, it);

        total := 0;

        for 1..4 {
            value, err := Io.recv(results);
            assert(err == .NONE);
            total += value;
        }

        assert(total == 10);
    });
}
```

A fiber is a lightweight thread that the program switches itself. It has its own small stack and
runs until it blocks (`sleep`, `yield`, a channel, a `Wait_Group`, a `Fiber_Mutex`), when the
scheduler runs another one. All fibers of an `io_run` share one OS thread, so they never run at
the same time and need no locks to share data. A blocking call returns `.CANCELED` once
`cancel` has been called for its fiber.

WebAssembly cannot switch stacks, so importing this module for wasm is a compile error.

## Import

```jai
#import "Extensions/Io";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `STACK_BYTES` | `256 * 1024` | The stack of each fiber, in bytes, including its guard page. Address space only: the OS commits pages as the fiber touches them (Windows commits it all up front). |
| `POOL_LIMIT` | `1024` | How many finished fibers keep their stack for reuse. |
| `TEMPORARY_BYTES` | `2048` | The temporary storage each fiber gets, in bytes; `0` gives none. |

## Types

| Name | Summary |
| --- | --- |
| `Address` | An IP address and port. |
| `Address_Family` | The IP version of an `Address`: `IPV4`, `IPV6`, or `NONE` for an `Address` that was never filled in (and for what `parse_address` returns when the text is not an address). |
| `Backend` | The system facility a scheduler waits on: `IO_URING` or `EPOLL` on Linux, `KQUEUE` on macOS, `IOCP` or `IORING` on Windows. |
| `Capabilities` | What the engine found it could use, from `capabilities`. |
| `Close_Proc` | Closes the source. |
| `Condition` | Fibers waiting until another fiber says that something changed. |
| `Fiber_Mutex` | A lock for fibers. |
| `File_Mode` | How `open_file` opens a file. |
| `Io_Error` | Why a blocking call returned early or failed. |
| `Io_File` | An open file from `open_file`; close it with `close`. |
| `Io_Statistics` | What the running scheduler has done so far, for tests and diagnostics (nothing here is needed to use the module). |
| `Line_Reader` | Reads lines from `source`. |
| `Local_Drop` | What `set_scheduler_local` is given to release a value when its scheduler ends. |
| `Pipe_Half` | One direction of a pipe: the bytes written and not yet read. |
| `Pipe_Stream` | One end of a pipe made by `make_pipe`: what one end writes, the other reads. |
| `Read_Proc` | Reads what is there, up to `buffer.count` bytes, waiting for at least one: 0 means the end. |
| `Reader` | A source of bytes: a pointer to its data and the procedures to use on it. |
| `Tcp_Listener` | A listening socket from `tcp_listen`. |
| `Tcp_Stream` | A connected socket, from `accept` or `connect`. |
| `Wait_Group` | Waits for a number of tasks, as many as were `add`ed and have not yet been `done`. |
| `Wait_Proc` | Waits until `read` would not have to wait: a byte is there, the source ended, or it failed (the `read` that follows says which). |
| `Write_Proc` | Writes at least one byte of `bytes` (all of it for a sink that never waits) and returns how many. |
| `Writer` | A sink for bytes, the counterpart of `Reader`: a pointer to its data, a `write_proc` and an optional `close_proc`. |

## Constants

| Name | Summary |
| --- | --- |
| `CONNECT_ATTEMPT_DELAY_MS` | How long `connect_any` waits for an attempt before it starts the next one, in milliseconds (RFC 8305's recommended connection attempt delay). |
| `DEFAULT_LINE_LIMIT` | The default for `make_line_reader`'s `limit`: the longest line it accepts, in bytes. |
| `NO_DEADLINE` | A `with_deadline` argument that adds no limit. |

## Procedures

| Name | Summary |
| --- | --- |
| `accept` | Waits for the next connection. |
| `add` | Adds `count` tasks for the `Wait_Group` to wait for. |
| `address_to_string` | `1.2.3.4:80` or `[::1]:80`, in temporary storage. |
| `address_v4` | An IPv4 address from its four octets, `a.b.c.d`, and a port in host order. |
| `backend` | The backend the running scheduler uses: `.IO_URING`, `.EPOLL`, `.KQUEUE`, `.IOCP`, `.IORING`, or `.NONE` where IO is not implemented. |
| `backend_name` | `backend` as text: "io_uring", "epoll", "kqueue", "iocp", "ioring" or "none", the names `JAI_IO_BACKEND` takes. |
| `backend_reason` | Why the running scheduler does not use the first choice on this system (for example "io_uring is disabled here" when it fell back to epoll). |
| `can_wait_readable` | Whether `wait_readable` works on `reader`, which is when its source supplies a `wait_proc` (a TCP stream does; a file or a pipe end does not). |
| `cancel` | Makes the blocking calls of `fiber` return `.CANCELED`, now and from now on. |
| `capabilities` | What the running scheduler's engine found it could use. |
| `catch_interrupts` | Makes SIGINT and SIGTERM set the flag `interrupted` reads, instead of ending the process. |
| `clear_interrupt` | Clears the flag (tests that run several servers in one process). |
| `close` | No more values will be sent. |
| `connect` | Connects to `address`. |
| `connect_any` | Connects to the first of `addresses` that accepts, by Happy Eyeballs (RFC 8305): the first address is tried at once and each next one `delay_ms` after the previous attempt started, or as soon as one... |
| `connect_unix` | Connects to the Unix-domain socket at `path`. |
| `current` | The handle of the running fiber. |
| `done` | Marks one task of the `Wait_Group` finished, waking its waiters when it was the last. |
| `error_text` | One line describing `error`. |
| `file_size` | The size of the file in bytes. |
| `free` | Frees a channel from `make_channel`. |
| `in_scheduler` | Whether the calling code runs on a fiber of a scheduler, that is inside `io_run`. |
| `interrupted` | True once SIGINT or SIGTERM arrived after `catch_interrupts`, or `request_interrupt` ran. |
| `io_run` | Runs `proc` as the first fiber of a new scheduler on this thread and returns when it has returned. |
| `io_run_threads` | Starts `count` schedulers, each on a thread of its own, runs `proc` as the first fiber of every one, and returns when all have finished. |
| `io_statistics` | Returns the counters of the current scheduler, or all zeros before its first name lookup. |
| `is_canceled` | Whether the running fiber was canceled, for loops that do not block. |
| `last_platform_code` | The system's error number behind the last failed IO call of the running fiber, such as `ENOENT`, for when an `Io_Error` of `.OTHER` needs a closer look. |
| `local_address` | The address this socket is bound to; with `tcp_listen(":0")`, which port it got. |
| `lock` | Takes the lock, waiting for whoever holds it. |
| `make_channel` | A channel that holds up to `capacity` values, made with `context.allocator`. |
| `make_line_reader` | A line reader over `source` that accepts lines of up to `limit` bytes (not counting the line ending). |
| `make_pipe` | Two connected ends. |
| `name_of_backend` | The name of a backend as `JAI_IO_BACKEND` spells it, such as `"epoll"`, or `"none"` for `.NONE`. |
| `notify_all` | Wakes every fiber waiting on the condition; `notify_one` wakes only the first. |
| `notify_one` | Wakes the fiber that has waited longest, if any. |
| `open_file` | Opens `path`. |
| `open_stream_file` | Opens a POSIX byte stream (a terminal, FIFO, or `/dev/stdin`) for non-blocking reads. |
| `parse_address` | Reads an address literal: `1.2.3.4:80`, `:8080` (any IPv4 address), `[::1]:80`, `1.2.3.4`, `::1`. |
| `peer_address` | The far end of a connected stream. |
| `processor_count` | The number of processors, for sizing `io_run_threads`. |
| `read` | Waits for data and reads what is there, up to `buffer.count` bytes. 0 means the peer closed its end. |
| `read_all` | Reads to the end of the source into memory from `context.allocator` (free it with `free`). |
| `read_at` | Reads at `offset`; the file's position does not move. |
| `read_file` | The whole content of a file, in memory from `context.allocator` (free it with `free`). |
| `read_full` | Reads until `buffer` is full. |
| `read_json` | Reads a document to the end of `reader` and decodes it as a `T`: the same value or error as `from_json(T, text)` for the same bytes, however they arrive (a pipe written in small pieces, a socket). |
| `read_line` | The next line without its line ending (`\n` or `\r\n`), or the error that ended the reading: `.END_OF_FILE` once the source has ended and every line was handed out, `.INVALID` for a line longer than... |
| `reader_of` | The file as a `Reader`. |
| `recv` | Takes the oldest value, blocking while the channel is empty. |
| `release_unused_stack` | Gives the memory of the running fiber's stack that no frame uses any more back to the system: the pages below the current frames that earlier, deeper calls touched. |
| `request_interrupt` | Sets the flag by hand, as a signal would (tests and programs that stop themselves). |
| `resolve` | Looks `host` up (an address literal, or a name for the system's resolver, which runs on a helper thread so only this fiber waits) and gives one address: the first IPv4 one, or the first address if it... |
| `resolve_all` | Looks `host` up like `resolve` and gives every address it has, at most 16, in the order to try them: the system's preference, with IPv6 and IPv4 addresses alternating... |
| `scheduler_local` | The value a library stored for `key` on the running scheduler, or null. |
| `send` | Puts `value` into the channel, blocking while it is full. |
| `set_scheduler_local` | Stores `value` for `key` on the running scheduler; `drop` (if not null) gets it when the scheduler ends. |
| `shutdown_write` | Closes the sending side; the peer reads the end of the stream once it has what was sent. |
| `sleep` | Blocks this fiber, not the thread, for at least `milliseconds`. |
| `spawn` | Starts `proc` as a new fiber on the current scheduler and returns its handle. |
| `tcp_listen` | Listens on `address` (a literal such as `":8080"`, port 0 picks a free one; see `local_address`). |
| `try_lock` | Takes the lock if it is free, without waiting; returns whether it did. |
| `try_recv` | A `recv` that gives up instead of blocking: the value and whether there was one. |
| `try_send` | A `send` that gives up instead of blocking: whether the value was taken. |
| `unix_listen` | Listens on the socket file `path`. |
| `unlock` | Releases the lock taken with `lock` or `try_lock`, handing it to the fiber that has waited longest. |
| `wait` | Blocks until the `Wait_Group`'s count is back to zero. |
| `wait_readable` | Waits until `read` would not wait: bytes have arrived, the peer closed its end, or the connection failed (`read` then says which). |
| `with_deadline` | The one way to bound a wait. |
| `with_grace` | Runs `body` clear of the running fiber's deadline and cancel, for cleanup that has to happen after one of them fired: telling a server to stop a query, a goodbye message. |
| `write` | Sends all of `data`, waiting as often as it takes. |
| `write_at` | Writes all of `data` at `offset`; the file's position does not move. |
| `write_file` | Creates or replaces a file with `data`. |
| `write_some` | Sends some of `data`: at least one byte unless `data` is empty. |
| `writer_of` | The file as a `Writer`. |
| `yield` | Lets the other ready fibers run first. |

---

Generated from [`stdlib/Extensions/Io/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Io/module.jai) and its doc comments.
