# Extensions/Io_Uring

> **API reference:** [Extensions/Io_Uring on the docs site](https://jacket.matteopolak.com/api/Extensions/Io_Uring) has every declaration with its signature, examples and source link.

Linux's io_uring interface, as thin as the kernel makes it.

```jai,only(linux)
Io_Uring :: #import "Extensions/Io_Uring";

ring: Io_Uring.Ring;
if Io_Uring.ring_init(*ring, 8) < 0 return; // the kernel's -errno, or 0
defer Io_Uring.ring_deinit(*ring);

sqe := Io_Uring.get_sqe(*ring);
Io_Uring.prep_nop(sqe);
sqe.user_data = 42;

Io_Uring.submit_and_wait(*ring, 1);

cqe: *Io_Uring.io_uring_cqe;
assert(Io_Uring.wait_cqe(*ring, *cqe) == 0);
assert(cqe.user_data == 42 && cqe.res == 0);
Io_Uring.cqe_seen(*ring, cqe);
```

Three layers, each usable alone:
  - bindings.jai: the kernel's constants, enums and structs, GENERATED from linux/io_uring.h by
    tools/bindings/generator/generate.py with the kernel's names and layout (the `io_uring_sqe`, `io_uring_cqe`
    and `io_uring_params` of C), and `#assert`s that jaic lays each one out like C does.
  - syscalls.jai: io_uring_setup, io_uring_enter and io_uring_register, which return what the
    kernel returns: a result of 0 or more, or a negative errno.
  - ring.jai: a Ring that maps the shared memory and keeps the head and tail protocol (canonical
    sequentially consistent atomics, stronger than acquire/release): get_sqe, submit, peek_cqe,
    wait_cqe, cqe_seen, and probe_ops to ask which operations this kernel supports.

This is a binding, not an IO API: use Extensions/Io for fibers over files and sockets. Linux
only (the kernel interface exists nowhere else); the module is a compile error on other
systems. Whether io_uring works at run time depends on the kernel (5.1 or newer; the rings
here want 5.6 or newer for probing) and on its policy: containers and seccomp filters often
refuse the calls, and `kernel.io_uring_disabled` can switch it off. ring_init then returns
-ENOSYS or -EPERM; programs and tests should treat that as "not available" and carry on.

## Import

```jai
#import "Extensions/Io_Uring";
```

## Types

| Name | Summary |
| --- | --- |
| `io_sqring_offsets` | Filled with the offset for mmap(2) |
| `io_uring_attr_pi` | PI attribute information |
| `io_uring_buf_reg` | argument for IORING_(UN)`REGISTER_PBUF_RING` |
| `io_uring_buf_status` | argument for `IORING_REGISTER_PBUF_STATUS` |
| `io_uring_cqe` | IO completion data structure (Completion Queue Entry) |
| `io_uring_cqe32` | A 32-byte completion, as a ring created with IORING_SETUP_CQE32 delivers. |
| `io_uring_file_index_range` | Argument for `IORING_REGISTER_FILE_ALLOC_RANGE` The range is specified as [off, off + len) |
| `io_uring_files_update` | deprecated, see struct `io_uring_rsrc_update` |
| `io_uring_getevents_arg` | Argument for `io_uring_enter`(2) with `IORING_GETEVENTS` \| `IORING_ENTER_EXT_ARG` |
| `io_uring_msg_ring_flags` | `IORING_OP_MSG_RING` command types, stored in sqe->addr |
| `io_uring_napi` | argument for IORING_(UN)`REGISTER_NAPI` |
| `io_uring_params` | Passed in for `io_uring_setup`(2). |
| `io_uring_reg_wait` | Argument for `io_uring_enter`(2) with `IORING_GETEVENTS` \| `IORING_ENTER_EXT_ARG_REG` set, where the actual argument is an index into a previously... |
| `io_uring_register_op` | `io_uring_register`(2) opcodes and arguments |
| `io_uring_register_pbuf_ring_flags` | Flags for `IORING_REGISTER_PBUF_RING`. |
| `io_uring_register_restriction_op` | `io_uring_restriction`->opcode values |
| `io_uring_socket_op` | Argument for `IORING_OP_URING_CMD` when file is a socket |
| `io_uring_sqe` | IO submission data structure (Submission Queue Entry) |
| `io_uring_sqe128` | A 128-byte submission entry, as a ring created with IORING_SETUP_SQE128 hands out. |
| `io_uring_sync_cancel_reg` | Argument for `IORING_REGISTER_SYNC_CANCEL` |
| `io_uring_zcrx_ifq_reg` | Argument for `IORING_REGISTER_ZCRX_IFQ` |
| `io_uring_zcrx_rqe` | Zero copy receive refill queue entry |
| `io_wq_type` | io-wq worker categories |
| `Probe` | Which opcodes the running kernel supports. |
| `Ring` | One io_uring instance: its file descriptor and the two queues mapped from the kernel. |

## Constants

| Name | Summary |
| --- | --- |
| `ERR_PERM` | errno values this module returns or tests for. |
| `IORING_ACCEPT_MULTISHOT` | accept flags stored in sqe->ioprio |
| `IORING_ASYNC_CANCEL_ALL` | `ASYNC_CANCEL` flags. |
| `IORING_CQ_EVENTFD_DISABLED` | disable eventfd notifications |
| `IORING_CQE_F_BUFFER` | cqe->flags |
| `IORING_CQE_F_TSTAMP_HW` | The cqe->flags flag signifying whether it's a hardware timestamp |
| `IORING_ENTER_GETEVENTS` | `io_uring_enter`(2) flags |
| `IORING_FEAT_SINGLE_MMAP` | `io_uring_params`->features flags |
| `IORING_FILE_INDEX_ALLOC` | If sqe->`file_index` is set to this for opcodes that instantiate a new direct descriptor (like openat/openat2/accept), then `io_uring` will allocate an available direct descriptor instead of having... |
| `IORING_FIXED_FD_NO_CLOEXEC` | `IORING_OP_FIXED_FD_INSTALL` flags (sqe->`install_fd_flags`) |
| `IORING_FSYNC_DATASYNC` | sqe->`fsync_flags` |
| `IORING_MEM_REGION_REG_WAIT_ARG` | expose the region as registered wait arguments |
| `IORING_MEM_REGION_TYPE_USER` | initialise with user provided memory pointed by `user_addr` |
| `IORING_MSG_RING_CQE_SKIP` | `IORING_OP_MSG_RING` flags (sqe->`msg_ring_flags`) |
| `IORING_MSG_RING_FLAGS_PASS` | Pass through the flags from sqe->`file_index` to cqe->flags |
| `IORING_NOP_INJECT_RESULT` | `IORING_OP_NOP` flags (sqe->`nop_flags`) |
| `IORING_NOTIF_USAGE_ZC_COPIED` | cqe.res for `IORING_CQE_F_NOTIF` if `IORING_SEND_ZC_REPORT_USAGE` was requested |
| `IORING_OFF_SQ_RING` | Magic offsets for the application to mmap the data it needs |
| `IORING_POLL_ADD_MULTI` | `POLL_ADD` flags. |
| `IORING_RECVSEND_POLL_FIRST` | send/sendmsg and recv/recvmsg flags (sqe->ioprio) |
| `IORING_REGISTER_FILES_SKIP` | Skip updating fd indexes set to this value in the fd table |
| `IORING_RSRC_REGISTER_SPARSE` | Register a fully sparse file space, rather than pass in an array of all -1 file descriptors. |
| `IORING_RW_ATTR_FLAG_PI` | sqe->`attr_type_mask` flags |
| `IORING_SETUP_ATTACH_WQ` | attach to existing wq |
| `IORING_SETUP_CLAMP` | clamp SQ/CQ ring sizes |
| `IORING_SETUP_COOP_TASKRUN` | Cooperative task running. |
| `IORING_SETUP_CQE32` | CQEs are 32 byte |
| `IORING_SETUP_CQE_MIXED` | Allow both 16b and 32b CQEs. |
| `IORING_SETUP_CQSIZE` | app defines CQ size |
| `IORING_SETUP_DEFER_TASKRUN` | Defer running task work to get events. |
| `IORING_SETUP_HYBRID_IOPOLL` | Use hybrid poll in iopoll process |
| `IORING_SETUP_IOPOLL` | `io_context` is polled |
| `IORING_SETUP_NO_MMAP` | Application provides the memory for the rings |
| `IORING_SETUP_NO_SQARRAY` | Removes indirection through the SQ index array. |
| `IORING_SETUP_R_DISABLED` | start with ring disabled |
| `IORING_SETUP_REGISTERED_FD_ONLY` | Register the ring fd in itself for use with `IORING_REGISTER_USE_REGISTERED_RING`; return a registered fd index rather than an fd. |
| `IORING_SETUP_SINGLE_ISSUER` | Only one task is allowed to submit requests |
| `IORING_SETUP_SQ_AFF` | `sq_thread_cpu` is valid |
| `IORING_SETUP_SQ_REWIND` | When set, `io_uring` ignores SQ head and tail and fetches SQEs to submit starting from index 0 instead from the index stored in the head pointer. |
| `IORING_SETUP_SQE128` | SQEs are 128 byte |
| `IORING_SETUP_SQE_MIXED` | Allow both 64b and 128b SQEs. |
| `IORING_SETUP_SQPOLL` | SQ poll thread |
| `IORING_SETUP_SUBMIT_ALL` | continue submit on error |
| `IORING_SETUP_TASKRUN_FLAG` | If `COOP_TASKRUN` is set, get notified if task work is available for running and a kernel transition would be needed to run it. |
| `IORING_SQ_CQ_OVERFLOW` | CQ ring is overflown |
| `IORING_SQ_NEED_WAKEUP` | needs `io_uring_enter` wakeup |
| `IORING_SQ_TASKRUN` | task should enter the kernel |
| `IORING_TIMEOUT_ABS` | sqe->`timeout_flags` |
| `IORING_TIMESTAMP_HW_SHIFT` | `SOCKET_URING_OP_TX_TIMESTAMP` definitions |
| `IORING_TIMESTAMP_TYPE_SHIFT` | The cqe->flags bit from which the timestamp type is stored |
| `IORING_URING_CMD_FIXED` | sqe->`uring_cmd_flags` top 8bits aren't available for userspace `IORING_URING_CMD_FIXED` use registered buffer; pass this flag along with setting sqe->`buf_index`. |
| `IORING_ZCRX_AREA_SHIFT` | The bit from which area id is encoded into offsets |
| `IOSQE_ASYNC` | always go async |
| `IOSQE_BUFFER_SELECT` | select buffer from sqe->`buf_group` |
| `IOSQE_CQE_SKIP_SUCCESS` | don't post CQE if request succeeded |
| `IOSQE_FIXED_FILE` | sqe->flags |
| `IOSQE_IO_DRAIN` | issue after inflight IO |
| `IOSQE_IO_HARDLINK` | like LINK, but stronger |
| `IOSQE_IO_LINK` | links next sqe |
| `SPLICE_F_FD_IN_FIXED` | the last bit of `__u32` |
| `SYS_io_uring_setup` | The three io_uring system calls. |

## Procedures

| Name | Summary |
| --- | --- |
| `cq_advance` | Consumes `count` completions at once (each CQE32 counts as one). |
| `cq_ready` | Completions ready to be consumed. |
| `cqe_buffer_id` | The buffer id of a completion that used a provided buffer (IORING_CQE_F_BUFFER). |
| `cqe_seen` | Marks `cqe`, the one peek_cqe or wait_cqe returned, as consumed, handing its slot back to the kernel. |
| `get_sqe` | The next free submission entry, zeroed, or null when the submission queue is full (submit, then ask again). |
| `io_uring_enter` | Submits `to_submit` entries and/or waits for `min_complete` completions, depending on `flags` (IORING_ENTER_*). |
| `io_uring_register` | Registers resources with the ring (IORING_REGISTER_*, see io_uring_register_op). |
| `io_uring_setup` | Creates a ring of at least `entries` submission entries. |
| `peek_cqe` | The oldest unconsumed completion in `cqe`, without waiting: returns 0, or -EAGAIN when there is none. |
| `prep_nop` | Makes `sqe` an operation that does nothing and completes with result 0; for waking a waiter or testing the ring. |
| `prep_rw` | Sets the fields most operations share: read, write, accept, send, recv... |
| `probe_ops` | Asks the kernel which operations it supports (IORING_REGISTER_PROBE, Linux 5.6). |
| `publish_sqes` | Publishes the entries handed out so far, so the kernel can see them, and returns how many it has not yet taken. |
| `ring_deinit` | Unmaps the ring and closes its descriptor. |
| `ring_init` | Creates a ring of at least `entries` submission entries (a power of two, the kernel rounds up) and maps it. |
| `ring_init_params` | ring_init with every parameter: `params` goes in (flags, cq_entries with IORING_SETUP_CQSIZE, the SQPOLL thread's CPU and idle time, wq_fd with ATTACH_WQ) and comes back as the kernel filled it in. |
| `sq_pending` | Entries handed out by get_sqe and not yet submitted. |
| `sqe_command` | The 80 bytes of command data of a 128-byte entry (IORING_SETUP_SQE128), at offset 48. |
| `submit` | Publishes the pending entries and tells the kernel about them. |
| `submit_and_wait` | submit, then sleeps until at least `wait_for` completions are ready. |
| `supports` | Whether the kernel that filled `probe` (see `probe_ops`) supports `opcode`. |
| `wait_cqe` | Waits until a completion is ready and returns it in `cqe` (see peek_cqe). |
| `wait_cqe_timeout` | wait_cqe with a limit: returns -ETIME when no completion arrived within `nanoseconds`. |

The docs site also lists 111 declarations that have no description.

---

Generated from [`stdlib/Extensions/Io_Uring/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Io_Uring/module.jai) and its doc comments.
