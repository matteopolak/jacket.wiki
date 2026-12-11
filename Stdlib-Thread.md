# Thread

> **API reference:** [Thread on the docs site](https://jacket.matteopolak.com/api/Thread) has every declaration with its signature, examples and source link.

Threads and what they need to cooperate: `Thread` to run a procedure on its own thread, `Mutex`, `Condition_Variable`
and `Semaphore` to coordinate, and `Thread_Group` for a pool of workers.

Not available on wasm: it has no operating-system threads.

```jai
Shared :: struct {
    mutex: Mutex;
    total: int;
}

add_many :: (thread: *Thread) -> s64 {
    shared := cast(*Shared) thread.data;
    for 1..1000 {
        lock(*shared.mutex);
        shared.total += 1;
        unlock(*shared.mutex);
    }
    return 0;
}

shared: Shared;
init(*shared.mutex);
threads: [4] Thread;
for *thread: threads {
    assert(thread_init(thread, add_many));
    thread.data = *shared;
    thread_start(thread);
}
for *thread: threads {
    assert(thread_is_done(thread, -1));
    thread_deinit(thread);
}
assert(shared.total == 4000);
destroy(*shared.mutex);
```

## Import

```jai
#import "Thread";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `LOAD_THREAD_GROUP` | `true` | Includes `Thread_Group`. |
| `CACHE_LINE_SIZE` | `64` | The cache line size in bytes, which pads the records of workers. |
| `DO_RACE_DETECTOR` | `false` | Reserved for a race detector; it must stay `false`. |
| `SET_THREAD_NAMES` | `true` | Gives each thread's name to the operating system. |

## Types

| Name | Summary |
| --- | --- |
| `Condition_Variable` | Lets a thread sleep until another thread says the shared state changed. |
| `Mutex` | A lock that lets one thread at a time into a piece of code. |
| `Mutex_Order` | A rank for a mutex, kept in debug builds. |
| `Mutex_Tracking` | The current mutex order of a thread in debug builds: the order, name and lock of the mutex that set it, and where. |
| `Per_OS_Condition_Variable_Type` | The system condition variable inside a `Condition_Variable`. |
| `Per_OS_Critical_Section_Type` | The system lock inside a `Mutex`. |
| `Semaphore` | A counter threads can wait on. |
| `Thread` | An operating-system thread. |
| `Thread_Continue_Status` | What a `Thread_Group` procedure returns after one piece of work: `.CONTINUE` for more, `.STOP` to end that worker. |
| `Thread_Group` | A pool of worker threads that run one procedure over pieces of work. |
| `Thread_Group_Proc` | The procedure a thread group runs for each piece of work. |
| `Thread_Index` | The number of a thread, as in `context.thread_index`. |
| `Thread_Os_Specific` | The system handle and id behind a `Thread`. |
| `Thread_Proc` | The procedure a thread runs. |
| `Wait_For_Result` | What `wait_for` returns: `.SUCCESS` when it took a count, `.TIMEOUT` when the time ran out and `.ERROR` when the wait failed. |

## Constants

| Name | Summary |
| --- | --- |
| `POSIX_THREADS` | Whether threads are POSIX threads on this system. |
| `Work_Entry` | One queued piece of work in a `Work_List`. |
| `Work_List` | A `Thread_Group`'s queue of work. |

## Procedures

| Name | Summary |
| --- | --- |
| `add_work` | Queues `work` for one of the group's workers; `group_proc` receives the same pointer. |
| `atomic_read` | Atomically reads `pointer.*`. |
| `atomic_swap` | Thread code shares data through atomics, so `Thread` also makes `atomic_swap` and `atomic_read` visible. |
| `cvariable_wait` | Waits on a raw operating-system condition variable, giving up after `wait_time_ms` (never, when negative). |
| `destroy` | Releases the resources of a mutex. |
| `get_completed_work` | The pointers of the work finished since the last call, in temporary storage. |
| `init` | Sets up a mutex. |
| `lock` | Takes the mutex, waiting until no other thread holds it. |
| `shutdown` | Stops the workers after they finish what is queued and frees the group. |
| `signal` | Adds one count to the semaphore, waking a thread blocked in `wait_for`. |
| `start` | Starts the workers of `group`. |
| `thread_deinit` | Cleans up after a thread that has finished. |
| `thread_init` | Prepares `thread` to run `proc`. |
| `thread_is_done` | Whether `thread` has finished. |
| `thread_start` | Lets a thread set up with `thread_init` begin running its procedure. |
| `unlock` | Gives the mutex back. |
| `wait` | Waits on `c` until another thread calls `wake` or `wake_all`. |
| `wait_for` | Takes one count from the semaphore, waiting for `signal` if there is none. |
| `wake` | Wakes one thread waiting on `c`, if any. |
| `wake_all` | Wakes every thread waiting on `c`. |

---

Generated from [`stdlib/Thread/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Thread/module.jai) and its doc comments.
