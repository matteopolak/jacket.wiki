# Extensions/Testing

> **API reference:** [Extensions/Testing on the docs site](https://jacket.matteopolak.com/api/Extensions/Testing) has every declaration with its signature, examples and source link.

A test framework. A test is a procedure with a `@test` note, found at compile time and run by
`jacket test`. The `expect*` checks report a failure and let the test go on; the `require*`
ones report it and return from the test. `assert_that` checks a value against a matcher,
`@cases` and `@property` run a test over a list or over generated inputs, and
`expect_snapshot` compares output with a stored file.

```jai,no_run
#import "Extensions/Testing";

parses_numbers :: (t: *Test) {
    value, ok := string_to_int("42");
    require(ok);
    expect_equal(value, 42);
} @test
```

A test runs with a context allocator that fails it on a leak or a bad free, and with temporary
storage reset first.

## Import

```jai
#import "Extensions/Testing";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `TESTING` | `false` | True when `jacket test` or `jacket bench` compiles the program, false in every other build. Use it to add checks or helpers that only tests need: `#if TESTING { ... }` is not compiled in a normal build, and the editor shows the arm as inactive, not as dead code. ```jai,no_run #import "Basic"; #import "Extensions/Testing"; #if TESTING { assert_invariants :: (items: [] int) { for items assert(it >= 0); } } push :: (items: *[..] int, value: int) { array_add(items, value); #if TESTING assert_invariants(items.*); } ``` `jacket test` sets it where it imports this module, through the module's program parameters (`#import "Extensions/Testing"()(TESTING = true)`), so a program that sets it itself gets the same. |

## Types

| Name | Summary |
| --- | --- |
| `Bench` | The benchmark that is running (`bench.jai`). |
| `Bench_Case` | One `@bench` the Discovery plugin found. |
| `Bench_Settings` | Settings of a run from the command line (`--samples`, `--warmup`, `--measure-ms`); 0 keeps what the bench or the defaults say. |
| `Custom_Generator` | A generator the property uses for every argument (or part of one) of the type it returns, in place of the built-in one. |
| `Matcher` | What a value should be. |
| `Matcher_Kind` | What a `Matcher` checks. |
| `Rng` | A source of pseudo-random numbers (splitmix64). |
| `Tally` | Counts kept by `tally_proc`: the blocks not freed yet, every block allocated, and the largest size asked for. |
| `Test` | The test that is running. |
| `Test_Case` | One entry of the table `run_tests` takes: a test's name, procedure, source location and flags. |
| `Test_Flags` | How a test is run. |

## Constants

| Name | Summary |
| --- | --- |
| `DEFAULT_TRIALS` | How many random cases a property is tried with when the caller gives no count. |

## Procedures

| Name | Summary |
| --- | --- |
| `all_of` | Every matcher holds. |
| `all_values` | Every member of the enum `T`, in declaration order, as a list for `@cases`: |
| `any_of` | At least one matcher holds. |
| `assert_that` | Checks `value` against `matcher`; a failure is reported at the caller's line. |
| `assume` | Checks the arguments of a property: skips the trial, without failing it, when `condition` does not hold. |
| `at_compile_time` | Whether the test that is running is a `@compile_time` one, run by the compiler now. |
| `at_least` | The value is at least `limit`. |
| `at_most` | The value is at most `limit`. |
| `between` | `low <= value <= high`. |
| `black_box` | Returns `value` and hides it from the optimizer: the compiler cannot know the result, and cannot drop the work that made it, so wrap what a bench computes and the inputs it must not see through. |
| `case_names` | The names `run_cases` gives the subtests of `cases`: the entry's values, without `/`, shortened, repeats numbered. |
| `cleanup` | Calls `callback(data)` when the test ends, after its body; the last registered runs first. |
| `contains` | A string holds `part` as a substring; an array holds `part` as an element. |
| `count_instructions` | Asks for the instructions the work retires, besides the allocations, in the report. |
| `each` | An array whose every element `matcher` holds for (an empty array qualifies). |
| `ends_with` | A string ends with `suffix`; an array ends with the elements of the array `suffix`. |
| `expect` | Checks `condition`, reports a failure at the caller's line and returns whether it held. |
| `expect_equal` | `got` and `want` are compared by value: numbers of any width, strings, enums, arrays element by element (fixed, view and resizable alike) and structs member by member. |
| `expect_near` | `\|got - want\| <= tolerance`. |
| `expect_not_null` | Checks that `pointer` is not null. |
| `expect_null` | Checks that `pointer` is null. |
| `expect_snapshot` | Compares the printed form of `value` with its stored snapshot. |
| `explain` | The message `assert_that` would report, or an empty string when `value` matches. |
| `fail` | Marks the test as failed and lets it go on. |
| `for_expansion` | Runs the body once per iteration the runner asks for, with `it` and `it_index` counting from 0. |
| `generator` | Wraps `make` as a `Custom_Generator` for `run_property`. |
| `greater_than` | The value is greater than `limit`. |
| `has_item` | An array with an element `matcher` holds for. |
| `has_length` | A string with `count` bytes or an array with `count` elements. |
| `is` | Equal by value, as `expect_equal` compares; strings, arrays and structs fail with its diff. |
| `is_empty` | A string or array with nothing in it. |
| `is_false` | A bool that is false. |
| `is_null` | A pointer that is null. |
| `is_true` | A bool that is true. |
| `iteration_count` | How many iterations of the work this run asks for, for a bench that hands them to other threads instead of looping over them with `for b`. |
| `less_than` | The value is less than `limit`. |
| `log` | Prints a line to the test's output, which `jacket test` shows when the test fails. |
| `near` | `\|value - want\| <= tolerance`. |
| `not` | Holds when `matcher` does not. |
| `not_null` | A pointer that is not null. |
| `of_type` | The value's type is `T` exactly; for an `Any`, the type of what it holds. |
| `pause_timer` | Stops the clock and the allocation count until `resume_timer`, for setup or teardown that each iteration needs but that is not the work to measure. |
| `require` | The `require` forms check the same way and, when the check fails, return from the procedure they are written in (which must return nothing). |
| `require_equal` | `expect_equal`, then returns from the calling procedure on a failure. |
| `require_near` | `expect_near`, then returns from the calling procedure on a failure. |
| `require_not_null` | `expect_not_null`, then returns from the calling procedure on a failure. |
| `require_that` | `assert_that`, then returns from the procedure it is written in (which must return nothing) when the check fails. |
| `resume_timer` | Starts the clock and the allocation count again after `pause_timer`. |
| `rng_below` | A number from 0 to `count - 1`; 0 when `count` is 0. |
| `rng_chance` | True once in `one_in` calls on average. |
| `rng_range` | A number from `low` to `high`, both included. |
| `rng_seeded` | A generator started from `seed`. |
| `rng_u64` | The next 64 random bits. |
| `rng_unit` | A number from 0 up to, not including, 1. |
| `run` | Runs `body` as the subtest `name`, reported and filtered as `test/name`. |
| `run_cases` | Runs `body` once per entry of `cases`, each as the subtest `test/<values>`; returns whether every case passed. |
| `run_example` | Runs `body` as a test that prints nothing of its own: a failed check prints its message, and the program exits with status 1. |
| `run_property` | What a `@property` test runs: `body` on `count` generated inputs. |
| `run_tests` | Runs `cases` without benchmarks. |
| `sampled_cut` | Whether a sweep over the prefixes of a `count`-byte input tries the prefix of `length` bytes (0 to `count - 1`). |
| `set_bytes` | Each iteration handles `count` bytes, so the report shows a rate in bytes per second. |
| `set_items` | Each iteration handles `count` items (requests, elements), shown as items per second. |
| `skip` | Ends the test as skipped, from the procedure it is written in. |
| `snapshot_text` | `value` as the text a snapshot of it holds. |
| `start_timer` | Starts the clock and the allocation count: `for b` does it at its first iteration. |
| `starts_with` | A string begins with `prefix`; an array begins with the elements of the array `prefix`. |
| `stop_timer` | Stops the clock and the allocation count, and records the time the bench took. |
| `tally_proc` | An allocator procedure that counts into the `Tally` given as its data. |
| `temp_dir` | A directory for this test's files. |

The docs site also lists 3 declarations that have no description.

---

Generated from [`stdlib/Extensions/Testing/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Testing/module.jai) and its doc comments.
