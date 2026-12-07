# Extensions/WebSocket

> **API reference:** [Extensions/WebSocket on the docs site](https://jacket.matteopolak.com/api/Extensions/WebSocket) has every declaration with its signature, examples and source link.

WebSocket (RFC 6455) framing and messages with bounded permessage-deflate (RFC 7692), plus a
connection type for servers (`ws_upgrade`) and clients (`ws_connect`). The codec is sans-IO: feed
it bytes with `ws_parse` and build frames with `ws_frame`. Event bytes belong to the codec until
the next parse; release it with `ws_free`.

```jai
#import "Extensions/WebSocket";

frame: [..] u8;
defer array_free(frame);
assert(ws_frame(*frame, .TEXT, cast([] u8) "hi").kind == .NONE);

codec := Ws_Codec.{ role = .CLIENT };
defer ws_free(*codec);
used, event := ws_parse(*codec, frame);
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
| `Ws_Codec` | An incremental frame parser for one direction of a connection. |
| `Ws_Config` | Settings for `ws_upgrade` and `ws_connect`. |
| `Ws_Connection` | Connection values must not be copied after first use. |
| `Ws_Deflate` | The negotiated permessage-deflate settings. |
| `Ws_Error` | The outcome of a WebSocket operation; `kind` is `.NONE` on success. |
| `Ws_Error_Kind` | Why a WebSocket operation failed. |
| `Ws_Event` | One event. |
| `Ws_Event_Kind` | What `ws_parse` and `ws_read` found. |
| `Ws_Handler` | Runs a server connection after a successful `ws_upgrade`. |
| `Ws_Opcode` | The kind of a frame, with the protocol's numeric values. |
| `Ws_Options` | Size limits for incoming data and for `ws_frame`. |
| `Ws_Role` | Which end a `Ws_Codec` is parsing for. |

## Procedures

| Name | Summary |
| --- | --- |
| `ws_accept_key` | Returns the `Sec-WebSocket-Accept` value for a client's `Sec-WebSocket-Key`: the base64 SHA-1 of the key and the protocol's fixed GUID. |
| `ws_close` | Sends close and waits for the peer under close_timeout, then releases the connection. |
| `ws_connect` | Opens a client connection to a `ws://` or `wss://` URL, using `client` (or a default `Http.Client`) for the transport and TLS. |
| `ws_deflate` | Compresses one message for sending as `role`, with the window that role negotiated (`client_max_window_bits` for a client, `server_max_window_bits` for a server). |
| `ws_dispose` | Drops the connection without a close handshake and releases its buffers. |
| `ws_frame` | Appends one frame to `out`, masked with `key` when `masked` is set. |
| `ws_free` | Releases the codec's buffers and resets every field, `role` and `options` included, so the codec must be set up again before reuse. |
| `ws_negotiate` | Parses a `Sec-WebSocket-Extensions` header into permessage-deflate settings; `enabled` stays false when the header offers no permessage-deflate. |
| `ws_parse` | Parses frames from `bytes` until one message or control frame is complete, and returns how many bytes it used and the event. |
| `ws_read` | Waits for the next message or close, answering pings and skipping pongs on the way. |
| `ws_upgrade` | Checks a WebSocket upgrade request and returns the response for the route to send: `101` that then runs `handler` on the connection, or `400`/`426` for a bad request. |
| `ws_write` | Sends one text or binary message, split into frames of `limits.max_frame_size`, or a ping or pong. |

---

Generated from [`stdlib/Extensions/WebSocket/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/WebSocket/module.jai) and its doc comments. Fix the source, not this page.
