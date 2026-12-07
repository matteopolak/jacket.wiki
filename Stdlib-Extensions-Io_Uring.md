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
    tools/generators/gen_io_uring.py with the kernel's names and layout (the `io_uring_sqe`, `io_uring_cqe`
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
| `__kernel_timespec` | The kernel's `struct __kernel_timespec`, from linux/time_types.h. |
| `io_cqring_offsets` | The kernel's `struct io_cqring_offsets`. |
| `io_sqring_offsets` | The kernel's `struct io_sqring_offsets`. |
| `io_timespec` | The kernel's `struct io_timespec`. |
| `io_uring_attr_pi` | The kernel's `struct io_uring_attr_pi`. |
| `io_uring_buf` | The kernel's `struct io_uring_buf`. |
| `io_uring_buf_reg` | The kernel's `struct io_uring_buf_reg`. |
| `io_uring_buf_ring` | The kernel's `struct io_uring_buf_ring`. |
| `io_uring_buf_status` | The kernel's `struct io_uring_buf_status`. |
| `io_uring_clock_register` | The kernel's `struct io_uring_clock_register`. |
| `io_uring_clone_buffers` | The kernel's `struct io_uring_clone_buffers`. |
| `io_uring_cqe` | The kernel's `struct io_uring_cqe`. |
| `io_uring_cqe32` | A 32-byte completion, as a ring created with IORING_SETUP_CQE32 delivers. |
| `io_uring_file_index_range` | The kernel's `struct io_uring_file_index_range`. |
| `io_uring_files_update` | The kernel's `struct io_uring_files_update`. |
| `io_uring_getevents_arg` | The kernel's `struct io_uring_getevents_arg`. |
| `io_uring_mem_region_reg` | The kernel's `struct io_uring_mem_region_reg`. |
| `io_uring_msg_ring_flags` | The kernel's `enum io_uring_msg_ring_flags`. |
| `io_uring_napi` | The kernel's `struct io_uring_napi`. |
| `io_uring_napi_op` | The kernel's `enum io_uring_napi_op`. |
| `io_uring_napi_tracking_strategy` | The kernel's `enum io_uring_napi_tracking_strategy`. |
| `io_uring_op` | The kernel's `enum io_uring_op`. |
| `io_uring_params` | The kernel's `struct io_uring_params`. |
| `io_uring_probe` | The kernel's `struct io_uring_probe`. |
| `io_uring_probe_op` | The kernel's `struct io_uring_probe_op`. |
| `io_uring_recvmsg_out` | The kernel's `struct io_uring_recvmsg_out`. |
| `io_uring_reg_wait` | The kernel's `struct io_uring_reg_wait`. |
| `io_uring_region_desc` | The kernel's `struct io_uring_region_desc`. |
| `io_uring_register_op` | The kernel's `enum io_uring_register_op`. |
| `io_uring_register_pbuf_ring_flags` | The kernel's `enum io_uring_register_pbuf_ring_flags`. |
| `io_uring_register_restriction_op` | The kernel's `enum io_uring_register_restriction_op`. |
| `io_uring_restriction` | The kernel's `struct io_uring_restriction`. |
| `io_uring_rsrc_register` | The kernel's `struct io_uring_rsrc_register`. |
| `io_uring_rsrc_update` | The kernel's `struct io_uring_rsrc_update`. |
| `io_uring_rsrc_update2` | The kernel's `struct io_uring_rsrc_update2`. |
| `io_uring_socket_op` | The kernel's `enum io_uring_socket_op`. |
| `io_uring_sqe` | The kernel's `struct io_uring_sqe`. |
| `io_uring_sqe128` | A 128-byte submission entry, as a ring created with IORING_SETUP_SQE128 hands out. |
| `io_uring_sqe_flags_bit` | The kernel's `enum io_uring_sqe_flags_bit`. |
| `io_uring_sync_cancel_reg` | The kernel's `struct io_uring_sync_cancel_reg`. |
| `io_uring_task_restriction` | The kernel's `struct io_uring_task_restriction`. |
| `io_uring_zcrx_area_flags` | The kernel's `enum io_uring_zcrx_area_flags`. |
| `io_uring_zcrx_area_reg` | The kernel's `struct io_uring_zcrx_area_reg`. |
| `io_uring_zcrx_cqe` | The kernel's `struct io_uring_zcrx_cqe`. |
| `io_uring_zcrx_ifq_reg` | The kernel's `struct io_uring_zcrx_ifq_reg`. |
| `io_uring_zcrx_offsets` | The kernel's `struct io_uring_zcrx_offsets`. |
| `io_uring_zcrx_rqe` | The kernel's `struct io_uring_zcrx_rqe`. |
| `io_wq_type` | The kernel's `enum io_wq_type`. |
| `Probe` | Which opcodes the running kernel supports. |
| `Ring` | One io_uring instance: its file descriptor and the two queues mapped from the kernel. |
| `zcrx_ctrl` | The kernel's `struct zcrx_ctrl`. |
| `zcrx_ctrl_export` | The kernel's `struct zcrx_ctrl_export`. |
| `zcrx_ctrl_flush_rq` | The kernel's `struct zcrx_ctrl_flush_rq`. |
| `zcrx_ctrl_op` | The kernel's `enum zcrx_ctrl_op`. |
| `zcrx_features` | The kernel's `enum zcrx_features`. |
| `zcrx_reg_flags` | The kernel's `enum zcrx_reg_flags`. |

## Constants

| Name | Summary |
| --- | --- |
| `ERR_PERM` | errno values this module returns or tests for. |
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

The docs site also lists 139 declarations that have no description.

---

Generated from [`stdlib/Extensions/Io_Uring/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Io_Uring/module.jai) and its doc comments. Fix the source, not this page.
