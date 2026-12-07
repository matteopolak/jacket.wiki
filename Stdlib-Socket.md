# Socket

> **API reference:** [Socket on the docs site](https://jacket.matteopolak.com/api/Socket) has every declaration with its signature, examples and source link.

Network sockets for TCP, UDP and Unix-domain use: Berkeley sockets on Unix, Winsock on Windows.

The native calls (`socket`, `bind`, `listen`, `connect`, `send`, `recv`, `select`, ...) keep their
system signatures. Around them are portable helpers: `socket_init`, `set_blocking`, `set_keepalive`,
`close_and_reset`, `bind` and `accept` overloads that take a text address, `FD_SET` and friends,
and `to_string` for addresses. For HTTP, TLS or an event loop use `Extensions/Http`,
`Extensions/Tls` and `Extensions/Io`.

A call fails the way the system's does: it returns -1 (or `INVALID_SOCKET`) and
`get_last_socket_error()` has the code. Close every socket you create or accept with
`close_and_reset`. Sockets start blocking; after `set_blocking(s, false)`, calls return at once with
`SOCKET_WOULDBLOCK` and reads and writes may move fewer bytes than asked. Call `socket_init` first on
Windows. Ports in `sockaddr_in` are in network order (`htons`); the `bind` helpers take host order.
`to_string` allocates with `context.allocator`.

```jai,skip_on(wasm)
assert(socket_init());

listener := socket(AF_INET, .SOCK_STREAM, .TCP);
defer close_and_reset(*listener);

// Port 0 lets the OS choose; getsockname tells which one it was.
assert(bind(listener, "127.0.0.1", 0) == 0);
assert(listen(listener, 4) == 0);

address: sockaddr_in;
length: socklen_t = size_of(sockaddr_in);
assert(getsockname(listener, cast(*sockaddr) *address, *length) == 0);

client := socket(AF_INET, .SOCK_STREAM, .TCP);
defer close_and_reset(*client);
assert(connect(client, cast(*sockaddr) *address, length) == 0);

server, peer := accept(listener);
defer close_and_reset(*server);

assert(send(client, "ping".data, 4, cast(MSG) 0) == 4);

buffer: [16] u8;
got := recv(server, buffer.data, buffer.count, cast(MSG) 0);
assert(got == 4 && string.{ got, buffer.data } == "ping");
```

## Import

```jai
#import "Socket";
```

## Types

| Name | Summary |
| --- | --- |
| `__msfilterreq` | The following structure is private; do not use it from user applications. |
| `gaicb` | Structure used as control block for asynchronous lookup. |
| `ifaddrs` | The `getifaddrs' function generates a linked list of these structures. |
| `ifconf` | Structure used in SIOCGIFCONF request. |
| `IFF` | Standard interface flags. |
| `ifmap` | Device mapping structure. |
| `ip6_mtuinfo` | IPv6 MTU information. |
| `ip_mreqn` | IPv4 multicast request with interface index. |
| `IPPORT` | Standard well-known ports. |
| `sa_endpoints` | sockaddr endpoints |
| `sa_endpoints_t` | sockaddr endpoints |
| `sf_hdtr` | sendfile(2) header/trailer struct |
| `SHUT` | The directions `shutdown` can close: `RD` stops receiving, `WR` stops sending and `RDWR` closes both. |
| `so_np_extensions` | Structure to control non-portable Sockets extension to POSIX |
| `Socket` | A socket handle: Winsock's `SOCKET` here, an `s32` file descriptor on Unix. |
| `tcp6hdr` | TCP header. |
| `TCP_1` | Queue to repair, for TCP_REPAIR_QUEUE. |
| `tcp_ca_state` | Values for tcpi_state. |
| `tcp_repair_opt` | For socket repair options. |
| `tcp_repair_window` | For use with TCP_REPAIR_WINDOW. |
| `tcp_zerocopy_receive` | For use with TCP_ZEROCOPY_RECEIVE. |
| `tcphdr` | TCP header. |

## Constants

| Name | Summary |
| --- | --- |
| `FIONBIO` | Official Winsock2 FIONBIO encoding; the character literal form is incomplete. |
| `INVALID_SOCKET` | The value that stands for no socket. |
| `SOCKET_ERROR` | The value a socket call returns when it fails. |
| `SOCKET_UNSUPPORTED` | The error every call that cannot exist on WASI reports. |
| `SOCKET_WOULDBLOCK` | The error `get_last_socket_error()` gives when a non-blocking call has nothing to do yet. |

## Procedures

| Name | Summary |
| --- | --- |
| `accept` | Takes the next pending connection from the listening socket `s` and returns it with the peer's IPv4 address. |
| `accept_v6` | The IPv6 form of `accept`: takes the next pending connection from `s` and returns it with the peer's IPv6 address. |
| `append_address` | Appends an IPv4 address to `builder` as dotted decimal, such as `127.0.0.1`. |
| `bind` | Binds `s` to a numeric address written as text and a port, and returns 0 on success. |
| `close_and_reset` | Closes the socket `s` points to and sets it to `INVALID_SOCKET`. |
| `CMSG_ALIGN` | Rounds `size` up to the alignment of control message data: 4 bytes on macOS, the size of a pointer elsewhere (`size_t` in C: 8 bytes on 64-bit CPUs, 4 on i686 and armv7). |
| `CMSG_DATA` | Returns the payload of control message `cmsg`: the first byte after its header, rounded up to the platform's alignment. |
| `CMSG_FIRSTHDR` | Returns the first control message of `message`, or null when its control buffer is smaller than one header. |
| `CMSG_LEN` | The value for a control message's `cmsg_len` when its payload is `size` bytes: the aligned header plus `size`, without padding after the payload. |
| `CMSG_SIZE` | The buffer space one control message with a `size`-byte payload needs: the aligned header plus the aligned payload. |
| `FD_CLR` | Removes `fd` from `set`, shifting the later sockets down. |
| `FD_ISSET` | Returns nonzero when `fd` is in `set` and 0 when it is not. |
| `FD_SET` | Adds `fd` to `set`. |
| `get_last_socket_error` | The error code of the last failed socket call on this thread: `WSAGetLastError` on Windows, `errno` on Unix. |
| `inet_pton` | Reads the text `source` as an address of the family `family` (`AF_INET` or `AF_INET6`) into `destination` (4 or 16 bytes). |
| `set_blocking` | Switches `s` between blocking and non-blocking mode and returns whether it worked. |
| `set_keepalive` | Turns TCP keep-alive probes on `s` on or off and returns whether it worked. |
| `socket` | The calls WASI does not have. |
| `socket_init` | Starts Winsock 2.2 and returns whether it is ready. |
| `to_string` | Formats an IPv4 endpoint as `address:port`, such as `127.0.0.1:8080`. |

The docs site also lists 1905 declarations that have no description.

---

Generated from [`stdlib/Socket/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Socket/module.jai) and its doc comments. Fix the source, not this page.
