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
| `ifaddr` | The ifaddr structure contains information about one address of an interface. |
| `ifaddrs` | The `getifaddrs` function generates a linked list of these structures. |
| `ifconf` | Structure used in SIOCGIFCONF request. |
| `IFF` | Standard interface flags. |
| `ifmap` | Device mapping structure. |
| `ifreq` | Interface request structure used for socket ioctl's. |
| `ip6_mtuinfo` | IPv6 MTU information. |
| `ip_mreqn` | IPv4 multicast request with interface index. |
| `IPPORT` | Standard well-known ports. |
| `mmsghdr` | For `recvmmsg` and `sendmmsg`. |
| `sa_endpoints` | sockaddr endpoints |
| `sa_endpoints_t` | sockaddr endpoints |
| `sf_hdtr` | sendfile(2) header/trailer struct |
| `SHUT` | The directions `shutdown` can close: `RD` stops receiving, `WR` stops sending and `RDWR` closes both. |
| `so_np_extensions` | Structure to control non-portable Sockets extension to POSIX |
| `Socket` | A socket handle: Winsock's `SOCKET` here, an `s32` file descriptor on Unix. |
| `tcp6hdr` | TCP header. |
| `TCP_1` | Queue to repair, for `TCP_REPAIR_QUEUE`. |
| `tcp_ca_state` | Values for `tcpi_state`. |
| `tcp_repair_opt` | For socket repair options. |
| `tcp_repair_window` | For use with `TCP_REPAIR_WINDOW`. |
| `tcp_zerocopy_receive` | For use with `TCP_ZEROCOPY_RECEIVE`. |
| `tcphdr` | TCP header. |
| `WSAMSG` | **Fix:** WSAMSG originally lived in mswsock.h, newer SDKs moved it into a new ws2def.h. for now we keep it here. |

## Constants

| Name | Summary |
| --- | --- |
| `AF_ALG` | Algorithm sockets. |
| `AF_ASH` | Ash. |
| `AF_ATMPVC` | ATM PVCs. |
| `AF_ATMSVC` | ATM SVCs. |
| `AF_AX25` | Amateur Radio AX.25. |
| `AF_BLUETOOTH` | Bluetooth sockets. |
| `AF_BRIDGE` | Multiprotocol bridge. |
| `AF_CAIF` | CAIF sockets. |
| `AF_CAN` | Controller Area Network. |
| `AF_ECONET` | Acorn Econet. |
| `AF_FILE` | Local to host (pipes and file-domain). |
| `AF_IB` | Native InfiniBand address. |
| `AF_IEEE802154` | IEEE 802.15.4 sockets. |
| `AF_IUCV` | IUCV sockets. |
| `AF_KCM` | Kernel Connection Multiplexor. |
| `AF_KEY` | `PF_KEY` key management API. |
| `AF_LLC` | Linux LLC. |
| `AF_MPLS` | MPLS. |
| `AF_NETBEUI` | Reserved for 802.2LLC project. |
| `AF_NETROM` | Amateur radio NetROM. |
| `AF_NFC` | NFC sockets. |
| `AF_PACKET` | Packet family. |
| `AF_PHONET` | Phonet sockets. |
| `AF_PPPOX` | PPPoX sockets. |
| `AF_QIPCRTR` | Qualcomm IPC Router. |
| `AF_RDS` | RDS sockets. |
| `AF_ROSE` | Amateur Radio X.25 PLP. |
| `AF_RXRPC` | RxRPC sockets. |
| `AF_SECURITY` | Security callback pseudo AF. |
| `AF_SMC` | SMC sockets. |
| `AF_TIPC` | TIPC sockets. |
| `AF_VSOCK` | vSockets. |
| `AF_WANPIPE` | Wanpipe API sockets. |
| `AF_X25` | Reserved for X.25 project. |
| `AF_XDP` | XDP sockets. |
| `EAI_ALLDONE` | All requests done. |
| `EAI_CANCELED` | Request canceled. |
| `EAI_IDN_ENCODE` | IDN encoding failed. |
| `EAI_INPROGRESS` | Processing request in progress. |
| `EAI_INTR` | Interrupted by a signal. |
| `EAI_NOTCANCELED` | Request not canceled. |
| `FIONBIO` | Official Winsock2 FIONBIO encoding; the character literal form is incomplete. |
| `GAI_WAIT` | Lookup mode. |
| `INADDR_ALLSNOOPERS_GROUP` | 224.0.0.106 |
| `INVALID_SOCKET` | The value that stands for no socket. |
| `IP_OPTIONS` | options at `IPPROTO_IP` level |
| `IP_ORIGDSTADDR` | TProxy original addresses |
| `IP_PMTUDISC` | obsolete name? |
| `IP_PMTUDISC_DO` | Always DF. |
| `IP_PMTUDISC_DONT` | `IP_MTU_DISCOVER` arguments. |
| `IP_PMTUDISC_INTERFACE` | Always use interface mtu (ignores dst pmtu) but don't set DF flag. |
| `IP_PMTUDISC_OMIT` | Like `IP_PMTUDISC_INTERFACE` but allow packets to be fragmented. |
| `IP_PMTUDISC_PROBE` | Ignore dst pmtu. |
| `IP_PMTUDISC_WANT` | Use per route hints. |
| `IP_RECVORIGDSTADDR` | TProxy original addresses |
| `IP_ROUTER_ALERT` | bool |
| `IPV6_ADDR_PREFERENCES` | RFC5014. |
| `IPV6_ADDRFORM` | Options for use with `getsockopt` and `setsockopt` at the IPv6 level. |
| `IPV6_HOPOPTS` | options at `IPPROTO_IPV6` level |
| `IPV6_MINHOPCOUNT` | RFC5082. |
| `IPV6_PMTUDISC_DO` | Always DF. |
| `IPV6_PMTUDISC_DONT` | `IPV6_MTU_DISCOVER` values. |
| `IPV6_PMTUDISC_INTERFACE` | See `IP_PMTUDISC_INTERFACE`. |
| `IPV6_PMTUDISC_OMIT` | See `IP_PMTUDISC_OMIT`. |
| `IPV6_PMTUDISC_PROBE` | Ignore dst pmtu. |
| `IPV6_PMTUDISC_WANT` | Use per route hints. |
| `IPV6_RECVPKTINFO` | Advanced API (RFC3542) (1). |
| `NI_IDN` | Convert name from IDN format. |
| `PF_ALG` | Algorithm sockets. |
| `PF_ASH` | Ash. |
| `PF_ATMPVC` | ATM PVCs. |
| `PF_ATMSVC` | ATM SVCs. |
| `PF_AX25` | Amateur Radio AX.25. |
| `PF_BLUETOOTH` | Bluetooth sockets. |
| `PF_BRIDGE` | Multiprotocol bridge. |
| `PF_CAIF` | CAIF sockets. |
| `PF_CAN` | Controller Area Network. |
| `PF_ECONET` | Acorn Econet. |
| `PF_FILE` | Local to host (pipes and file-domain). |
| `PF_IB` | Native InfiniBand address. |
| `PF_IEEE802154` | IEEE 802.15.4 sockets. |
| `PF_IRDA` | IRDA sockets. |
| `PF_IUCV` | IUCV sockets. |
| `PF_KCM` | Kernel Connection Multiplexor. |
| `PF_LLC` | Linux LLC. |
| `PF_MPLS` | MPLS. |
| `PF_NETBEUI` | Reserved for 802.2LLC project. |
| `PF_NETROM` | Amateur radio NetROM. |
| `PF_NFC` | NFC sockets. |
| `PF_PACKET` | Packet family. |
| `PF_PHONET` | Phonet sockets. |
| `PF_PPPOX` | PPPoX sockets. |
| `PF_QIPCRTR` | Qualcomm IPC Router. |
| `PF_RDS` | RDS sockets. |
| `PF_ROSE` | Amateur Radio X.25 PLP. |
| `PF_RXRPC` | RxRPC sockets. |
| `PF_SECURITY` | Security callback pseudo AF. |
| `PF_SMC` | SMC sockets. |
| `PF_TIPC` | TIPC sockets. |
| `PF_VSOCK` | vSockets. |
| `PF_WANPIPE` | Wanpipe API sockets. |
| `PF_X25` | Reserved for X.25 project. |
| `PF_XDP` | XDP sockets. |
| `SO_ATTACH_FILTER` | Socket filtering |
| `SO_GET_FILTER` | Socket filtering |
| `SO_NOFCS` | Instruct lower device to use last 4-bytes of skb data as FCS |
| `SO_SECURITY_AUTHENTICATION` | Security levels - as per NRL IPv6 - don't actually do anything |
| `SOCKET_ERROR` | The value a socket call returns when it fails. |
| `SOCKET_UNSUPPORTED` | The error every call that cannot exist on WASI reports. |
| `SOCKET_WOULDBLOCK` | The error `get_last_socket_error()` gives when a non-blocking call has nothing to do yet. |
| `SOL_AAL` | ATM Adaption Layer (packet level). |
| `SOL_ATM` | ATM layer (cell level). |
| `SOL_RAW` | Socket level values. |
| `SOL_TCP` | TCP level |
| `SOL_UDP` | sockopt level for UDP |
| `TCP_CC_INFO` | Get Congestion Control (optional) info. |
| `TCP_CM_INQ` | Notify bytes available to read as a cmsg on read. |
| `TCP_CONGESTION` | Congestion control algorithm. |
| `TCP_COOKIE_IN_ALWAYS` | Discard SYN without cookie |
| `TCP_COOKIE_MAX` | 128-bits |
| `TCP_COOKIE_MIN` | 64-bits |
| `TCP_COOKIE_OUT_NEVER` | Prohibit outgoing cookies, supercedes everything. |
| `TCP_COOKIE_TRANSACTIONS` | TCP Cookie Transactions |
| `TCP_CORK` | Control sending of partial frames |
| `TCP_DEFER_ACCEPT` | Wake up listener only when data arrive |
| `TCP_EXPEDITED_1122` | `TCP_NODELAY` is in winsock.h and winsock2.h |
| `TCP_FASTOPEN_CONNECT` | Attempt FastOpen with connect. |
| `TCP_FASTOPEN_KEY` | Set the key for Fast Open (cookie). |
| `TCP_FASTOPEN_NO_COOKIE` | Enable TFO without a TFO cookie. |
| `TCP_INFO` | Information about this connection. |
| `TCP_INQ` | Notify bytes available to read as a cmsg on read. |
| `TCP_LINGER2` | Life time of orphaned FIN-WAIT-2 state |
| `TCP_MD5SIG` | TCP MD5 Signature (RFC2385) |
| `TCP_MD5SIG_EXT` | TCP MD5 Signature with extensions. |
| `TCP_MD5SIG_FLAG_PREFIX` | Address prefix length. |
| `TCP_MD5SIG_MAXKEYLEN` | For `TCP_MD5SIG` socket option. |
| `TCP_MSS_DEFAULT` | IPv4 (RFC1122, RFC2581) |
| `TCP_MSS_DESIRED` | IPv6 (tunneled), EDNS0 (RFC3226) |
| `TCP_QUEUE_SEQ` | Set sequence number of repaired queue. |
| `TCP_QUICKACK` | Bock/reenable quick ACKs. |
| `TCP_REPAIR` | TCP sock is under repair right now |
| `TCP_REPAIR_OPTIONS` | Repair TCP connection options |
| `TCP_REPAIR_QUEUE` | Set TCP queue to repair |
| `TCP_REPAIR_WINDOW` | Get/set window parameters. |
| `TCP_S_DATA_IN` | Was data received? |
| `TCP_S_DATA_OUT` | Was data sent? |
| `TCP_SAVE_SYN` | Record SYN headers for new connections. |
| `TCP_SAVED_SYN` | Get SYN headers recorded for connection. |
| `TCP_SYNCNT` | Number of SYN retransmits |
| `TCP_THIN_DUPACK` | Fast retrans. after 1 dupack |
| `TCP_THIN_LINEAR_TIMEOUTS` | Use linear timeouts for thin streams |
| `TCP_TIMESTAMP` | TCP time stamp |
| `TCP_TX_DELAY` | Delay outgoing packets by XX usec. |
| `TCP_ULP` | Attach a ULP to a TCP connection. |
| `TCP_USER_TIMEOUT` | How long for loss retry before timeout |
| `TCP_WINDOW_CLAMP` | Bound advertised window |
| `TCPI_OPT_ECN` | ECN was negociated at TCP session init |
| `TCPI_OPT_ECN_SEEN` | we received at least one packet with ECT |
| `TCPI_OPT_SYN_DATA` | SYN-ACK acked data in SYN sent or rcvd |

## Procedures

| Name | Summary |
| --- | --- |
| `__h_errno_location` | Function to get address of global `h_errno` variable. |
| `accept` | Takes the next pending connection from the listening socket `s` and returns it with the peer's IPv4 address. |
| `accept4` | Similar to 'accept' but takes an additional parameter to specify flags. |
| `accept_v6` | The IPv6 form of `accept`: takes the next pending connection from `s` and returns it with the peer's IPv6 address. |
| `append_address` | Appends an IPv4 address to `builder` as dotted decimal, such as `127.0.0.1`. |
| `bind` | Binds `s` to a numeric address written as text and a port, and returns 0 on success. |
| `bindresvport` | Bind socket to a privileged IP port. |
| `close_and_reset` | Closes the socket `s` points to and sets it to `INVALID_SOCKET`. |
| `CMSG_ALIGN` | Rounds `size` up to the alignment of control message data: 4 bytes on macOS, the size of a pointer elsewhere (`size_t` in C: 8 bytes on 64-bit CPUs, 4 on i686 and armv7). |
| `CMSG_DATA` | Returns the payload of control message `cmsg`: the first byte after its header, rounded up to the platform's alignment. |
| `CMSG_FIRSTHDR` | Returns the first control message of `message`, or null when its control buffer is smaller than one header. |
| `CMSG_LEN` | The value for a control message's `cmsg_len` when its payload is `size` bytes: the aligned header plus `size`, without padding after the payload. |
| `CMSG_SIZE` | The buffer space one control message with a `size`-byte payload needs: the aligned header plus the aligned payload. |
| `connect` | Open a connection on socket FD to peer at ADDR (which LEN bytes long). |
| `endhostent` | Close host data base files and clear `stay open` flag. |
| `endnetent` | Close network data base files and clear `stay open` flag. |
| `endnetgrent` | Free all space allocated by previous `setnetgrent` call. |
| `endprotoent` | Close protocol data base files and clear `stay open` flag. |
| `endservent` | Close service data base files and clear `stay open` flag. |
| `FD_CLR` | Removes `fd` from `set`, shifting the later sockets down. |
| `FD_ISSET` | Returns nonzero when `fd` is in `set` and 0 when it is not. |
| `FD_SET` | Adds `fd` to `set`. |
| `freeaddrinfo` | Free `addrinfo` structure AI including associated storage. |
| `freeifaddrs` | Reclaim the storage allocated by a previous `getifaddrs` call. |
| `gai_strerror` | Convert error return from `getaddrinfo` to a string. |
| `get_last_socket_error` | The error code of the last failed socket call on this thread: `WSAGetLastError` on Windows, `errno` on Unix. |
| `getaddrinfo` | Translate name of a service location and/or a service name to set of socket addresses. |
| `gethostbyaddr` | Return entry from host data base which address match ADDR with length LEN and type TYPE. |
| `gethostbyname` | Return entry from host data base for host with NAME. |
| `gethostbyname2` | Return entry from host data base for host with NAME. |
| `gethostent` | Get next entry from host data base file. |
| `gethostent_r` | Reentrant versions of the functions above. |
| `getifaddrs` | Create a linked list of `struct ifaddrs` structures, one for each network interface on the host machine. |
| `getipv4sourcefilter` | Get IPv4 source filter. |
| `getnameinfo` | Translate a socket address to a location and service name. |
| `getnetbyaddr` | Return entry from network data base which address match NET and type TYPE. |
| `getnetbyname` | Return entry from network data base for network with NAME. |
| `getnetent` | Get next entry from network data base file. |
| `getnetent_r` | Reentrant versions of the functions above. |
| `getnetgrent` | Get next member of netgroup established by last `setnetgrent` call and return pointers to elements in HOSTP, USERP, and DOMAINP. |
| `getnetgrent_r` | Reentrant version of `getnetgrent` where result is placed in BUFFER. |
| `getpeername` | Put the address of the peer connected to socket FD into *ADDR (which is *LEN bytes long), and its actual length into *LEN. |
| `getprotobyname` | Return entry from protocol data base for network with NAME. |
| `getprotobynumber` | Return entry from protocol data base which number is PROTO. |
| `getprotoent` | Get next entry from protocol data base file. |
| `getprotoent_r` | Reentrant versions of the functions above. |
| `getservbyname` | Return entry from network data base for network with NAME and protocol PROTO. |
| `getservbyport` | Return entry from service data base which matches port PORT and protocol PROTO. |
| `getservent` | Get next entry from service data base file. |
| `getservent_r` | Reentrant versions of the functions above. |
| `getsockname` | Put the local address of FD into *ADDR and its length in *LEN. |
| `getsourcefilter` | Get source filter. |
| `herror` | Print error indicated by `h_errno` variable on standard error. |
| `hstrerror` | Return string associated with error `ERR_NUM`. |
| `if_freenameindex` | Free the data returned from `if_nameindex`. |
| `if_nameindex_` | Return a list of all interfaces and their indices. |
| `if_nametoindex` | Convert an interface name to an index, and vice versa. |
| `inet6_opt_init` | Hop-by-Hop and Destination Options Processing (RFC 3542). |
| `inet6_option_space` | Obsolete hop-by-hop and Destination Options Processing (RFC 2292). |
| `inet6_rth_space` | Routing Header Option (RFC 3542). |
| `inet_addr` | Convert Internet host address from numbers-and-dots notation in CP into binary data in network byte order. |
| `inet_aton` | Convert Internet host address from numbers-and-dots notation in CP into binary data and store the result in the structure INP. |
| `inet_lnaof` | Return the local host address part of the Internet address in IN_sockets. |
| `inet_makeaddr` | Make Internet host address in network byte order by combining the network number NET with the local address HOST. |
| `inet_net_ntop` | Convert network number for interface type AF in buffer starting at CP to presentation format. |
| `inet_net_pton` | Convert network number for interface type AF from presentation in buffer starting at CP to network format and store result int buffer starting at BUF of size LEN. |
| `inet_neta` | Format a network number NET into presentation format and place result in buffer starting at BUF with length of LEN bytes. |
| `inet_netof` | Return network number part of the Internet address IN_sockets. |
| `inet_network` | Extract the network number in network byte order from the address in numbers-and-dots natation starting at CP. |
| `inet_nsap_addr` | Convert ASCII representation in hexadecimal form of the Internet address to binary form and place result in buffer of length LEN starting at BUF. |
| `inet_nsap_ntoa` | Convert internet address in binary form in LEN bytes starting at CP a presentation form and place result in BUF. |
| `inet_ntoa` | Convert Internet number in IN_sockets to ASCII representation. |
| `inet_ntop` | Convert a Internet address in binary network format for interface type AF in buffer starting at CP to presentation form and place result in buffer of length LEN astarting at BUF. |
| `inet_pton` | Reads the text `source` as an address of the family `family` (`AF_INET` or `AF_INET6`) into `destination` (4 or 16 bytes). |
| `innetgr` | Test whether NETGROUP contains the triple (HOST,USER,DOMAIN). |
| `iruserok` | Check whether user REMUSER on system indicated by IPv4 address RADDR is allowed to login as LOCUSER. |
| `iruserok_af` | This is the equivalent function where the pfamiliy if the address pointed to by RADDR is determined by the value of AF. |
| `isfdtype` | FDTYPE is `S_IFSOCK` or another `S_IF`* macro defined in <sys/stat.h>; returns 1 if FD is open on an object of the indicated type, 0 if not, or -1 for errors (setting errno). |
| `listen` | Prepare to accept connections on socket FD. |
| `ntohl` | Functions to convert between host and network byte order. |
| `rcmd` | Call `rshd` at port RPORT on remote machine *AHOST to execute CMD. |
| `rcmd_af` | This is the equivalent function where the protocol can be selected and which therefore can be used for IPv6. |
| `recv` | Read N bytes into BUF from socket FD. |
| `recvfrom` | Read N bytes into BUF through socket FD. |
| `rexec` | Call `rexecd` at port RPORT on remote machine *AHOST to execute CMD. |
| `rexec_af` | This is the equivalent function where the protocol can be selected and which therefore can be used for IPv6. |
| `rresvport` | Try to allocate reserved port, returning a descriptor for a socket opened at this port or -1 if unsuccessful. |
| `rresvport_af` | This is the equivalent function where the protocol can be selected and which therefore can be used for IPv6. |
| `ruserok` | Check whether user REMUSER on system RHOST is allowed to login as LOCUSER. |
| `ruserok_af` | This is the equivalent function where the protocol can be selected and which therefore can be used for IPv6. |
| `send` | Send N bytes of BUF to socket FD. |
| `sendto` | Send N bytes of BUF on socket FD to peer at address ADDR (which is `ADDR_LEN` bytes long). |
| `set_blocking` | Switches `s` between blocking and non-blocking mode and returns whether it worked. |
| `set_keepalive` | Turns TCP keep-alive probes on `s` on or off and returns whether it worked. |
| `sethostent` | Open host data base files and mark them as staying open even after a later search if `STAY_OPEN` is non-zero. |
| `setipv4sourcefilter` | Set IPv4 source filter. |
| `setnetent` | Open network data base files and mark them as staying open even after a later search if `STAY_OPEN` is non-zero. |
| `setnetgrent` | Establish network group NETGROUP for enumeration. |
| `setprotoent` | Open protocol data base files and mark them as staying open even after a later search if `STAY_OPEN` is non-zero. |
| `setservent` | Open service data base files and mark them as staying open even after a later search if `STAY_OPEN` is non-zero. |
| `setsourcefilter` | Set source filter. |
| `shutdown` | Shut down all or part of the connection open on socket FD. |
| `sockatmark` | Determine whether socket is at a out-of-band mark. |
| `socket` | The calls WASI does not have. |
| `socket_init` | Starts Winsock 2.2 and returns whether it is ready. |
| `socketpair` | Create two new sockets, of type TYPE in domain DOMAIN and using protocol PROTOCOL, which are connected to each other, and put file descriptors for them in FDS[0] and FDS[1]. |
| `to_string` | Formats an IPv4 endpoint as `address:port`, such as `127.0.0.1:8080`. |

The docs site also lists 1660 declarations that have no description.

---

Generated from [`stdlib/Socket/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Socket/module.jai) and its doc comments.
