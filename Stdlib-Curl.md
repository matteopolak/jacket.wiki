# Curl

> **API reference:** [Curl on the docs site](https://jacket.matteopolak.com/api/Curl) has every declaration with its signature, examples and source link.

Bindings for the system libcurl, the C library for URL transfers (HTTP, SMTP, FTP and many more).

This module is the C API as it stands: `curl_easy_init`, `curl_easy_setopt`, `curl_easy_perform` and the rest keep their
C names, arguments and results, with `CURLcode` and the option enums as Jai enums. Nothing is wrapped, so the C rules
apply: a handle from `curl_easy_init` is released with `curl_easy_cleanup`, strings handed to libcurl must be
NUL-terminated (`temp_c_string`), `curl_global_init` runs once per program before the first handle is made, and
every transfer function blocks until the transfer is over unless the multi interface is used. Failure is a `CURLcode`
other than `.OK`, and `curl_easy_strerror` turns it into text. The libcurl shared library has to be installed on the
machine that runs the program; it is not part of the toolchain. `Mail` is built on this module, and `Extensions/Http`
is the HTTP client that needs no C library.

```jai,no_run
curl_global_init(0);

easy := curl_easy_init();
assert(easy != null);
defer curl_easy_cleanup(easy);

curl_easy_setopt(easy, .URL, temp_c_string("https://example.com/"));
code := curl_easy_perform(easy);

if code != .OK print("transfer failed: %\n", to_string(curl_easy_strerror(code)));
```

## Import

```jai
#import "Curl";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `LINUX_USE_SYSTEM_LIBRARY` | `false` | Accepted so a program that asks for the system libcurl on Linux compiles. This module links the system libcurl on every platform, so the value changes nothing. |

## Types

| Name | Summary |
| --- | --- |
| `curl_certinfo` | info about the certificate chain, for SSL backends that support it. |
| `curl_chunk_bgn_callback` | if splitting of data transfer is enabled, this callback is called before download of an individual chunk started. |
| `curl_chunk_end_callback` | If splitting of data transfer is enabled this callback is called after download of an individual chunk finished. |
| `curl_conv_callback` | This prototype applies to all conversion callbacks |
| `curl_easyoption` | The `CURLOPTTYPE_*` id ranges can still be used to figure out what type/size to use for `curl_easy_setopt` for the given id |
| `curl_fileinfo` | Information about a single file, used when doing FTP wildcard matching |
| `curl_fnmatch_callback` | callback type for wildcard downloading pattern matching. |
| `curl_formget_callback` | callback function for `curl_formget` The void *arg pointer is the one passed as second argument to `curl_formget`. |
| `curl_forms` | structure to be used as parameter for `CURLFORM_ARRAY` |
| `curl_infotype` | the kind of data that is passed to `information_callback` |
| `curl_khmatch` | this is the set of status codes pass in to the callback |
| `curl_khstat` | this is the set of return values expected from the `curl_sshkeycallback` callback |
| `curl_lock_access` | Different lock access types |
| `curl_lock_data` | Different data locks for a single share |
| `curl_malloc_callback` | The following typedef's are signatures of malloc, free, realloc, strdup and calloc respectively. |
| `curl_multi_timer_callback` | Name: `curl_multi_timer_callback` |
| `curl_notify_callback` | Callback to install via `CURLMOPT_NOTIFYFUNCTION`. |
| `curl_prereq_callback` | This is the `CURLOPT_PREREQFUNCTION` callback prototype. |
| `curl_progress_callback` | This is the `CURLOPT_PROGRESSFUNCTION` callback prototype. |
| `curl_resolver_start_callback` | This callback is called when a new resolver request is made |
| `curl_slist` | linked-list structure for the `CURLOPT_QUOTE` option (and other) |
| `curl_ssl_backend` | NAME `curl_global_sslset` |
| `curl_sslbackend` | enum for the different supported SSL backends |
| `curl_ssls_export_cb` | This is the `curl_ssls_export_cb` callback prototype. |
| `curl_tlssessioninfo` | Information about the SSL library used and the respective internal SSL handle, which can be used to obtain further information regarding the connection. |
| `curl_xferinfo_callback` | This is the `CURLOPT_XFERINFOFUNCTION` callback prototype. |
| `CURLcode` | All possible error codes from all sorts of curl functions. |
| `curlfiletype` | enumeration of file types |
| `CURLFORMcode` | use this for multipart formpost building Returns code for `curl_formadd` |
| `CURLoption` | All `CURLOPT_*` values. |
| `CURLproxycode` | Proxy error codes. |
| `CURLUcode` | the error codes for the URL API |
| `CURLversion` | Structures for querying information about the curl library at runtime. |

## Constants

| Name | Summary |
| --- | --- |
| `CURL_BLOB_COPY` | tell libcurl to copy the data |
| `CURL_BLOB_NOCOPY` | tell libcurl to NOT copy the data |
| `CURL_CHUNK_BGN_FUNC_FAIL` | tell the lib to end the task |
| `CURL_CHUNK_BGN_FUNC_OK` | return codes for `CURLOPT_CHUNK_BGN_FUNCTION` |
| `CURL_CHUNK_BGN_FUNC_SKIP` | skip this chunk over |
| `CURL_CHUNK_END_FUNC_FAIL` | tell the lib to end the task |
| `CURL_CHUNK_END_FUNC_OK` | return codes for `CURLOPT_CHUNK_END_FUNCTION` |
| `CURL_FNMATCHFUNC_FAIL` | an error occurred |
| `CURL_FNMATCHFUNC_MATCH` | string corresponds to the pattern |
| `CURL_FNMATCHFUNC_NOMATCH` | pattern does not match the string |
| `CURL_GLOBAL_SSL` | no purpose since 7.57.0 |
| `CURL_GLOBAL_WIN32` | for compatibility |
| `CURL_HET_DEFAULT` | The default connection attempt delay in milliseconds for happy eyeballs. |
| `CURL_HTTP_VERSION_1_0` | please use HTTP 1.0 in the request |
| `CURL_HTTP_VERSION_1_1` | please use HTTP 1.1 in the request |
| `CURL_HTTP_VERSION_2` | Convenience definition simple because the name of the version is HTTP/2 and not 2.0. |
| `CURL_HTTP_VERSION_2_0` | please use HTTP 2 in the request |
| `CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE` | please use HTTP 2 without HTTP/1.1 Upgrade |
| `CURL_HTTP_VERSION_2TLS` | use version 2 for HTTPS, version 1.1 for HTTP |
| `CURL_HTTP_VERSION_3` | Use HTTP/3, fallback to HTTP/2 or HTTP/1 if needed. |
| `CURL_HTTP_VERSION_3ONLY` | Use HTTP/3 without fallback. |
| `CURL_HTTP_VERSION_LAST` | *ILLEGAL* http version |
| `CURL_HTTP_VERSION_NONE` | setting this means we do not care, and that we would like the library to choose the best possible for us! |
| `CURL_HTTPPOST_BUFFER` | upload file from buffer |
| `CURL_HTTPPOST_CALLBACK` | upload file contents by using the regular read callback to get the data and pass the given pointer as custom pointer |
| `CURL_HTTPPOST_FILENAME` | specified content is a filename |
| `CURL_HTTPPOST_LARGE` | use size in 'contentlen', added in 7.46.0 |
| `CURL_HTTPPOST_PTRBUFFER` | upload file from pointer contents |
| `CURL_HTTPPOST_PTRCONTENTS` | contents is only stored pointer do not free in formfree |
| `CURL_HTTPPOST_PTRNAME` | name is only stored pointer do not free in formfree |
| `CURL_HTTPPOST_READFILE` | specified content is a filename |
| `CURL_IPRESOLVE_V4` | uses only IPv4 addresses/connections |
| `CURL_IPRESOLVE_V6` | uses only IPv6 addresses/connections |
| `CURL_IPRESOLVE_WHATEVER` | default, uses addresses to all IP versions that your system allows |
| `CURL_MAX_HTTP_HEADER` | The only reason to have a max limit for this is to avoid the risk of a bad server feeding libcurl with a never-ending header that causes reallocs infinitely |
| `CURL_MAX_READ_SIZE` | The maximum receive buffer size configurable via `CURLOPT_BUFFERSIZE`. |
| `CURL_MAX_WRITE_SIZE` | Tests have proven that 20K is a bad buffer size for uploads on Windows, while 16K for some odd reason performed a lot better. |
| `CURL_NETRC_IGNORED` | The .netrc is never read. |
| `CURL_NETRC_OPTIONAL` | A user:password in the URL is preferred to one in the .netrc. |
| `CURL_NETRC_REQUIRED` | A user:password in the URL is ignored. |
| `CURL_PREREQFUNC_ABORT` | Return code for when the pre-request callback wants to abort the request |
| `CURL_PREREQFUNC_OK` | Return code for when the pre-request callback has terminated without any errors |
| `CURL_PROGRESSFUNC_CONTINUE` | This is a return code for the progress callback that, when returned, signals libcurl to continue executing the default progress function |
| `CURL_READFUNC_ABORT` | This is a return code for the read callback that, when returned, signals libcurl to immediately abort the current transfer. |
| `CURL_READFUNC_PAUSE` | This is a return code for the read callback that, when returned, signals libcurl to pause sending data on the current transfer. |
| `CURL_REDIR_GET_ALL` | symbols to use with `CURLOPT_POSTREDIR`. |
| `CURL_RTSPREQ_LAST` | not used |
| `CURL_RTSPREQ_NONE` | Public API enums for RTSP requests |
| `CURL_SEEKFUNC_CANTSEEK` | tell libcurl seeking cannot be done, so libcurl might try other means instead |
| `CURL_SEEKFUNC_FAIL` | fail the entire transfer |
| `CURL_SEEKFUNC_OK` | These are the return codes for the seek callbacks |
| `CURL_SOCKOPT_ERROR` | causes libcurl to abort and return `CURLE_ABORTED_BY_CALLBACK` |
| `CURL_SOCKOPT_OK` | The return code from the `sockopt_callback` can signal information back to libcurl: |
| `CURL_SSLVERSION_LAST` | never use, keep last |
| `CURL_SSLVERSION_MAX_LAST` | never use, keep last |
| `CURL_SSLVERSION_TLSv1` | TLS 1.x |
| `CURL_TRAILERFUNC_ABORT` | Return code for when was an error in the trailing header's list and we want to abort the request |
| `CURL_TRAILERFUNC_OK` | Return code for when the trailing headers' callback has terminated without any errors |
| `CURL_UPKEEP_INTERVAL_DEFAULT` | The default connection upkeep interval in milliseconds. |
| `CURL_VERSION_ALTSVC` | Alt-Svc handling built-in |
| `CURL_VERSION_ASYNCHDNS` | Asynchronous DNS resolves |
| `CURL_VERSION_BROTLI` | Brotli features are present. |
| `CURL_VERSION_CONV` | Character conversions supported |
| `CURL_VERSION_CURLDEBUG` | Debug memory tracking supported (deprecated) |
| `CURL_VERSION_DEBUG` | Built with debug capabilities |
| `CURL_VERSION_GSASL` | libgsasl is supported |
| `CURL_VERSION_GSSAPI` | Built against a GSS-API library |
| `CURL_VERSION_GSSNEGOTIATE` | Negotiate auth is supported (deprecated) |
| `CURL_VERSION_HSTS` | HSTS is supported |
| `CURL_VERSION_HTTP2` | HTTP2 support built-in |
| `CURL_VERSION_HTTP3` | HTTP3 support built-in |
| `CURL_VERSION_HTTPS_PROXY` | HTTPS-proxy support built-in |
| `CURL_VERSION_IDN` | Internationized Domain Names are supported |
| `CURL_VERSION_IPV6` | IPv6-enabled |
| `CURL_VERSION_KERBEROS4` | Kerberos V4 auth is supported (deprecated) |
| `CURL_VERSION_KERBEROS5` | Kerberos V5 auth is supported |
| `CURL_VERSION_LARGEFILE` | Supports files larger than 2GB |
| `CURL_VERSION_LIBZ` | libz features are present |
| `CURL_VERSION_MULTI_SSL` | Multiple SSL backends available |
| `CURL_VERSION_NTLM` | NTLM auth is supported |
| `CURL_VERSION_NTLM_WB` | NTLM delegation to winbind helper is supported |
| `CURL_VERSION_PSL` | Mozilla's Public Suffix List, used for cookie domain verification |
| `CURL_VERSION_SPNEGO` | SPNEGO auth is supported |
| `CURL_VERSION_SSL` | SSL options are present |
| `CURL_VERSION_SSPI` | Built against Windows SSPI |
| `CURL_VERSION_THREADSAFE` | libcurl API is thread-safe |
| `CURL_VERSION_TLSAUTH_SRP` | TLS-SRP auth is supported |
| `CURL_VERSION_UNICODE` | Unicode support on Windows |
| `CURL_VERSION_UNIX_SOCKETS` | Unix domain sockets support |
| `CURL_VERSION_ZSTD` | zstd features are present |
| `CURL_WRITEFUNC_ERROR` | This is a magic return code for the write callback that, when returned, signals an error from the callback. |
| `CURL_WRITEFUNC_PAUSE` | This is a magic return code for the write callback that, when returned, signals libcurl to pause receiving on the current transfer. |
| `CURL_ZERO_TERMINATED` | Special `size_t` value signaling a null-terminated string. |
| `CURLALTSVC_READONLYFILE` | `CURLALTSVC_*` are bits for the `CURLOPT_ALTSVC_CTRL` option |
| `CURLAUTH_GSSAPI` | Used for `CURLOPT_SOCKS5_AUTH` to stay terminologically correct |
| `CURLAUTH_GSSNEGOTIATE` | Deprecated since the advent of `CURLAUTH_NEGOTIATE` |
| `CURLAUTH_NONE` | Bitmasks for `CURLOPT_HTTPAUTH` and `CURLOPT_PROXYAUTH` options: |
| `CURLAUTH_NTLM_WB` | functionality removed since 8.8.0 |
| `CURLE_ALREADY_COMPLETE` | This was the error code 50 in 7.7.3 and a few earlier versions, this is no longer used by libcurl but is instead #defined here only to not make programs break |
| `CURLE_FTP_CANT_RECONNECT` | Previously obsolete error code reused in 7.38.0 |
| `CURLE_FTP_USER_PASSWORD_INCORRECT` | Previously obsolete error codes reused in 7.24.0 |
| `CURLE_FUNCTION_NOT_FOUND` | removed in 7.53.0 |
| `CURLE_HTTP_POST_ERROR` | removed in 7.56.0 |
| `CURLE_OBSOLETE` | no one should be using this! |
| `CURLE_OBSOLETE10` | Previously obsolete error codes reused in 7.24.0 |
| `CURLE_OBSOLETE16` | Previously obsolete error code reused in 7.38.0 |
| `CURLE_OPERATION_TIMEOUTED` | The following were added earlier |
| `CURLE_SSL_CACERT` | The following were added in 7.62.0 |
| `CURLE_SSL_PEER_CERTIFICATE` | The following were added in 7.17.1 These are scheduled to disappear by 2009 |
| `CURLE_TELNET_OPTION_SYNTAX` | Added for 7.78.0 |
| `CURLE_UNKNOWN_TELNET_OPTION` | The following were added in 7.21.5, April 2011 |
| `CURLFOLLOW_ALL` | generic follow redirects |
| `CURLFOLLOW_FIRSTONLY` | Only use the custom method in the first request, always reset in the next |
| `CURLFOLLOW_OBEYCODE` | Do not use the custom method in the follow-up request if the HTTP code instructs so (301, 302, 303). |
| `CURLFTP_CREATE_DIR` | (FTP/SFTP) if CWD fails, try MKD and then CWD again if MKD succeeded, for SFTP this does similar magic |
| `CURLFTP_CREATE_DIR_NONE` | do NOT create missing dirs! |
| `CURLFTP_CREATE_DIR_RETRY` | (FTP only) if CWD fails, try MKD and then CWD again even if MKD failed! |
| `CURLFTPAUTH_DEFAULT` | let libcurl decide |
| `CURLFTPAUTH_SSL` | use "AUTH SSL" |
| `CURLFTPAUTH_TLS` | use "AUTH TLS" |
| `CURLFTPMETHOD_DEFAULT` | let libcurl pick |
| `CURLFTPMETHOD_MULTICWD` | single CWD operation for each path part |
| `CURLFTPMETHOD_NOCWD` | no CWD at all |
| `CURLFTPMETHOD_SINGLECWD` | one CWD to full dir, then work on file |
| `CURLFTPSSL_ALL` | SSL for all communication or fail |
| `CURLFTPSSL_CCC_ACTIVE` | Initiate the shutdown |
| `CURLFTPSSL_CCC_NONE` | do not send CCC |
| `CURLFTPSSL_CCC_PASSIVE` | Let the server initiate the shutdown |
| `CURLFTPSSL_CONTROL` | SSL for the control connection or fail |
| `CURLFTPSSL_NONE` | Backwards compatibility with older names These are scheduled to disappear by 2009 |
| `CURLFTPSSL_TRY` | try using SSL, proceed anyway otherwise |
| `CURLGSSAPI_DELEGATION_FLAG` | delegate always |
| `CURLGSSAPI_DELEGATION_NONE` | no delegation (default) |
| `CURLGSSAPI_DELEGATION_POLICY_FLAG` | if permitted by policy |
| `CURLHEADER_UNIFIED` | bitmask defines for `CURLOPT_HEADEROPT` |
| `CURLHSTS_ENABLE` | `CURLHSTS_*` are bits for the `CURLOPT_HSTS` option |
| `CURLHTTPSIG_NONE` | constants for `CURLOPT_HTTPSIG_ALGORITHM` |
| `CURLINFO_HTTP_CODE` | `CURLINFO_RESPONSE_CODE` is the new name for the option previously known as `CURLINFO_HTTP_CODE` |
| `CURLINFO_PTR` | same as SLIST |
| `CURLMIMEOPT_FORMESCAPE` | Use backslash-escaping for forms |
| `CURLOPT_ENCODING` | compatibility with older names |
| `CURLOPT_FILE` | name changed in 7.9.7 |
| `CURLOPT_INFILE` | name changed in 7.9.7 |
| `CURLOPT_MAIL_RCPT_ALLLOWFAILS` | Added in 8.2.0 |
| `CURLOPT_POST301` | This was added in version 7.19.1 |
| `CURLOPT_PROGRESSDATA` | Data passed to the `CURLOPT_PROGRESSFUNCTION` and `CURLOPT_XFERINFOFUNCTION` callbacks |
| `CURLOPT_RTSPHEADER` | Convenient "aliases" |
| `CURLOPT_SSLCERTPASSWD` | The following were added earlier |
| `CURLOPT_SSLKEYPASSWD` | The following were added in 7.17.0 |
| `CURLOPT_WRITEINFO` | Since long deprecated options with no code in the lib that does anything with them. |
| `CURLOPTTYPE_CBPOINT` | 'void *' argument passed untouched to callback |
| `CURLOPTTYPE_LONG` | long may be 32 or 64 bits, but we should never depend on anything else but 32 |
| `CURLOPTTYPE_SLISTPOINT` | 'struct `curl_slist` *' argument |
| `CURLOPTTYPE_STRINGPOINT` | 'char *' argument to a string with a null-terminator |
| `CURLOPTTYPE_VALUES` | 'long' argument with a set of values/bitmask |
| `CURLPROTO_ALL` | old-style enable "everything" |
| `CURLPROTO_HTTP` | The CURLPROTO_ defines below are for the **deprecated** `CURLOPT_*`PROTOCOLS options. |
| `CURLPROXY_HTTP` | added in 7.10, new in 7.19.4 default is to use CONNECT HTTP/1.1 |
| `CURLPROXY_HTTP_1_0` | force to use CONNECT HTTP/1.0 added in 7.19.4 |
| `CURLPROXY_HTTPS` | HTTPS but stick to HTTP/1 added in 7.52.0 |
| `CURLPROXY_HTTPS2` | HTTPS and attempt HTTP/2 added in 8.2.0 |
| `CURLPROXY_HTTPS3` | HTTPS and attempt HTTP/3 added in 8.21.0 |
| `CURLPROXY_SOCKS4` | support added in 7.15.2, enum existed already in 7.10 |
| `CURLPROXY_SOCKS4A` | added in 7.18.0 |
| `CURLPROXY_SOCKS5` | added in 7.10 |
| `CURLPROXY_SOCKS5_HOSTNAME` | Use the SOCKS5 protocol but pass along the hostname rather than the IP address. added in 7.18.0 |
| `CURLSSH_AUTH_AGENT` | agent (ssh-agent, pageant...) |
| `CURLSSH_AUTH_ANY` | all types supported by server |
| `CURLSSH_AUTH_GSSAPI` | gssapi (kerberos, ...) |
| `CURLSSH_AUTH_HOST` | host key files |
| `CURLSSH_AUTH_KEYBOARD` | keyboard interactive |
| `CURLSSH_AUTH_NONE` | none allowed, silly but complete |
| `CURLSSH_AUTH_PASSWORD` | password |
| `CURLSSH_AUTH_PUBLICKEY` | public/private key files |
| `CURLSSLBACKEND_AWSLC` | aliases for library clones and renames |
| `CURLSSLBACKEND_CYASSL` | deprecated names: |
| `CURLSSLOPT_ALLOW_BEAST` | interoperability with older servers. |
| `CURLSSLOPT_AUTO_CLIENT_CERT` | certificate for authentication. |
| `CURLSSLOPT_EARLYDATA` | If possible, send data using TLS 1.3 early data |
| `CURLSSLOPT_NATIVE_CA` | Currently implemented under MS-Windows. |
| `CURLSSLOPT_NO_PARTIALCHAIN` | OpenSSL backend has this ability. |
| `CURLSSLOPT_NO_REVOKE` | such behavior is present. |
| `CURLSSLOPT_REVOKE_BEST_EFFORT` | missing revocation list for those SSL backends where such behavior is present. |
| `CURLULFLAG_ANSWERED` | bitmask values for `CURLOPT_UPLOAD_FLAGS` |
| `CURLUSESSL_ALL` | SSL for all communication or fail |
| `CURLUSESSL_CONTROL` | SSL for the control connection or fail |
| `CURLUSESSL_NONE` | do not attempt to use SSL |
| `CURLUSESSL_TRY` | try using SSL, proceed anyway otherwise |
| `CURLVERSION_NOW` | The '`CURLVERSION_NOW`' is the symbolic name meant to be used by programs that want to get version information. |
| `LIBCURL_COPYRIGHT` | This is the global package copyright |
| `LIBCURL_TIMESTAMP` | This is the date and time when the full source package was created. |
| `LIBCURL_VERSION` | This is the version number of the libcurl package from which this header file origins: |
| `LIBCURL_VERSION_MAJOR` | The numeric version number is also available "in parts" by using these defines: |
| `LIBCURL_VERSION_NUM` | This is the numeric version of the libcurl version number, meant for easier parsing and comparisons by programs. |

## Procedures

| Name | Summary |
| --- | --- |
| `curl_easy_duphandle` | NAME `curl_easy_duphandle()` |
| `curl_easy_escape` | NAME `curl_easy_escape()` |
| `curl_easy_getinfo` | NAME `curl_easy_getinfo()` |
| `curl_easy_pause` | NAME `curl_easy_pause()` |
| `curl_easy_recv` | NAME `curl_easy_recv()` |
| `curl_easy_reset` | NAME `curl_easy_reset()` |
| `curl_easy_send` | NAME `curl_easy_send()` |
| `curl_easy_ssls_export` | NAME `curl_easy_ssls_export()` |
| `curl_easy_ssls_import` | NAME `curl_easy_ssls_import()` |
| `curl_easy_strerror` | NAME `curl_easy_strerror()` |
| `curl_easy_unescape` | NAME `curl_easy_unescape()` |
| `curl_easy_upkeep` | NAME `curl_easy_upkeep()` |
| `curl_escape` | the previous version: |
| `curl_formadd` | NAME `curl_formadd()` |
| `curl_formfree` | NAME `curl_formfree()` |
| `curl_formget` | NAME `curl_formget()` |
| `curl_free` | NAME `curl_free()` |
| `curl_getdate` | NAME `curl_getdate()` |
| `curl_getenv` | NAME `curl_getenv()` |
| `curl_global_cleanup` | NAME `curl_global_cleanup()` |
| `curl_global_init` | NAME `curl_global_init()` |
| `curl_global_init_mem` | NAME `curl_global_init_mem()` |
| `curl_global_trace` | NAME `curl_global_trace()` |
| `curl_mime_addpart` | NAME `curl_mime_addpart()` |
| `curl_mime_data` | NAME `curl_mime_data()` |
| `curl_mime_data_cb` | NAME `curl_mime_data_cb()` |
| `curl_mime_encoder` | NAME `curl_mime_encoder()` |
| `curl_mime_filedata` | NAME `curl_mime_filedata()` |
| `curl_mime_filename` | NAME `curl_mime_filename()` |
| `curl_mime_free` | NAME `curl_mime_free()` |
| `curl_mime_headers` | NAME `curl_mime_headers()` |
| `curl_mime_init` | NAME `curl_mime_init()` |
| `curl_mime_name` | NAME `curl_mime_name()` |
| `curl_mime_subparts` | NAME `curl_mime_subparts()` |
| `curl_mime_type` | NAME `curl_mime_type()` |
| `curl_multi_add_handle` | Name: `curl_multi_add_handle()` |
| `curl_multi_assign` | Name: `curl_multi_assign()` |
| `curl_multi_cleanup` | Name: `curl_multi_cleanup()` |
| `curl_multi_fdset` | Name: `curl_multi_fdset()` |
| `curl_multi_get_handles` | Name: `curl_multi_get_handles()` |
| `curl_multi_get_offt` | Name: `curl_multi_get_offt()` |
| `curl_multi_info_read` | Name: `curl_multi_info_read()` |
| `curl_multi_init` | Name: `curl_multi_init()` |
| `curl_multi_perform` | Name: `curl_multi_perform()` |
| `curl_multi_poll` | Name: `curl_multi_poll()` |
| `curl_multi_remove_handle` | Name: `curl_multi_remove_handle()` |
| `curl_multi_setopt` | Name: `curl_multi_setopt()` |
| `curl_multi_strerror` | Name: `curl_multi_strerror()` |
| `curl_multi_timeout` | Name: `curl_multi_timeout()` |
| `curl_multi_wait` | Name: `curl_multi_wait()` |
| `curl_multi_waitfds` | Name: `curl_multi_waitfds()` |
| `curl_multi_wakeup` | Name: `curl_multi_wakeup()` |
| `curl_share_strerror` | NAME `curl_share_strerror()` |
| `curl_slist_append` | NAME `curl_slist_append()` |
| `curl_slist_free_all` | NAME `curl_slist_free_all()` |
| `curl_strequal` | `curl_strequal()` and `curl_strnequal` are subject for removal in a future release |
| `curl_unescape` | the previous version |
| `curl_url` | `curl_url()` creates a new CURLU handle and returns a pointer to it. |
| `curl_url_cleanup` | `curl_url_cleanup()` frees the CURLU handle and related resources used for the URL parsing. |
| `curl_url_dup` | `curl_url_dup()` duplicates a CURLU handle and returns a new copy. |
| `curl_url_get` | `curl_url_get()` extracts a specific part of the URL from a CURLU handle. |
| `curl_url_set` | `curl_url_set()` sets a specific part of the URL in a CURLU handle. |
| `curl_url_strerror` | `curl_url_strerror()` turns a `CURLUcode` value into the equivalent human readable error string. |
| `curl_version` | NAME `curl_version()` |
| `curl_version_info` | NAME `curl_version_info()` |
| `curl_ws_recv` | NAME `curl_ws_recv()` |
| `curl_ws_send` | NAME `curl_ws_send()` |
| `curl_ws_start_frame` | NAME `curl_ws_start_frame()` |

The docs site also lists 326 declarations that have no description.

---

Generated from [`stdlib/Curl/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Curl/module.jai) and its doc comments.
