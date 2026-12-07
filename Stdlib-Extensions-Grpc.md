# Extensions/Grpc

> **API reference:** [Extensions/Grpc on the docs site](https://jacket.matteopolak.com/api/Extensions/Grpc) has every declaration with its signature, examples and source link.

gRPC identity/gzip message framing, metadata and canonical status codecs, plus
native TLS HTTP/2 client/server calls with typed Protobuf message helpers.

A call is a stream of length-prefixed messages ended by a status. The framing, metadata and
status codecs work on every target; `open_call`, `serve_call` and the rest need fibers,
`Extensions/Io` and TLS, and are not built for wasm.

Framing a message and reading it back:

```jai
wire, _ := frame_message(u8.[1, 2, 3]);
defer free(wire.data);

decoder: Envelope_Decoder;
defer free_decoder(*decoder);
feed_envelope(*decoder, wire);
message := take_message(*decoder);
defer free(message.data);
assert(message.count == 3);
```

A client call (the channel's `transport.tls` is a configured `Tls.Tls_Config` with `alpn = ["h2"]`):

```jai,no_run,skip_on(wasm)
channel: Channel;
channel.transport.base_url = "https://localhost:50051";
defer close_channel(*channel);

call, status := open_call(*channel, Method.{ path = "/echo.Echo/Say" });
assert(status.code == .OK);
defer close(*call);

send_bytes(*call, u8.[1, 2, 3]);
close_send(*call);
message, kind := receive_bytes(*call);
if kind == .MESSAGE free(message.data);
final := finish(*call);
defer free_status(*final);
```

## Import

```jai
#import "Extensions/Grpc";
```

## Types

| Name | Summary |
| --- | --- |
| `Call` | Opaque RPC handle. |
| `Call_Handler` | Handlers run on the request fiber. |
| `Call_Options` | Per-call deadlines and message/metadata bounds. |
| `Channel` | Scheduler-bound RPC scope. |
| `Compression` | Per-message compression uses the algorithm negotiated by grpc-encoding. |
| `Envelope_Decoder` | One in-progress message, with no background message queue. |
| `Local_Cause` | Locally observed cancellation, deadline, transport/protocol failure or limit, recorded separately from the RPC status code. |
| `Metadata_Entry` | One ordered application metadata entry. |
| `Method` | Method descriptors preserve wire paths independently of generated identifiers. |
| `Receive_Kind` | MESSAGE carries one owned message. |
| `Send_Options` | Per-message override: false uses an identity envelope on a negotiated gzip call. |
| `Status` | Final application code and independently preserved local failure cause. |
| `Status_Code` | Canonical gRPC status numbers, including OK and explicit application errors. |
| `Wire_Error` | Envelope validation failures. |

## Procedures

| Name | Summary |
| --- | --- |
| `call_deadline` | The absolute monotonic deadline for explicit child-call budget inheritance. . |
| `cancel` | Explicit cancellation wins if no terminal result has been observed locally. |
| `cancelled` | Cooperative cancellation/deadline observation. |
| `close` | Releases call storage after sender/receiver fibers return. |
| `close_channel` | Releases the channel after its calls have ended. . |
| `close_send` | Half-closes the client's sending direction. |
| `decode_metadata` | Copies application metadata into owned storage. |
| `encode_metadata` | Encodes application metadata into temporary header storage. |
| `feed_envelope` | Consumes at most one message, returning the consumed byte count. |
| `finish` | Waits for final status, discarding unread messages one at a time. |
| `finish_envelopes` | Validates byte EOF. |
| `frame_message` | Encodes an envelope into caller-owned memory, freed with `free(bytes.data)`. |
| `free_decoder` | Releases partial or unread payload storage. |
| `free_metadata` | Releases every entry's owned name/value, then the array; safe repeatedly. . |
| `free_status` | Releases owned status text and metadata. |
| `http2_reset_status` | Maps documented HTTP/2 reset codes. |
| `initial_metadata` | Initial application metadata borrows call-owned storage until close. |
| `open_call` | Opens an RPC without retry or redirect. |
| `parse_status` | Parses authoritative final status; HTTP mapping applies only when grpc-status is missing or invalid. |
| `parse_timeout` | Parses grpc-timeout into milliseconds, rounding fractional milliseconds up. |
| `peer_address` | The server's observed remote socket address, copied by value. |
| `receive` | Decodes into owned Protobuf storage. |
| `receive_bytes` | Receives one framed message into caller-owned memory. |
| `received_compressed` | Whether the last MESSAGE received used the negotiated compressed envelope. |
| `send` | Encodes a generated Protobuf value and sends it through the shared framing path. . |
| `send_bytes` | Sends an owned-by-caller encoded Protobuf message. |
| `serve_call` | Adapts a typed/generated route to the common RPC lifecycle. |
| `set_initial_metadata` | Replaces application response metadata before the first send or handler return. |
| `take_message` | Transfers a complete payload to the caller and starts the next envelope. |
| `valid_metadata_name` | Application metadata uses lowercase protocol names; grpc-* names are reserved. . |

---

Generated from [`stdlib/Extensions/Grpc/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Grpc/module.jai) and its doc comments. Fix the source, not this page.
