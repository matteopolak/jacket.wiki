# Extensions/Tls

> **API reference:** [Extensions/Tls on the docs site](https://jacket.matteopolak.com/api/Extensions/Tls) has every declaration with its signature, examples and source link.

TLS 1.2 and 1.3 over Io readers and writers, on a bundled mbedTLS.

Fill in a `Tls_Config`, call `tls_config_init` once, then wrap an accepted or connected TCP
stream with `tls_connect` (client) or `tls_accept` (server). A `Tls_Stream` is also an
`Io.Reader` and `Io.Writer` (`reader_of`, `writer_of`), so code written for those, like Http,
runs over TLS unchanged.

Calls block the calling fiber inside `Io.io_run`, so `Io.with_deadline` limits them and
`Io.cancel` ends them. A stream belongs to one scheduler thread. Failures are returned, never
fatal: handshake calls give a `Tls_Error` (`error_text` makes a line of it), while `read` and
`write` give an `Io.Io_Error` and `last_error` the TLS reason.

A client verifies the server against the system's trusted roots unless `roots_pem` names
others, and matches the host name against the certificate's subject alternative names. A
stream is allocated by `tls_connect` or `tls_accept` and freed by `close`; `tls_config_free`
releases the config. WebAssembly has no sockets or fibers, so the module is not there.

The example runs a client and a server on loopback with throwaway test certificates, valid for
`localhost`. Never use them for anything else.

```jai
Io :: #import "Extensions/Io";

ROOT :: #string END
-----BEGIN CERTIFICATE-----
MIIBXzCCAQWgAwIBAgIBATAKBggqhkjOPQQDAjAWMRQwEgYDVQQDDAtKYWkgVGVz
dCBjYTAgFw0yMDAxMDEwMDAwMDBaGA8yMTIwMDEwMTAwMDAwMFowFjEUMBIGA1UE
AwwLSmFpIFRlc3QgY2EwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAAQD1LxitDVO
QKMsMsgSpdi5JldYih52cephbw9hiejFcmOH3zQJAkGrcEwyH4CzLFJKjhUKaT54
4UDSgerXHZBpo0IwQDAPBgNVHRMBAf8EBTADAQH/MA4GA1UdDwEB/wQEAwIBBjAd
BgNVHQ4EFgQUunX0563ngeQ6w8JsMUiqadFmd6YwCgYIKoZIzj0EAwIDSAAwRQIh
AI1Q4QwolbUZQxGjLzBltR4I6BPZLStohfpAiI20nwPRAiAjsRP061IzprBMR5JF
WnaWEW4Nf8JpkkFzPPaEp947tQ==
-----END CERTIFICATE-----
END

CERTIFICATE :: #string END
-----BEGIN CERTIFICATE-----
MIIBzDCCAXKgAwIBAgIBAzAKBggqhkjOPQQDAjAWMRQwEgYDVQQDDAtKYWkgVGVz
dCBjYTAgFw0yMDAxMDEwMDAwMDBaGA8yMTIwMDEwMTAwMDAwMFowFjEUMBIGA1UE
AwwLc2VydmVyLnRlc3QwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAAQC5kvwaJTy
O8qTdjNn9OgWvQ+QmLQDQDdzaUggjqJiooWHhj4peLTZFKWJHzwgZK3TRCnK9PXw
VYwzFQ5BLKq/o4GuMIGrMAkGA1UdEwQCMAAwDgYDVR0PAQH/BAQDAgWgMBMGA1Ud
JQQMMAoGCCsGAQUFBwMBMDkGA1UdEQQyMDCCCWxvY2FsaG9zdIILc2VydmVyLnRl
c3SHBH8AAAGHEAAAAAAAAAAAAAAAAAAAAAEwHQYDVR0OBBYEFIDVLb76eRrc3ond
VlB/e95+HlPnMB8GA1UdIwQYMBaAFLp19Oet54HkOsPCbDFIqmnRZnemMAoGCCqG
SM49BAMCA0gAMEUCIE3wJvrmLnn+L4DdTxS3SZyHLO5z/yT/dh7hyz1vGv5oAiEA
v9a4lUdydpygfLwCjF7DCb8AD9qcpTQOAj8cFauUUCs=
-----END CERTIFICATE-----
END

KEY :: #string END
-----BEGIN EC PRIVATE KEY-----
MHcCAQEEILAaHg0fuEMf2UFJprp01LKXf54EQN3Xb7zkKzdoIxK1oAoGCCqGSM49
AwEHoUQDQgAEAuZL8GiU8jvKk3YzZ/ToFr0PkJi0A0A3c2lIII6iYqKFh4Y+KXi0
2RSliR88IGSt00QpyvT18FWMMxUOQSyqvw==
-----END EC PRIVATE KEY-----
END

Echo :: struct {
    listener: Io.Tcp_Listener;
    config: *Tls_Config;
}

// The server: accept one connection, answer a read with the same bytes, then close.
echo_once :: (job: *Echo) {
    tcp, io_error := Io.accept(job.listener);
    assert(io_error == .NONE);

    stream, error := tls_accept(job.config, Io.reader_of(tcp), Io.writer_of(tcp));

    if error.kind != .NONE {
        Io.close(tcp);
        return;
    }

    buffer: [64] u8;
    count, read_error := read(stream, buffer);

    if read_error == .NONE write(stream, string.{ count, buffer.data });

    close(stream);
}

main :: () {
    Io.io_run(() {
        server: Tls_Config;
        server.certificate_chain_pem = CERTIFICATE;
        server.private_key_pem = KEY;
        assert(tls_config_init(*server).kind == .NONE);
        defer tls_config_free(*server);

        // A client trusts the system's roots unless told otherwise; this one trusts only the test authority that signed the certificate.
        client: Tls_Config;
        client.roots_pem = ROOT;
        assert(tls_config_init(*client).kind == .NONE);
        defer tls_config_free(*client);

        listener, listen_error := Io.tcp_listen("127.0.0.1:0");
        assert(listen_error == .NONE);
        defer Io.close(listener);

        job := Echo.{ listener = listener, config = *server };
        Io.spawn(echo_once, *job);

        address, _ := Io.local_address(listener);
        tcp, connect_error := Io.connect(address);
        assert(connect_error == .NONE);

        // The name is sent as SNI and checked against the certificate.
        stream, error := tls_connect(*client, Io.reader_of(tcp), Io.writer_of(tcp), "localhost");

        // On an error nothing is closed: the TCP connection is still the caller's.
        assert(error.kind == .NONE, "%", error_text(error));
        defer close(stream);

        assert(version(stream) == "TLSv1.3");

        write(stream, "ping");

        buffer: [64] u8;
        count, read_error := read(stream, buffer);

        assert(read_error == .NONE && string.{ count, buffer.data } == "ping");
    });
}
```

## Import

```jai
#import "Extensions/Tls";
```

## Types

| Name | Summary |
| --- | --- |
| `Cert_Chain_Para` | CERT_CHAIN_PARA up to `pftCacheResync`, the part every Windows version since Vista reads. |
| `Certificate_Names` | Slices into the DER the names were read from: they are valid as long as it is. |
| `Https_Policy_Data` | HTTPSPolicyCallbackData |
| `Tls_Config` | Zero-initialised, a config is a client that verifies servers against the system's roots. |
| `Tls_Error` | The sentence for people ("the certificate has expired") is kept inside the error in `detail_bytes`; read it with `detail(*error)` or print the whole error with `error_text`. |
| `Tls_Error_Kind` | What went wrong, in one value for everything the module does: a bad certificate in a config, a handshake that failed, a peer that is not who it says it is, a connection that broke. |
| `Tls_Key_Log_Proc` | Gets one line of the NSS key log format (no newline), such as `CLIENT_HANDSHAKE_TRAFFIC_SECRET <client random> <secret>`, in hex. |
| `Tls_Stream` | A TLS connection over any `Io.Reader` and `Io.Writer` pair. |
| `Tls_Verify_Proc` | Decides whether to trust a peer's certificate chain, instead of mbedTLS's own verification. |
| `Tls_Version` | A TLS protocol version, for `Tls_Config.min_version` and `max_version`: the range a client offers or a server accepts. |

## Constants

| Name | Summary |
| --- | --- |
| `BATCH_BYTES` | The library makes one record per call (up to 8 KiB of data); a write of more goes through several records into `out` and reaches the connection in one send, up to this much, instead of one send (and... |
| `ERR_NET_SEND_FAILED` | The library's own network codes (its sockets are not compiled in): what the BIO callbacks return when the Io call under them failed. |
| `ERR_SSL_WANT_READ` | What the library returns, by name (all negative). |
| `link_bcrypt` | mbedTLS's entropy source on Windows (BCryptGenRandom). |
| `link_ws2_32` | x509 name matching parses addresses with inet_pton. |
| `X509_BADCERT_EXPIRED` | mbedtls_x509_crt_verify's result bits. |

## Procedures

| Name | Summary |
| --- | --- |
| `alert_name` | The name of an alert description ("unknown_ca"), or "" for a number the module does not know. |
| `alpn_protocol` | The ALPN protocol both sides chose ("" when none was). |
| `can_accept` | Whether `tls_accept` works with this config: it was set up, and has a certificate and key. |
| `certificate_names` | Reads the names of the certificate in `der`. |
| `cipher_suite` | The cipher suite in use, by mbedTLS's name ("TLS1-3-AES-128-GCM-SHA256", "TLS-ECDHE-ECDSA-WITH-CHACHA20-POLY1305-SHA256"). |
| `close` | Ends the stream: sends close_notify (unless `now`, which does not wait and sends nothing) and closes the connection under it, which wakes fibers still waiting on it with `.CLOSED`. |
| `detail` | The sentence behind an error ("the certificate has expired"), or "". |
| `ended_without_close_notify` | Whether `reader` is a TLS stream's reader (from `reader_of`) whose connection ended without the peer's close_notify (`last_error(stream).kind == .TRUNCATED`). |
| `error_text` | One line for logs and messages: "certificate verification failed: the certificate has expired". |
| `free_certificate_names` | Releases the lists inside `names` (allocated with `context.allocator` by `certificate_names`) and resets it. |
| `last_error` | Why the last call that failed did (`.NONE` before any failure). |
| `peer_certificate_der` | The DER of the certificate the peer proved itself with (the first of its chain): the server's on a client stream, the client's on a server stream that asked for one. |
| `peer_certificate_signature_hash` | The hash the peer certificate's signature uses, by lower-case name: "md5", "sha1", "sha224", "sha256", "sha384" or "sha512". "" when there is no certificate or the algorithm names no hash (Ed25519... |
| `read` | Waits for data and reads what is there, up to `buffer.count` bytes. 0 is the end: the peer sent close_notify. |
| `reader_of` | The stream as an `Io.Reader`, for code written against readers (`Io.read_all`, the Http client). |
| `server_name` | The name a client asked for in its SNI extension, on a stream from `tls_accept` ("" if it sent none). |
| `system_verify` | Asks Security.framework whether `chain` (DER, the server's certificate first) is a valid chain for `server_name`. "" if it is, else why not. |
| `tls_accept` | Runs the server handshake. |
| `tls_config_detach` | Takes the setup out of a config and leaves the config freed (as after `tls_config_free`), so the setup can outlive the config while streams made from it are still open on other threads. |
| `tls_config_free` | Releases what `tls_config_init` built. |
| `tls_config_generation` | Which setup the config is in: every `tls_config_init` that succeeds gives a new number, and 0 means not set up. |
| `tls_config_init` | Parses the certificates and keys and builds the mbedTLS configurations. |
| `tls_connect` | Runs the client handshake over `reader` and `writer` and checks the server's certificate against `server_name` (which is also sent as the SNI name; "" sends none, and with `verify_name` off the name... |
| `tls_detached_free` | Frees a setup that `tls_config_detach` returned. |
| `version` | "TLSv1.3" or "TLSv1.2". |
| `wait_readable` | Waits until `read` would not have to wait for the network: decrypted bytes are waiting, or something has arrived (which may still be only part of a record). |
| `write` | Sends all of `bytes`. |
| `write_some` | Waits until the library has accepted at least one byte of `bytes` and sends it, together with the records of as many more bytes as fit in `BATCH_BYTES`; returns how many it took. |
| `writer_of` | The stream as an `Io.Writer`, for code written against writers. |

The docs site also lists 103 declarations that have no description.

---

Generated from [`stdlib/Extensions/Tls/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Tls/module.jai) and its doc comments. Fix the source, not this page.
