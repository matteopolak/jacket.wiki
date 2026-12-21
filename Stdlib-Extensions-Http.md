# Extensions/Http

> **API reference:** [Extensions/Http on the docs site](https://jacket.matteopolak.com/api/Extensions/Http) has every declaration with its signature, examples and source link.

HTTP for fibers: a server, a client, in-memory test tools, and the message codecs under them.

- Server: register handlers on an `App` with `get` and the other method procedures, then `serve`
  it. Handlers return a string, a value encoded as JSON, a `Response` or an `Http_Error`.
- Client: `get_text` and `get_json` for one call, `get` and `send` on a `Client` for the rest;
  free each response with `free`.
- Tests: `test_client` sends requests to an `App` in memory, without a socket.
- Codecs: a `Parser` reads HTTP/1.x requests or responses from buffers the caller fills, in pieces
  of any size, with strict RFC 9112 framing; the writers build heads and chunked bodies.

HTTP/2 is used when TLS negotiates `h2`; handlers and client calls do not change. The codecs
touch no socket and build for every target, wasm included; the server, client and test tools
need `Extensions/Io` and are left out on wasm. Failures are values: the parser's `.ERROR` event
and `Parser.error`, an `Http_Error` from a handler, a `Client_Error` from a client call. Memory
a parser or response owns is released with `free`; everything else is
borrowed or in temporary storage, as each procedure says.

```jai,skip_on(wasm)
hello :: () -> string {
    return "hello";
}

main :: () {
    app: App;
    defer free(*app);
    get(*app, "/hello", hello);

    api := test_client(*app);
    defer free(api);
    response, error := get(api, "/hello");
    assert(error.kind == .NONE);
    defer close(*response);
    assert(response.status == 200);
}
```

The parser on its own:

```jai
parser: Parser;
init(*parser, .REQUEST);
defer free(*parser);

request := "GET /users?id=7 HTTP/1.1\r\nHost: example.com\r\n\r\n";
bytes: [] u8 = .{ request.count, request.data };

used, event := parse(*parser, bytes); // any chunking gives the same result
assert(event.kind == .HEAD);
assert(parser.head.method == .GET);
assert(parser.head.target == "/users?id=7");
```

## Import

```jai
#import "Extensions/Http";
```

## Types

| Name | Summary |
| --- | --- |
| `App` | A web application: its routes, middleware, settings and shared state. |
| `Body` | The body of the request being handled. |
| `Body_Kind` | How a message body is delimited. |
| `Body_Reader` | The body of a response as an `Io.Reader`, for `read_json`: each read is a `read_some` that stops at the request's `max_response_size` and keeps the client error it ran into, which the reader can only... |
| `Client` | What requests have in common. |
| `Client_Error` | What the client returns when something went wrong. |
| `Client_Error_Kind` | What went wrong when the client did not get, or could not read, an answer (`Client_Error.kind`), with `.NONE` for success. |
| `Client_Request` | A request. |
| `Client_Response` | A response: the status and headers, and the body still waiting on its connection. |
| `Client_Upgrade` | What `client_upgrade` returns: the reply, the connection it switched and the bytes already read from it. |
| `Context_Handler` | A route callback with caller-owned state, borrowed until the app stops. |
| `Date_Cache` | The date text for the current second, formatted again only when the second changes. |
| `Error_Handler` | Called for every error response (a handler's `Http_Error`, a failed extractor, 404, 405, 413...) to make the response. |
| `Event` | One result of `parse`: its `kind` and, for `.BODY`, `data`, a slice of the input that was handed to `parse` (not a copy), so it is valid only as long as that input is. |
| `Event_Kind` | What `parse` found. |
| `Ext_State` | Where the reader is inside a chunk extension (RFC 9112 7.1.1). |
| `Handler` | A handler after its extractors are built: `(request) -> Response`. |
| `Head` | The head of a message, filled in when the HEAD event is returned and valid until the next message's head begins. |
| `Header_Field` | One header field line. |
| `Header_Name` | Well-known header names. |
| `Http2_Channel` | A scheduler-bound, HTTP/2-only connection scope. |
| `Http2_Exchange` | Opaque independently readable/writable stream. |
| `Http2_Terminal` | Transport failure facts for status mapping and diagnostics. not_processed records an explicit peer refusal; callers must never infer automatic replay. |
| `Http2_Terminal_Kind` | Failure classification returned by exchange_terminal; NONE leaves application completion to the received message and trailers. |
| `Http_Error` | What a handler returns to answer with a status instead of a value. |
| `Http_Error_Kind` | Whether an `Http_Error` is set: `.NONE` (a handler's `.{}`) or `.STATUS`, an HTTP status to answer with. |
| `Http_Statistics` | What the running scheduler's pools hold right now, for tests and diagnostics (nothing here is needed to use the module). |
| `Limits` | Limits on what the parser accepts. |
| `Link` | The connection as the server loop and the client exchange see it: the `reader` and `writer` halves and the address of the `peer`. |
| `Method` | The request methods the codec knows. |
| `Middleware` | A request filter: log, check a token, add headers, or answer itself without calling `next`. |
| `Next` | The rest of the middleware chain and then the handler: `next(request)` runs it and returns its response, which the middleware may change or replace. |
| `Pair` | One decoded `name=value` of a query string or a form, or one path parameter. |
| `Parse_Error` | Why parsing stopped. |
| `Parse_Error_Kind` | Why the parser refused a message, one value per rule it enforces. |
| `Parser` | An incremental HTTP/1.x parser for one direction of a connection. |
| `Parser_Kind` | Whether a `Parser` reads requests (as a server does) or responses (as a client does). |
| `Parser_State` | Where a `Parser` is in a message. |
| `Problem` | The RFC 9457 document the server sends for errors, as `expect_problem` decodes it. |
| `Request` | A parsed request, as handlers and middleware see it. |
| `Response` | What a handler returns when it wants full control. |
| `Response_Options` | What the response writer needs to know besides the status and the headers. |
| `Serve_Error` | Why a server did not start. |
| `Serve_Error_Kind` | Why a server did not start (`Serve_Error.kind`), with `.NONE` for success. |
| `Server` | One scheduler's listener and its connections, as `start` returns it. |
| `Server_Config` | What an `App` does when nothing else is said. |
| `Span` | A header line of the head or the trailers, as offsets into the buffer that holds it (the buffer moves while it grows; strings are made once the head is complete). |
| `Stream` | The sending end of a streamed response, valid while its producer runs. |
| `Stream_Producer` | Where a stream's bytes come from. |
| `Target_Form` | What shape the request target has (RFC 9112 3.2). |
| `Test_Case` | One test for `run_tests`: a name to print and a procedure to run. |
| `Test_Options` | How `test_client` reaches the app: in memory (the default) or over a loopback socket, whether redirects are followed, and the timeout of a request. |
| `Test_Proc` | A test procedure. |
| `Transfer_Coding` | A transfer coding (RFC 9112 7) named in a Transfer-Encoding header. |
| `Transport` | How a client reaches a server. |
| `Upgrade_Handler` | Runs after a successful HTTP/1.1 switch. |
| `Url` | The parts of an `http://host:port/path?query` (or `https://`) URL. |
| `Url_Problem` | Why `parse_url` refused a text, with `.NONE` for success. |
| `Version` | The HTTP versions the codec speaks: `HTTP_1_0` and `HTTP_1_1`. |

## Constants

| Name | Summary |
| --- | --- |
| `HEADER_NAME_COUNT` | The number of entries in `Header_Name`, `.UNKNOWN` included. |
| `HEADER_NAMES` | Indexed by Header_Name. |

## Procedures

| Name | Summary |
| --- | --- |
| `accept_http2_exchange` | Starts an HTTP/2 response from a handler, returning a duplex stream. |
| `advance` | Drops the first `count` bytes of `data`. |
| `app_state` | The state of the app that serves `request` (`app.state`), or null when it was never set. |
| `bad_request` | An `Http_Error` with status 400, for when the request is malformed or its content is invalid. |
| `begin_failure_capture` | Collects the failure text that would be printed instead of printing it, and does not count the failures against the run: for tests of the test tools themselves. |
| `body_read_proc` | The `Io.Reader` read procedure over a response body: it reads through `read_some`, stops at the request's `max_response_size`, and keeps the client error it ran into in the `Body_Reader` (it can... |
| `bytes_of` | The bytes of `text` (the same memory), for a request's `body`. |
| `bytes_response` | Raw bytes (a `[] u8` or a `string`) with a content type of your choice. |
| `client_upgrade` | Performs an HTTP/1.1 upgrade without redirects or replay, on the current Io fiber. |
| `close` | Closes the connection: both halves share one socket or pipe end, so closing the reader closes it once. |
| `close_exchange` | Releases an exchange; unfinished directions are reset. |
| `close_http2_channel` | Closes this scope's connections and waits for TLS links to stop using their configuration. |
| `close_idle_connections` | Closes every idle connection of the running scheduler, HTTP/2 ones included (they are also closed when it ends). |
| `conflict` | An `Http_Error` with status 409, for when the request clashes with the current state, such as a duplicate. |
| `created` | `value` as JSON with status 201 and, when `location` is given, a `Location` header: the answer to a request that made something. |
| `default_port` | The port a URL without one means. |
| `delete` | Adds a `DELETE` route; the template, handler and `max_body` work as for `get`. |
| `download` | Saves the body of a `GET` to the file `path`, replacing it, in one call. |
| `end_failure_capture` | Ends a `begin_failure_capture` and returns the failure text collected since, in the temporary allocator, and how many expectations failed. |
| `error_for_status` | A non-2xx response as an error, for code that treats those as failures: `.NONE` for a 2xx. |
| `error_response` | The response for an error: what `app.on_error` returns, or the problem document. |
| `error_status` | The status code a server answers with for an error kind. |
| `error_text` | A one-line description of any error, for logs and messages. |
| `exchange_cancel` | Cancels the stream and wakes blocked operations. |
| `exchange_cancelled` | Whether a reset or incomplete connection failure has terminated this exchange. |
| `exchange_finish` | Ends server output with terminal fields. |
| `exchange_head` | Waits for initial response headers. |
| `exchange_head_ended` | Whether the initial response block itself ended the peer's send direction. |
| `exchange_read` | Reads into caller memory. |
| `exchange_response_ended` | Whether the peer completed a valid response without a stream reset. |
| `exchange_response_headers` | Replaces deferred server response fields before the first write or finish. |
| `exchange_terminal` | Exposes protocol failure facts without exposing the private stream. |
| `exchange_trailers` | Returns terminal fields after exchange_read reports EOF. |
| `exchange_write` | Sends bytes, borrowing them until this returns. |
| `expect` | A condition the test relies on, for anything that is not a response: the state a handler left behind, a count. |
| `expect_body_contains` | The body contains `needle`. |
| `expect_equal` | `actual == expected`, showing both when they differ. |
| `expect_header` | The response has the header, with exactly this value (any case in the name). |
| `expect_json` | The body decoded as JSON into a `T`. |
| `expect_no_header` | The response has no header called `name` (any case). |
| `expect_problem` | The response is an RFC 9457 problem document with this status and, when `detail` is given, a `detail` that contains it. |
| `expect_redirect` | The response redirects (3xx, or exactly `status` when given) to `location`. |
| `expect_status` | The status of the response is exactly `status`. |
| `expect_success` | The status is 2xx. |
| `expect_text` | The body is exactly `expected`. |
| `file_response` | A response with the contents of the file at `path`, read in pieces as the client takes them (`Content-Length` is the file's size when the response is sent). |
| `find_header` | The first header called `name` (any case); `found` says whether there was one. |
| `finish_stream` | Ends an HTTP/2 streamed response with terminal fields. |
| `forbidden` | An `Http_Error` with status 403, for when the caller is known but not allowed. |
| `format_http_date` | Writes `seconds` since 1970-01-01 UTC as an IMF-fixdate (always 29 bytes). |
| `free` | Releases the parser's buffers. |
| `get` | `get(*app, "/users/{id}", handler)`. |
| `get_json` | The body of a `GET` read as JSON into a `T`, in one call. |
| `get_text` | The body of a `GET` as text, in one call: no client to declare, no response to free. |
| `gone` | An `Http_Error` with status 410, for when the resource existed and has been removed for good. |
| `group` | Routes under `prefix` that share `middleware`, which runs after the app's own. |
| `has_token` | True when a comma-separated header value (Connection, Upgrade, Accept-Encoding...) lists `token`, compared without regard to case. |
| `head` | HEAD and OPTIONS are answered for every route by default (HEAD by the GET handler without the body, OPTIONS with an `Allow` list); register them only to change that. |
| `header` | The value of the first header called `name` (any case), and whether there was one. |
| `header_name_string` | The canonical spelling of a well-known header, as the writers send it. |
| `html` | HTML with `Content-Type: text/html; charset=utf-8`. |
| `http_date` | The date for `seconds`; the string points into `cache` and stays valid until the next call. |
| `http_date_now` | The date for the current time (see http_date). |
| `http_error` | An error with a status and a detail text (used as it is). |
| `http_statistics` | The counts of the running scheduler's pools, for tests and diagnostics. |
| `idle` | True when no message has begun: the connection may close without it being an error. |
| `init` | Prepares `p` to read requests or responses. |
| `input_error` | The error for bad input found by an extractor: names where the input came from and which part. |
| `internal_error` | An `Http_Error` with status 500, for when something failed that is not the caller's fault. |
| `json` | `value` as JSON with `Content-Type: application/json`. |
| `lookup_header_name` | The id of a well-known header name, matched without regard to case; .UNKNOWN otherwise. |
| `method_name` | The spelling of `method` on the wire, such as `"GET"`. |
| `not_found` | An `Http_Error` with status 404, for when there is nothing at the requested resource. |
| `open_http2_exchange` | Opens a TLS HTTP/2 stream, without replay, redirects or HTTP/1 fallback. |
| `options` | Adds an `OPTIONS` route. |
| `parse` | Reads from `data` and returns the number of bytes used and one event. |
| `parse_eof` | The connection has closed. |
| `parse_http_date` | Reads an IMF-fixdate into seconds since 1970-01-01 UTC. |
| `parse_method` | The Method for a token (case-sensitive: method names are). |
| `parse_query` | Splits `a=1&b=two&flag` into decoded pairs (`flag` has an empty value). |
| `parse_url` | Reads an absolute `http://` or `https://` URL (the port defaults to 80 and 443). |
| `patch` | Adds a `PATCH` route; the template, handler and `max_body` work as for `get`. |
| `peer_text` | `1.2.3.4:5678` or `[::1]:5678`. |
| `percent_decode` | Decodes `%XX` escapes (and `+` as a space when `plus_is_space`, which forms and queries use but paths do not). |
| `percent_encode` | Percent-encodes everything but unreserved characters (RFC 3986), for building queries and URLs. |
| `pipe_link` | A `Link` over one end of an in-memory pipe from `Io.make_pipe`; the test client connects an `App` this way. |
| `post` | Adds a `POST` route; the template, handler and `max_body` work as for `get`. |
| `problem_response` | The default format, RFC 9457: `application/problem+json` with `type`, `title`, `status`, `detail`, `instance` (the request path) and, for bad input, `location` and `field`. |
| `put` | Adds a `PUT` route; the template, handler and `max_body` work as for `get`. |
| `query_param` | The first query parameter called `name`, percent-decoded, and whether it was given. |
| `read` | Copies the next bytes of the body, at most `buffer.count`, into `buffer` and returns how many. |
| `read_all` | The rest of the body. |
| `read_bytes` | The whole body, in memory from the context allocator (release it with `free`). |
| `read_json` | The rest of the body decoded as JSON into a `T`, with `app.json_options`. |
| `read_some` | Reads the next part of the body into `buffer` and returns how many bytes it wrote: at least one while there is more, then 0 once the body has ended (and on every call after that). |
| `read_text` | The whole body as text, in memory from the context allocator (release it with `free`). |
| `redirect` | A redirect to `location`: 302 unless you pass 301, 303, 307 or 308. |
| `register_handler` | Registers a callback without extractors, with separate caller-owned state for each route. |
| `release_tls_config` | Frees a client TLS config that connections were made with. |
| `remove_header` | Takes a default header off again. |
| `reset` | Starts over for a new connection, keeping the allocated buffers. |
| `response_trailers` | Returns the HTTP/2 terminal fields after the complete body has been read. |
| `run_tests` | Runs the tests one after another on the calling thread, prints a line per test (and the details of what failed), then a summary. |
| `send` | Sends `request` and returns once the status line and headers have arrived. |
| `send_chunk` | Sends `data` to the client now, as one chunk of the body. |
| `serve` | Runs the app until it is stopped: SIGINT or SIGTERM (when `config.handle_signals`), or `shutdown(*app)` from another thread. |
| `server_url` | The `http://host:port` (`https://` with `config.tls`) the server is reachable at (a wildcard address shows as 127.0.0.1). |
| `set_header` | A header sent with every request of `client` that does not set it: `set_header(*api, "Authorization", "Bearer abc")`. |
| `shutdown` | Asks the servers started by `serve` to stop: they stop accepting and finish the requests in progress. |
| `start` | Starts listening on the running scheduler (call it inside `Io.io_run`, from a fiber) and returns at once; connections are served by fibers of this scheduler. |
| `status_only` | An empty response with only a status (`status_only(204)`). |
| `status_reason` | The standard reason phrase of a status, or "" for one this table does not know. |
| `stop` | Starts the graceful shutdown: no new connections, idle ones close, requests in progress finish (up to `config.shutdown_timeout`, then the connections are cut). |
| `stream_response` | A response whose body `produce` writes with `send_chunk`. |
| `tcp_link` | A `Link` over an accepted or connected TCP stream. |
| `test_client` | A client for `app`. |
| `test_failure_count` | Totals so far, for programs that run their own loop instead of `run_tests`. |
| `text` | Plain text with `Content-Type: text/plain; charset=utf-8`. |
| `too_many_requests` | An `Http_Error` with status 429, for when the caller is over a rate limit; add `Retry-After` with `with_header`. |
| `trim` | Between messages: gives back the head and trailer storage that grew past `limit` bytes (each of the six arrays on its own), so a connection that once saw a huge head does not keep it. |
| `unauthorized` | An `Http_Error` with status 401, for when the caller has not authenticated. |
| `unavailable` | An `Http_Error` with status 503, for when the service cannot answer now; add `Retry-After` with `with_header`. |
| `unprocessable` | An `Http_Error` with status 422, for when the request is well-formed but its content cannot be processed. |
| `upgrade_response` | Builds a routed protocol switch. |
| `use` | Adds middleware that wraps every request (in the order added), including ones with no route. |
| `version_name` | The text of `version` as it appears in a start line, `"HTTP/1.0"` or `"HTTP/1.1"`. |
| `wait` | Blocks the calling fiber until the server has stopped and its connections are gone. |
| `with_header` | `response` with one more header: `with_header(json(user), "ETag", tag)`. |
| `within` | A `with_deadline` argument for a timeout setting in milliseconds where 0 or less means no limit. |
| `write_chunk` | Appends `data` as one chunk. |
| `write_continue` | `HTTP/1.1 100 Continue`, the answer to a request with `Expect: 100-continue` before its body is read. |
| `write_last_chunk` | The zero-size chunk with optional trailers, which ends a chunked body. |
| `write_request_head` | Appends a request head, framing included, and returns how the body must be sent: with a non-negative `body_length`, `Content-Length` is added (except for a GET, HEAD, DELETE, CONNECT or TRACE without... |
| `write_response_head` | Appends a response head and returns how the body must be sent (see write_request_head). |

---

Generated from [`stdlib/Extensions/Http/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Http/module.jai) and its doc comments.
