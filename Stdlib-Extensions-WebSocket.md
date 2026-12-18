# Extensions/WebSocket

> **API reference:** [Extensions/WebSocket on the docs site](https://jacket.matteopolak.com/api/Extensions/WebSocket) has every declaration with its signature, examples and source link.

WebSocket (RFC 6455) framing and messages with bounded permessage-deflate (RFC 7692), plus a
connection type for servers (`ws_upgrade`) and clients (`ws_connect`). The codec is sans-IO: feed
it bytes with `parse` and build frames with `ws_frame`. Event bytes belong to the codec until
the next parse; release it with `free`.

```jai
#import "Extensions/WebSocket";

frame: [..] u8;
defer array_free(frame);
assert(ws_frame(*frame, .TEXT, cast([] u8) "hi").kind == .NONE);

codec := Ws_Codec.{ role = .CLIENT };
defer free(*codec);
used, event := parse(*codec, frame);
assert(used == frame.count && event.kind == .MESSAGE);
assert(event.data.count == 2);
```

## Import

```jai
#import "Extensions/WebSocket";
```

## Types

| Name | Summary |
| --- | --- |
| `Ws_Client` | A connection through the browser's WebSocket. |
| `Ws_Client_State` | Where a `Ws_Client` is in its life. |
| `Ws_Codec` | An incremental frame parser for one direction of a connection. |
| `Ws_Connection` | Connection values must not be copied after first use. |
| `Ws_Deflate` | The negotiated permessage-deflate settings. |
| `Ws_Error` | The outcome of a WebSocket operation; `kind` is `.NONE` on success. |
| `Ws_Error_Kind` | Why a WebSocket operation failed. |
| `Ws_Event` | One event. |
| `Ws_Event_Kind` | What `parse` and `read` found. |
| `Ws_Frame_Options` | How `ws_frame` writes a frame. |
| `Ws_Handler` | Runs a server connection after a successful `ws_upgrade`. |
| `Ws_Limits` | Size limits for incoming data and for `ws_frame`. |
| `Ws_Opcode` | The kind of a frame, with the protocol's numeric values. |
| `Ws_Options` | Settings for `ws_upgrade` and `ws_connect`; `.{}` is what most callers want. |
| `Ws_Role` | Which end a `Ws_Codec` is parsing for. |

## Procedures

| Name | Summary |
| --- | --- |
| `abort` | Drops the connection at once, without a close handshake: the link is closed and later reads and writes fail with `.CLOSED`. |
| `close` | Sends close and waits for the peer under close_timeout, then closes the link. |
| `error_text` | A one-line description of an error, for logs. |
| `free` | Releases the codec's buffers and resets every field, `role` and `limits` included, so the codec must be set up again before reuse. |
| `parse` | Parses frames from `bytes` until one message or control frame is complete, and returns how many bytes it used and the event. |
| `read` | Waits for the next message or close, answering pings and skipping pongs on the way. |
| `write` | Sends one text or binary message, split into frames of `limits.max_frame_size`, or a ping or pong. |
| `ws_accept_key` | Returns the `Sec-WebSocket-Accept` value for a client's `Sec-WebSocket-Key`: the base64 SHA-1 of the key and the protocol's fixed GUID. |
| `ws_client_available` | Whether the page provides WebSocket host calls at all. |
| `ws_client_close` | Closes a live connection with the normal close code 1000: the peer is told and the state goes to `.CLOSING`, then `.CLOSED`. |
| `ws_client_connect` | Starts connecting to a `ws://` or `wss://` URL and returns at once; poll `ws_client_state` to see when it opens. |
| `ws_client_receive` | Takes the next received message without waiting. |
| `ws_client_send` | Sends `data` as one binary message. |
| `ws_client_state` | The state of the connection; `.CLOSED` for a client that never connected or was freed. |
| `ws_connect` | Opens a client connection to a `ws://` or `wss://` URL, using `options.client` (or a default `Http.Client`) for the transport and TLS. |
| `ws_deflate` | Compresses one message for sending as `role`, with the window that role negotiated (`client_max_window_bits` for a client, `server_max_window_bits` for a server). |
| `ws_frame` | Appends one frame to `out`. |
| `ws_negotiate` | Parses a `Sec-WebSocket-Extensions` header into permessage-deflate settings; `enabled` stays false when the header offers no permessage-deflate. |
| `ws_upgrade` | Checks a WebSocket upgrade request and returns the response for the route to send: `101` that then runs `handler` on the connection, or `400`/`426` for a bad request. |

---

Generated from [`stdlib/Extensions/WebSocket/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/WebSocket/module.jai) and its doc comments.
