# Extensions/Postgres

> **API reference:** [Extensions/Postgres on the docs site](https://jacket.matteopolak.com/api/Extensions/Postgres) has every declaration with its signature, examples and source link.

A PostgreSQL client over Io fibers.

```jai,no_run,skip_on(wasm)
Io :: #import "Extensions/Io";
Pg :: #import "Extensions/Postgres";

main :: () {
    Io.io_run(() {
        config, error := Pg.parse_url("postgres://app@localhost/app_dev");
        db:, error = Pg.connect(config);
        if error.kind != .NONE {
            print("%\n", Pg.error_text(error));
            return;
        }
        defer Pg.close(db);

        result:, error = Pg.query_dynamic(db, "SELECT id, name FROM users WHERE id > $1", 10);
        defer Pg.free_result(*result);
        for row: 0..result.row_count - 1 {
            id := Pg.get(*result, row, 0, s64);
            name := Pg.get(*result, row, 1, string);
        }
    });
}
```

Every call that talks to the server runs on a fiber inside `Io.io_run` and blocks only that
fiber. `Io.with_deadline` bounds any of them.

Set the module parameters when importing:

```jai,skip_on(wasm)
Pg :: #import "Extensions/Postgres"(MIGRATIONS = "sql/migrations", SCHEMA = "sql/schema.jai", QUERY_CACHE = "sql/cache", MIN_SERVER_VERSION = 15);
```

## Import

```jai
#import "Extensions/Postgres";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `TLS` | `true` | Connects over TLS, which needs Extensions/Tls (mbedTLS). Set `false` to leave it out of programs that only use Unix sockets or cleartext TCP. |
| `MIGRATIONS` | `"db/migrations"` | The migrations folder, relative to the project root. |
| `SCHEMA` | `"db/schema.jai"` | The schema file, relative to the project root. |
| `QUERY_CACHE` | `"db/queries"` | The folder of the typed-query cache, relative to the project root. |
| `MIN_SERVER_VERSION` | `0` | The oldest server major version accepted; an older server fails every describe. |

## Types

| Name | Summary |
| --- | --- |
| `Auth_Method` | Authentication methods a server can ask for; a set of them is what `require_auth` allows. |
| `Catalog` | The enums, tables, views and foreign keys of a schema, read for generating `db/schema.jai`. |
| `Catalog_Column` | One column of a table or view in the schema catalog. |
| `Catalog_Enum` | A Postgres enum. |
| `Catalog_Foreign_Key` | One foreign key: the referencing columns and the columns they point at. |
| `Catalog_Relation` | A table, view, materialized view or foreign table. |
| `Column` | One result column: its name and the type the server gave it. |
| `Config` | Everything `connect` needs: servers, login, TLS and session settings. |
| `Connection` | An open session. |
| `Conninfo` | The options a connection string set. |
| `Copy_Info` | The shape of a COPY the server has started. |
| `Date` | `date`: days since 2000-01-01. |
| `Describe_Request` | One request to the describe service, decoded from its JSON. |
| `Error_Kind` | What sort of failure a `Pg_Error` is. |
| `Format` | How a value travels on the wire: server text, or its binary form. |
| `Host_Port` | One server of a multi-host connection string. |
| `Interval` | `interval`: months, days and microseconds are kept apart, as Postgres keeps them, because a month has no fixed number of days and a day has no fixed number of microseconds across a daylight-saving... |
| `Json_Column` | One line of the hand-written `db/json_columns.jai`: |
| `Json_Duplicate_Keys` | What decoding does when a JSON object repeats a key. |
| `Json_Options` | How `json` and `jsonb` columns decode into structs. |
| `Json_Raw` | A `json` or `jsonb` document, undecoded: its text, which points into the result like any string. |
| `Listener` | A dedicated, self-healing LISTEN on a pool's database. |
| `Local_Timestamp` | `timestamp` (without time zone): a wall-clock reading, in microseconds since 2000-01-01 00:00:00. |
| `Migrate_Options` | Relaxes the checks `migrate` makes before applying anything. |
| `Migration` | One migration file, embedded at compile time by `load_migrations`. |
| `Migration_Failure` | Where a migration stopped, for tools that point at the file. |
| `Names` | The Jai type names `assign_names` chose for a catalog's enums and relations. |
| `Notification` | A message from `NOTIFY` on a channel the connection LISTENs to. |
| `Numeric` | `numeric`: an exact decimal, as its text: "-12.3400", "0", "NaN", "Infinity", "-Infinity". |
| `Oid` | The type OIDs this client knows by number. |
| `Parameter` | A name and value, as the server reports run-time settings. |
| `Pg_Error` | What a call returns. |
| `Pipeline` | The pipeline of a connection (`pipeline_enter`). |
| `Pipeline_Kind` | What a pipeline reported next. |
| `Pipeline_Result` | What one queued statement or sync point turned into. |
| `Pipeline_Step` | The kind of request queued in a pipeline. |
| `Plan` | How the server plans a typed query (`plan = ` on `query`, `execute`, ...). |
| `Pool` | Belongs to one scheduler: create it, and use it, on the fibers of one `io_run` (with `io_run_threads`, one pool per thread). |
| `Pool_Config` | Sizing and recycling rules for a `Pool`. |
| `Result` | The rows of one statement. |
| `Rewrite` | A typed query's SQL with `%` holes rewritten to `$n`, and where each edit is. |
| `Schema_Databases` | What the describe service remembers about schema databases between requests. |
| `Script_Hooks` | What `run_script` does with each statement's outcome. |
| `Sqlstate` | The five-character SQLSTATE, packed into a number so that it compares and switches like an enum: `if error.code == .UNIQUE_VIOLATION`. |
| `Startup_Parameter` | One run-time setting sent in the startup message (`work_mem`, `search_path`, ...). |
| `Statement_Info` | What the server makes of a statement without running it: the types it infers for `$1`, `$2`, ... and the columns it would return (none for a statement that returns no rows). |
| `Target_Session_Attrs` | Which of several servers `connect` accepts, as libpq's `target_session_attrs`. |
| `Time` | `time` (without time zone): microseconds since midnight. |
| `Timestamp` | `timestamptz`: an instant, in microseconds since 2000-01-01 00:00:00 UTC (Postgres' own epoch). |
| `Transaction_Status` | Where the session is in a transaction, as the server last reported it. |
| `Uuid` | `uuid`: the 16 bytes in network order. |

## Constants

| Name | Summary |
| --- | --- |
| `CONNINFO_KEYWORDS` | Every keyword libpq accepts, in the order it lists them. |
| `DATE_INFINITY` | `infinity` of a `Date`. |
| `DATE_MINUS_INFINITY` | `-infinity` of a `Date`. |
| `ENTRY_FORMAT` | The version of what an entry holds and how its statement is rewritten. |
| `MICROSECONDS_PER_DAY` | The number of microseconds in a day. |
| `MIGRATIONS_TABLE` | The name of the table that records which migrations ran. |
| `NULL` | The SQL null value, for any nullable parameter. |
| `TIMESTAMP_INFINITY` | `infinity` of a `Timestamp` or `Local_Timestamp`, as the server stores it. |
| `TIMESTAMP_MINUS_INFINITY` | `-infinity` of a `Timestamp` or `Local_Timestamp`. |

## Procedures

| Name | Summary |
| --- | --- |
| `acquire` | A connection for this fiber alone, until `release`. |
| `assign_names` | The Jai names of the catalog's types. |
| `byte_of_character` | The byte offset in `text` of a 1-based character position (what an ErrorResponse's `P` field counts, in characters, not bytes). |
| `cancel_query` | Asks the server to cancel the statement `c` is running, as libpq's PQcancel does. |
| `check_json_columns` | Stops the compile when a `Json_Columns` entry names something that is not a json or jsonb column. |
| `check_schema` | Stops the compile when `file` (the generated schema) was made from other migrations than the ones in the project now. |
| `civil_from_date` | The year, month and day of a date. |
| `close` | Ends the session (Terminate) and frees the connection. |
| `close_listener` | Stops listening: the connection goes back to the pool without its subscriptions, and the listener is freed. |
| `close_pool` | Closes the idle connections and frees the pool once every borrowed one is back. |
| `close_portal` | Drops a portal by name. |
| `close_prepared` | Drops a prepared statement by name. |
| `column_index` | The first column with this name, or -1. |
| `config_from_conninfo` | The `Config` for the options of a connection string, as `parse_conninfo` makes it. |
| `connect` | Opens a connection and authenticates. |
| `conninfo_get` | The value of `keyword` and whether it was set. |
| `conninfo_set` | Sets `keyword` to a copy of `value`, replacing what was there. |
| `copy_in` | Sends `rows` through `sql`, a `copy <table> (<columns>) from stdin (format binary)` statement, and returns how many rows the server stored. |
| `copy_many` | Stores `values` with one binary COPY and returns how many rows the server stored. |
| `copy_out` | Runs a `COPY <table or (query)> TO STDOUT` statement and calls `proc` with each piece of its data, as it arrives, so a table of any size streams through. |
| `count_lines` | How many newlines `text` has. |
| `create_pool` | The config is copied. |
| `database_url` | The compile-time database's URL: JACKET_DATABASE_URL, else DATABASE_URL, from the environment; when it has neither, the same two names in the project's `.env` file. |
| `date_from_civil` | The date of a proleptic Gregorian calendar day. |
| `days` | Spans of time as an `Interval`, for arithmetic on timestamps: `Pg.now() - Pg.days(7)`. |
| `decode_json` | Decodes a document into a `T`. |
| `delete` | Deletes the rows that pass `where` and returns how many there were. |
| `describe_answer` | Describes `request.sql` on `db` and returns the answer as JSON text: {"kind":"ok","entry":{...}} the cache entry (see entry_to_json) {"kind":"sql_error","error":{...}} the server refused the... |
| `describe_failure` | "migration 0007_add_teams.sql failed at line 3: relation ... does not exist". |
| `describe_portal` | Describes a portal (a cursor, say) by name: the columns it returns. |
| `describe_prepared` | Describes a prepared statement by name, without a pipeline (Describe, Sync). |
| `describe_statement` | Parses `sql` as the unnamed prepared statement and describes it (Parse, Describe, Sync). |
| `diff_schema` | Reads the catalog of the migrations' schema database (see schema_databases.jai), compares it with the structs in `schema_file`, and returns the proposed SQL; or what went wrong. |
| `dotenv_value` | The value `key` gets in the text of a `.env` file, and whether it is assigned at all. |
| `each` | A select whose columns come from the loop that reads it: only the fields of `T` the body reads, plus the primary key, are fetched; the other fields of `it` stay zero. |
| `entry_from_json` | Reads an entry back from its JSON. |
| `entry_to_json` | The JSON document of a cache entry. |
| `enum_label` | The label an enum member name stands for: the inverse of `enum_member_name`. |
| `enum_member_name` | How a Postgres enum label is spelled as a Jai enum member, and back. |
| `error_fields` | The fields of the error, never null: `Pg.error_fields(error).constraint`. |
| `error_text` | One line describing the error, in temporary storage. |
| `execute` | Runs a statement and returns the number of rows it affected. |
| `execute_script` | Runs SQL that may hold several statements, without parameters (the simple query protocol), and discards any rows. |
| `fetch_all` | Every row decoded and copied, with the strings, arrays and documents it points to, into one block from `allocator`. |
| `field_type` | The type of a column's field, or a problem: an enum the catalog does not list. |
| `find_project_root` | The folder that holds the project's files: from the file with the query, the nearest folder up the tree with a `jacket.toml` or the first folder of MIGRATIONS (`db`, by default); if there is none... |
| `for_expansion` | Makes `Pg.each` loopable. |
| `free_config` | Frees the strings of a config from `parse_conninfo`, `parse_url` or `copy_config`; does nothing for one the program built. |
| `free_conninfo` | Frees the strings of the options. |
| `free_copy_rows` | Frees the rows of a binary COPY and everything they point to. |
| `free_error` | Frees what the error owns. |
| `free_loaded` | Frees what `load_many` returned. |
| `free_notification` | Frees a notification's strings. |
| `free_pipeline_result` | Frees a result from `pipeline_next_result`. |
| `free_result` | Frees a result and everything decoded from it. |
| `free_rows` | Frees the result data of `rows`. |
| `free_statement_info` | Frees what `describe_statement` returned. |
| `generate_schema` | Reads the catalog of the migrations' schema database (see schema_databases.jai) on the server `config` names, building it first when there is none, and returns the text of `db/schema.jai`; or what... |
| `get` | The value at `row` and `column` as a `T`. |
| `has_key` | `?`: the jsonb document has the top-level key: `Pg.has_key(it.settings, "beta")`. |
| `hours` | An interval of exact hours. |
| `id_hex` | The 16 lower-case hex digits of a statement id. |
| `if_some` | `(value is null or condition)`: an optional filter, `Pg.if_some(team, #code it.team_id == team)` with `team: Nullable(s64)`, where `team` stands for its value inside the condition. |
| `ilike` | `ilike`: case-insensitive `like`. |
| `in` | `= any(values)`: `Pg.in(it.id, ids)`. |
| `insert` | Inserts `value` and returns the row the table now holds (with its defaults and generated columns). |
| `insert_many` | Inserts each value in turn (one statement each), stopping at the first error. |
| `is_conninfo` | Whether `text` is something a program should hand to `parse_conninfo`: a URI or a list with an `=` in it. psql and libpq use this to tell a connection string from a database name. |
| `is_null` | Whether the value is NULL. |
| `json` | `value` as a `json`/`jsonb` parameter. |
| `json_column_type` | The Jai type a json or jsonb column holds, from the `Json_Columns` visible where this is called (a macro, so the generated file sees the user's list), else `Json_Raw`. |
| `json_path` | `@?`: the jsonpath matches: `Pg.json_path(it.settings, "$.tags[*] ? |
| `json_value` | The document as a `Json_Value` tree, which the caller releases with `free_json` (from Extensions/Json); any JSON can be read this way, whatever `T` a column would map it to. |
| `like` | `like`: `Pg.like(it.email, "%@example.com")`. |
| `line_column_of_position` | The line and column of a 1-based character position in `text`, or 0 and 0 for no position. |
| `listen` | LISTEN on a channel. |
| `load_catalog` | Everything the generator needs from a migrated database. |
| `load_many` | Loads a has-many relation for several rows; see `Loaded_Many`. |
| `load_migrations` | The migrations in `folder`, sorted by version, for embedding: `#run load_migrations(...)`. |
| `load_one` | Loads a to-one relation for several rows; see `Loaded_One`. |
| `lower` | `lower(value)`. |
| `md5_secret` | The MD5 secret for a password and a role name: `md5` and the hash of the two joined. |
| `migrate` | Applies the pending migrations in order, each in its own transaction, and returns how many it applied. |
| `migrate_reporting` | `migrate`, and when a migration fails, `failure` says which one and where in its file. |
| `migrated_catalog` | The catalog of the migrations in `migrations_folder` and their schema hash, read from the schema database on the server `config` names (built first when there is none); or what went wrong. |
| `migration_status` | Each migration's state, in the list's order, then the applied ones missing from the list. |
| `migrations_of` | The project's migrations folder and their schema hash (see `schema_hash`), or empty strings when there are none. |
| `migrations_path` | The project's migrations folder, schema file and query cache, from the module parameters MIGRATIONS, SCHEMA and QUERY_CACHE (paths relative to the project root). |
| `min_server_version` | MIN_SERVER_VERSION: the oldest server major version the project supports; 0 accepts any. |
| `minutes` | An interval of exact minutes. |
| `next_notification` | The oldest queued notification, without waiting. |
| `notify` | NOTIFY a channel, with a payload of up to 7999 bytes. |
| `now` | The current time from the system clock. |
| `numeric_to_float64` | The numeric as a float, and false if its text does not read as a number. |
| `numeric_to_s64` | The integer part of a numeric; false for NaN, the infinities, or one out of range. |
| `operator+` | Months, days and microseconds added field by field. |
| `operator-` | Every field negated. |
| `or_else` | The value, or `default` when it is NULL. |
| `pack_json_options` | A `Json_Columns` entry's three options as the second parameter of `Json(T, OPTIONS)`: two bits each, in the order of the enums. |
| `parameter` | A ParameterStatus value, or "" if the server did not report it. |
| `parse_conninfo` | libpq's connection strings: a URI (see `parse_url`) or `host=localhost port=5432 dbname=app`, where a value with spaces is quoted, `'a value'`, and `\` escapes the next character (`\'` and `\\`... |
| `parse_conninfo_options` | Parses a URI (`postgresql://` or `postgres://`) or a `key=value` list. |
| `parse_require_auth` | Reads a `require_auth` value (libpq's syntax: see `Config.require_auth`). |
| `parse_schema_text` | The structs and enums of `db/schema.jai`, which must have the shape `generate` writes: one declaration per line of the form `Name :: struct @note(...) {`, then `name: Type; @note` per field line... |
| `parse_url` | `postgres://user:password@host:port/database?sslmode=verify-full&application_name=api`. |
| `parse_uuid` | `Uuid` from "0f8fad5b-d9cb-469f-a165-70867728950e" (dashes optional, any case). |
| `passfile_password` | The password for a login from the password file, or an empty string. |
| `ping` | A round trip that runs nothing: an empty Sync. |
| `pipeline_abandon` | Gives up on everything queued: asks the server to cancel what runs, reads and drops all answers up to the last sync point (queuing one if needed), and leaves pipeline mode. |
| `pipeline_chunked_rows` | Makes the next statement to be read deliver its rows `count` at a time (`.ROWS`; the last piece may have fewer), then end with a `.RESULT` that has no rows but the command tag, so a large result... |
| `pipeline_close_portal` | Queues a close of a portal. |
| `pipeline_close_statement` | Closing a statement or portal that does not exist is not an error. |
| `pipeline_describe_portal` | Queues a describe of a portal. |
| `pipeline_describe_statement` | The result of these four is `.RESULT`; a describe also fills `result.columns`, and a statement describe `parameter_types`. |
| `pipeline_enter` | Starts pipeline mode on a connection. |
| `pipeline_execute_prepared` | Runs a prepared statement with `args` (see `pipeline_query`), results in text format. |
| `pipeline_execute_prepared_text` | Runs a prepared statement with parameters that are already text. |
| `pipeline_exit` | Ends pipeline mode. |
| `pipeline_flush` | Sends everything queued. |
| `pipeline_flush_request` | Asks the server to send the answers so far without ending the batch, and sends everything queued. |
| `pipeline_next_result` | Reads the result of the oldest queued statement or sync point, sending what is still unsent first. |
| `pipeline_pending` | Statements waiting for their results, sync points included. |
| `pipeline_prepare` | Prepares a named statement. |
| `pipeline_query` | Queues a statement with parameters `$1`, `$2`, ... from `args` (see `query_dynamic` for the types), results in text format. |
| `pipeline_query_binary` | `pipeline_query` with results in binary format. |
| `pipeline_query_text` | Queues a statement whose parameters are already text. |
| `pipeline_queue_sync` | Queues a sync point without sending. |
| `pipeline_single_row` | `pipeline_chunked_rows` with one row per result. |
| `pipeline_sync` | Queues a sync point and sends everything queued. |
| `propose_migration` | Compares the structs with the catalog and writes the SQL that would bring the migrated schema to what the structs say. |
| `query` | Runs the statement and returns its rows. |
| `query_as` | `query` into your own struct. |
| `query_binary` | `query_dynamic` with binary results: smaller and faster to decode, but every column's type must be one `get` can decode in binary (see `Oid`). |
| `query_cache_path` | The path of the query cache folder. |
| `query_cached` | Runs one statement like `query_dynamic`, prepared under a name and kept in the connection's cache (unless `plan` is `.CUSTOM` or the cache is off): the first run parses it, later runs with the same... |
| `query_dynamic` | Runs one statement with parameters `$1`, `$2`, ... taken from `args`, and returns its rows in text format. |
| `query_one` | The only row, or a `.NOT_FOUND` error when there is none. |
| `query_opt` | The first row and whether there was one. |
| `query_scalar` | The first column of the only row. |
| `queue` | `query` on a pipeline: the statement is queued, checked like `query`, and its rows come later from `take`. |
| `queue_execute` | `execute` on a pipeline: `take` gives the count of rows the statement changed. |
| `quote_identifier` | The text as an SQL identifier: in double quotes, with embedded quotes doubled. |
| `raw_value` | The undecoded bytes of a value, in the column's format; `is_null` for NULL. |
| `read_migrations` | `load_migrations` for tools: the migrations, or a message saying what is wrong with the folder. |
| `receive` | The next notification, in order. |
| `recorded_schema_hash` | The hash a generated file records in its header, or an empty string. |
| `release` | Gives a connection back. |
| `rewrite_placeholders` | Rewrites `%` to `$1`, `$2`, ... in order and `%%` to `%`. |
| `run_script` | Runs SQL that may hold several statements (the simple query protocol) and reports each statement's outcome to `hooks`. |
| `saslprep` | The prepared password and true, or `password` and false when it cannot be prepared. |
| `schema_hash` | The schema hash: SHA-256 chained over each migration's name and digest, in order, so it changes when any file is renamed, edited, added or removed. |
| `schema_path` | The path of the schema file. |
| `schema_problem` | Why `file` no longer matches the migrations, or an empty string when it does. |
| `schema_source` | The text of `db/schema.jai` for a catalog made from migrations with this schema hash, or a problem such as a column that cannot be a field name. |
| `schema_target` | Picks (and builds when it is time) the schema database for the migrations in `folder`. |
| `scram_client_proof` | The client-final-message for a server-first-message, and the signature the server must prove it knows in its final message. |
| `scram_pbkdf2_runs` | How many times a SCRAM exchange ran PBKDF2 in this process: cache hits do not count. |
| `scram_secret` | The SCRAM-SHA-256 secret the server stores for a password, to put in `ALTER ROLE ... |
| `seconds` | An interval of exact seconds. |
| `select` | The rows of `T`'s table that pass `where`, in `order_by` order (`desc` for descending), at most `limit` of them (-1: all) after skipping `offset`. |
| `set_trace` | Starts tracing: `proc` gets a line per message from now on (null stops). |
| `some` | A non-null `Nullable` holding `value`. |
| `source_offset_of` | The offset in the source of a byte of the rewritten statement. |
| `split_statements` | Splits a script into its statements, skipping quoted text, dollar quotes and comments, so a `;` inside them does not end a statement. |
| `sql_type_of_text` | The Jai type text of a field as the Postgres type that would hold it, or an empty string for a type that has no mapping. |
| `sqlstate_class` | The code with only its class kept: `sqlstate_class(.UNIQUE_VIOLATION) == .INTEGRITY_CONSTRAINT_VIOLATION`. |
| `sqlstate_of` | The code written as `text`. |
| `sqlstate_text` | The five characters of a code, in temporary storage. |
| `statement_cache_count` | How many statements the connection has prepared on the server and remembers. |
| `statement_digest_hex` | The full SHA-256 of a text, as lower-case hex. |
| `statement_id` | A 64-bit statement id: the first eight bytes of SHA-256 of the rewritten statement. |
| `statement_id_of_hex` | `id_hex` read back. |
| `statement_name` | The server name of the statement a query with this text and these parameter types is prepared as (`j` and 16 hex digits), for looking it up in `pg_prepared_statements`. |
| `stream` | `query` for results too big to hold: the rows arrive `batch` at a time and `for` decodes them one by one, so at most one batch is in memory. |
| `take` | The answer to a statement queued with `queue` or `queue_execute`: its rows, or the count of rows it changed. |
| `timestamp_from_civil` | The instant at that wall-clock reading, taken as UTC. |
| `transaction` | Runs `body` in a transaction on a connection from the pool. |
| `unix_microseconds` | Microseconds since 1970-01-01 00:00:00 UTC. |
| `unlisten` | Stops listening to one channel. |
| `unlisten_all` | Stops listening to every channel. |
| `unpack_json_options` | The options `pack_json_options` packed. |
| `update` | Sets fields of the rows that pass `where`: `set = #code it.score = score + 1` (or a block of such assignments). |
| `upper` | `upper(value)`. |
| `uuid_text` | "0f8fad5b-d9cb-469f-a165-70867728950e", in temporary storage. |
| `wait_for_notification` | The oldest queued notification, or the next one to arrive: blocks the fiber until then, within any `Io.with_deadline` or `Io.cancel` (the error is `.TIMED_OUT` or `.CANCELED`, and the connection... |
| `write_cache_entry` | Writes a statement's cache entry, leaving the file alone if it would not change. |

The docs site also lists 1 declaration that has no description.

---

Generated from [`stdlib/Extensions/Postgres/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Postgres/module.jai) and its doc comments.
