# Extensions/Time

> **API reference:** [Extensions/Time on the docs site](https://jacket.matteopolak.com/api/Extensions/Time) has every declaration with its signature, examples and source link.

Exact instants, civil values, explicit zones and calendar-aware spans.

Types never mix by accident: a `Timestamp` is an exact instant, a `Date_Time` is a wall-clock
reading with no zone, and a `Zoned_Date_Time` is an instant read in an explicit `Time_Zone`. Every
fallible procedure returns a `Time_Error`; `error.kind == .NONE` means success.

A zone from `time_zone_get`, `time_zone_system`, `time_zone_from_tzif` or
`time_zone_from_posix` holds shared rules: release it with `time_zone_free`, and keep a copy
past that with `time_zone_retain`. UTC and fixed-offset zones allocate nothing. A
`Zoned_Date_Time` borrows its zone. Parsers check their input against `Time_Options` before
allocating.

Civil values and calendar arithmetic:

```jai
day, error := date(2024, 1, 31);
assert(error.kind == .NONE);
next_month, _ := add(day, Span.{ months = 1 });
assert(next_month.month == 2 && next_month.day == 29); // clamped to the month's end
assert(weekday(next_month) == .THURSDAY);
```

Instants, zones and daylight-saving gaps:

```jai
zone, error := time_zone_from_posix("EST5EDT,M3.2.0,M11.1.0");
assert(error.kind == .NONE);
defer time_zone_free(*zone);

// 02:30 does not exist on 2024-03-10; the default policy moves it forward.
wall := Date_Time.{ .{ 2024, 3, 10 }, .{ 2, 30, 0, 0 } };
z, _ := to_zoned_date_time(wall, zone);
assert(z.offset.seconds == -14400);
_, rejected := to_zoned_date_time(wall, zone, .REJECT);
assert(rejected.kind == .GAP);
```

Text:

```jai
instant, _ := parse(Timestamp, "2024-03-10T07:30:00Z");
builder: String_Builder;
defer free_buffers(*builder);
format(*builder, instant, "%d %b %Y");
text := builder_to_string(*builder);
defer free(text);
assert(text == "10 Mar 2024");
```

Credits: the types, names and behaviour follow the jiff crate by Andrew Gallant and its
contributors (Unlicense OR MIT, https://github.com/BurntSushi/jiff). The license texts, taken from
jiff commit cc6b064d0e412a4553030d4ac324d392e1f3b283, are `LICENSE-jiff-MIT` and
`LICENSE-jiff-UNLICENSE` in this folder. A few tests adapt examples from jiff's documentation.

## Import

```jai
#import "Extensions/Time";
```

## Types

| Name | Summary |
| --- | --- |
| `Date` | A Gregorian date in years -9999..9999; construct with `date(2024, 3, 10)`. |
| `Date_Time` | A wall-clock value, not an instant. |
| `Disambiguation` | Resolves skipped/repeated civil times; e.g. `.REJECT` fails for either ambiguity. |
| `Offset` | Seconds east of UTC, within +/-25:59:59. |
| `Overflow` | Month-end handling; e.g. January 31 plus one month constrains to February's last day. |
| `Rounding` | Temporal rounding modes; e.g. `.HALF_EVEN` sends equal ties to an even multiple. |
| `Signed_Duration` | Exact elapsed time, with the same remainder invariant as Timestamp. |
| `Span` | Separate calendar and clock units, all zero or sharing one sign. |
| `Time_Error` | Static message and zero-based parse byte offset (-1 for other errors). |
| `Time_Error_Kind` | Failure classification; e.g. `error.kind == .NONE` means success. |
| `Time_Of_Day` | A clock reading without a zone. |
| `Time_Options` | Bounds on text, TZif data and rule counts. |
| `Time_Transition` | One offset change. |
| `Time_Transitions` | A constant-space cursor borrowing a zone. |
| `Time_Zone` | An immutable zone handle. |
| `Time_Zone_Kind` | The representation of a zone. |
| `Timestamp` | Unix seconds and a signed subsecond remainder. |
| `Unit` | Units ordered from finest to coarsest. |
| `Weekday` | ISO weekday numbering; e.g. `weekday(value)` returns MONDAY for 2024-03-11. |
| `Zoned_Date_Time` | An instant and a borrowed zone, with its resolved offset. |

## Procedures

| Name | Summary |
| --- | --- |
| `abbreviation_at` | Returns a zone-borrowed abbreviation for formatting and conformance. |
| `add` | Applies years/months with month-end policy, then weeks/days; clock units fail. |
| `compare` | Orders values (-1/0/1); Zoned_Date_Time and Timestamp use only the instant. |
| `date` | Validates Gregorian components without clamping. |
| `date_from_iso_week` | Validates and converts an ISO week date. |
| `date_time` | Combines validated civil components. |
| `date_time_from_calendar` | Validates Basic's zero-based components; ignores zone and derived weekday metadata. |
| `date_time_to_calendar` | Converts a civil reading as UTC-tagged fields; rejects submillisecond precision. |
| `day_of_year` | Returns the ordinal day, starting at one. |
| `days_in_month` | Returns the Gregorian month length after validating year and month. |
| `duration_between` | Returns exact b minus a without calendar interpretation. |
| `duration_from_apollo` | Treats Apollo as a duration (no epoch); subnanosecond input fails. |
| `duration_from_span` | Converts clock units only; years, months, weeks and days are errors. |
| `duration_to_apollo` | Converts an exact duration without adding an epoch. |
| `equal` | Tests value equality consistent with compare and hash; Zoned_Date_Time ignores its zone. |
| `first_of_month` | Returns the first day of the validated date's month. |
| `first_of_year` | Returns 1 January of the validated date's year. |
| `format` | Uses `String_Builder` from `Basic`. |
| `hash` | Hashes semantic fields, never padding or rule pointers; equal values have equal hashes. |
| `hours_in_day` | Returns exact elapsed hours between consecutive local day starts. |
| `is_leap_year` | Tests the Gregorian leap rule within the supported year range. |
| `iso_week` | Returns ISO week-year and week number; week one contains January 4. |
| `last_of_month` | Returns the last day of the validated date's month. |
| `last_of_year` | Returns 31 December of the validated date's year. |
| `next` | Advances a transition cursor; false with no error means the range is exhausted. |
| `nth_weekday_of_month` | Finds occurrence 1..5 or -1..-5 from the end; missing occurrences fail. |
| `offset` | Validates seconds east of UTC, including historical second offsets. |
| `offset_at` | Resolves the offset at an exact instant, using footer rules beyond stored transitions. |
| `parse` | Reads the type's ISO text; Zoned_Date_Time rejects conflicting offsets and accepts bare zone annotations. |
| `parse_format` | Reads the documented English directives; missing or conflicting required fields fail. |
| `signed_duration` | Normalizes signed seconds and nanoseconds, checking representability. |
| `since` | Measures a minus b; validates units, positive increments and range. |
| `span_abs` | Returns a nonnegative span; span_check rejects signed minima. |
| `span_balance` | Balances to largest; calendar conversions require a relative value. |
| `span_check` | Validates the single-sign invariant without balancing units. |
| `span_compare` | Returns -1/0/1 by elapsed length; calendar units require a shared relative value. |
| `span_negate` | Reverses every field of a validated span. |
| `span_round` | Rounds to a positive increment, then balances; calendar rounding needs a relative value. |
| `span_to_duration` | Converts clock units to elapsed time; calendar units require a relative value. |
| `span_total` | Returns a possibly fractional total; zoned days follow actual day lengths. |
| `start_of_day` | Finds the first valid instant of the local date, including days starting after midnight. |
| `time_json_decode` | Uses [Json_Reader](https://github.com/matteopolak/jacket/blob/main/docs/extensions/json.md). |
| `time_json_encode` | Uses [Json_Writer](https://github.com/matteopolak/jacket/blob/main/docs/extensions/json.md). |
| `time_of_day` | Validates a clock reading; leap seconds are rejected. |
| `time_zone_fixed` | Validates and constructs an allocation-free fixed-offset zone. |
| `time_zone_free` | Releases one owned reference and resets the handle to UTC; borrowed copies become invalid. |
| `time_zone_from_posix` | Parses POSIX TZ rules including M/J/Julian forms and extended transition times. |
| `time_zone_from_tzif` | Copies validated TZif v1-v4 rules and POSIX footer within bounded storage. |
| `time_zone_get` | Loads and caches a safe IANA name; directory overrides TZDIR for deterministic fixtures. |
| `time_zone_retain` | Acquires an independent owner; UTC and fixed zones need no reference count. |
| `time_zone_system` | Uses TZ, otherwise /etc/localtime; Windows without TZ returns UNSUPPORTED. |
| `time_zone_utc` | Returns the allocation-free UTC zone. |
| `timestamp_from_apollo` | Converts the Apollo epoch, rejecting subnanosecond precision instead of discarding it. |
| `timestamp_from_micros` | Converts signed Unix microseconds, checking the UTC year range. |
| `timestamp_from_millis` | Converts signed Unix milliseconds, checking the UTC year range. |
| `timestamp_from_nanos` | Converts signed Unix nanoseconds, checking the UTC year range. |
| `timestamp_from_seconds` | Converts signed Unix seconds, checking the UTC year range. |
| `timestamp_now` | Reads Basic.current_time_consensus and converts its Apollo epoch; no new clock path. |
| `timestamp_to_apollo` | Converts a validated instant to Basic's femtosecond Apollo representation. |
| `to_civil` | Converts an instant in an explicit zone, rejecting civil range overflow. |
| `to_timestamp` | Resolves gaps/folds using the requested policy and checks UTC range. |
| `to_zoned_date_time` | Resolves civil time and borrows the explicit zone. |
| `transitions` | Starts a borrowed cursor strictly after instant (strictly before when reverse). |
| `until` | Measures b minus a; validates units, positive increments and range. |
| `weekday` | Returns the ISO weekday after validating the date. |
| `with_zone` | Keeps the instant while borrowing a different zone and resolving its offset. |
| `zoned_date_time` | Resolves an instant and borrows its zone; the zone owner must outlive the result. |
| `zoned_date_time_now` | Reads the existing Basic consensus clock in an explicit borrowed zone. |

---

Generated from [`stdlib/Extensions/Time/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Time/module.jai) and its doc comments. Fix the source, not this page.
