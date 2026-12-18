# Extensions/Udp

> **API reference:** [Extensions/Udp on the docs site](https://jacket.matteopolak.com/api/Extensions/Udp) has every declaration with its signature, examples and source link.

Non-blocking UDP datagram sockets over IPv4, a thin layer on `Socket` for games and discovery protocols.
`Extensions/Io` has no UDP, so this module is the supported way to send and receive datagrams. Calls never block:
poll `udp_receive` once per frame (or from a fiber that yields between polls).

```jai
#import "Extensions/Udp";

server, ok := udp_open("127.0.0.1", 0); // port 0: the OS picks one
client, ok2 := udp_open("127.0.0.1", 0);
udp_send(*client, Udp_Address.{ ip = 0x7f000001, port = server.port }, .[1, 2, 3]);
buffer: [1500] u8;
size, from := udp_receive(*server, buffer); // size < 0 when nothing is waiting
udp_close(*server);
udp_close(*client);
```

Unavailable under `OS == .WASM` (WASI cannot create sockets): `udp_open` then returns `false`.

## Import

```jai
#import "Extensions/Udp";
```

## Types

| Name | Summary |
| --- | --- |
| `Udp_Address` | An IPv4 endpoint; `ip` is in host order (127.0.0.1 is 0x7f000001). |
| `Udp_Socket` | A bound, non-blocking UDP socket. |

## Procedures

| Name | Summary |
| --- | --- |
| `udp_close` | Closes the socket; safe to call twice. |
| `udp_format_address` | Formats an address as "a.b.c.d:port" in the temporary allocator. |
| `udp_is_open` | True when `s` is open. |
| `udp_open` | Opens a non-blocking UDP socket bound to `bind_address` (dotted IPv4, "0.0.0.0" for every interface) and `port` (0 lets the OS choose; read it back from `Udp_Socket.port`). |
| `udp_parse_address` | Parses "a.b.c.d:port" (or "a.b.c.d" with `default_port`). |
| `udp_receive` | Receives one pending datagram into `buffer`. |
| `udp_send` | Sends one datagram (at most about 1472 bytes survive a typical Ethernet path). |

---

Generated from [`stdlib/Extensions/Udp/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Udp/module.jai) and its doc comments.
