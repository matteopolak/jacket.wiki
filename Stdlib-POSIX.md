# POSIX

> **API reference:** [POSIX on the docs site](https://jacket.matteopolak.com/api/POSIX) has every declaration with its signature, examples and source link.

Bindings to the POSIX C library: file and directory operations, processes, threads, signals and dynamic
loading, using each platform's own declarations.

On Linux, `stat`, `lstat` and `fstat` fill the same `stat_t` record on every architecture.

## Import

```jai
#import "POSIX";
```

## Types

| Name | Summary |
| --- | --- |
| `__bb` | structure emitted by "gcc -a". |
| `__cancel_jmp_buf_tag` | Cancellation handling with integration into exception handling. |
| `__float2` | Implementation details of `__sincos` and `__sincospi` allowing them to return two results while allowing the compiler to optimize away unnecessary... |
| `__fpcr` | Masks for values that may be controlled in the FPCR. |
| `__free_fn_t` | Callback type for function to free a tree node. |
| `__ftw_func_t` | Convenient types for callback functions. |
| `__iconv_t` | If we just use void* in the typedef, the compiler exposes that in error messages. |
| `__ifunc_arg_t` | Provides information about hardware capabilities to arm64 ifunc resolvers. |
| `__itimer_which` | Values for the first argument to `getitimer` and `setitimer`. |
| `__msfilterreq` | The following structure is private; do not use it from user applications. |
| `__pthread_cleanup_frame` | Structure to hold the cleanup handler information. |
| `__ptrace_request` | Type of the REQUEST argument to `ptrace.` |
| `__s128` | A signed 128-bit integer as two 64-bit halves. |
| `__sockaddr_header` | Least amount of information that a sockaddr requires. |
| `__u128` | An unsigned 128-bit integer as two 64-bit halves. |
| `_acl` | "External" ACL types |
| `_ENTRY` | Opaque type for internal use. |
| `_malloc_zone_t` | Only zone implementors should depend on the layout of this structure; Regular callers should use the access functions below |
| `_pcred` | `KERN_PROC` subtype ops return arrays of augmented proc structures: |
| `_pthread_cleanup_buffer` | Cleanup buffers |
| `_stringlist` | Simple string list |
| `_user_psw_struct` | The whole purpose of this file is for GDB and GDB only. |
| `acl_entry_id_t` | 23.2.8 ACL Entry Constants |
| `acl_flag_t` | nonstandard ACL / entry flags |
| `acl_perm_t` | 23.2.2 Individual object access permissions - nonstandard |
| `acl_tag_t` | 23.2.5 ACL entry tag type bits - nonstandard |
| `acl_type_t` | 23.2.6 Individual ACL types |
| `ACTION` | See hsearch()/hsearch_r(). |
| `AIO` | Return values of the `aio_cancel` function. |
| `aiocb` | Asynchronous I/O control block. |
| `aioinit` | To optimize the implementation one can use the following struct. |
| `ARPD` | Support for the user space arp daemon, arpd. |
| `char16_t` | The UTF-16 character type. |
| `char32_t` | The UTF-32 character type. |
| `char8_t` | Define the 8-bit character type. |
| `clockinfo` | Getkerninfo clock information structure |
| `cnd_t` | The type for a condition variable. |
| `comp_t` | `comp_t` is a 16-bit "floating" point number with a 3-bit base 8 exponent and a 13-bit fraction. |
| `ctf_file_t` | In lieu of Solaris <sys/ctf_api.h> |
| `ctlname` | Each subsystem defined by sysctl defines a list of variables for that subsystem. |
| `dirent` | The structure returned by `readdir`. |
| `dirent64` | The structure returned by `readdir64`. |
| `diskextent` | XXX PPD This is derived from HFSVolumePriv.h and should perhaps be referenced from there? |
| `Dl_info` | `dladdr` returns information using this structure. |
| `dl_info` | Structure filled in by `dladdr`. |
| `Dl_info_t` | Structure filled in by `dladdr`. |
| `dl_phdr_info` | Information passed by `dl_iterate_phdr` to the callback. |
| `Dl_serinfo` | This is the structure that must be passed (by reference) to `dlinfo` for the `RTLD_DI_SERINFO` and `RTLD_DI_SERINFOSIZE` requests. |
| `Dl_serpath` | This is the type of elements in `Dl_serinfo`, below. |
| `dof_ioctl_data` | This structure is used to register one or more `dof_helper_t(s)`. |
| `dof_ioctl_data_t` | This structure is used to register one or more `dof_helper_t(s)`. |
| `drand48_data` | Data structure for communication with thread safe versions. |
| `DT` | `d_type` value when the type is not known. |
| `dtrace_argdesc` | DTrace Argument Types |
| `dtrace_argdesc_t` | DTrace Argument Types |
| `dtrace_bufdesc` | DTrace Buffer Interface |
| `dtrace_bufdesc_t` | DTrace Buffer Interface |
| `dtrace_conf` | DTrace Configuration |
| `dtrace_conf_t` | DTrace Configuration |
| `dtrace_difo` | DTrace Intermediate Format Object (DIFO) |
| `dtrace_difo_t` | DTrace Intermediate Format Object (DIFO) |
| `dtrace_diftype` | A DTrace Intermediate Format Type (DIF Type) is used to represent the types of variables, function and associative array arguments, and the return type for each DIF object (shown below). |
| `dtrace_diftype_t` | A DTrace Intermediate Format Type (DIF Type) is used to represent the types of variables, function and associative array arguments, and the return type for each DIF object (shown below). |
| `dtrace_difv` | A DTrace Intermediate Format variable record is used to describe each of the variables referenced by a given DIF object. |
| `dtrace_difv_t` | A DTrace Intermediate Format variable record is used to describe each of the variables referenced by a given DIF object. |
| `dtrace_predicate` | DTrace Enabling Description Structures |
| `dtrace_recdesc` | DTrace Metadata Description Structures |
| `dtrace_recdesc_t` | DTrace Metadata Description Structures |
| `dtrace_rechdr` | Each record in the buffer (`dtbd_data`) begins with a header that includes the epid and a timestamp. |
| `dtrace_rechdr_t` | Each record in the buffer (`dtbd_data`) begins with a header that includes the epid and a timestamp. |
| `dtrace_stability_t` | DTrace Stability Attributes |
| `dtrace_status` | DTrace Status |
| `dtrace_status_t` | DTrace Status |
| `dtrace_symbol` | The following structs are used to provide symbol information to the kernel from userspace. |
| `dtrace_symbol_t` | The following structs are used to provide symbol information to the kernel from userspace. |
| `Elf32_Chdr` | http://www.sco.com/developers/gabi/latest/ch4.sheader.html |
| `Elf32_Relr` | Relocation table entry for relative (in section of type `SHT_RELR`). |
| `Elf32_Xword` | http://www.sco.com/developers/gabi/latest/ch4.intro.html |
| `entry` | See hsearch()/hsearch_r(). |
| `ENTRY` | See hsearch()/hsearch_r(). |
| `ether_addr` | Ethernet address - 6 octets this is only used by the ethers(3) functions. |
| `ether_arp` | Ethernet Address Resolution Protocol. |
| `ether_header` | Structure of a 10Mb/s Ethernet header. |
| `eventfd_t` | The type used by `eventfd_read` and `eventfd_write`. |
| `FP` | All floating-point numbers can be put in one of these categories. |
| `FP_INT` | Rounding direction macros for fromfp functions. |
| `FTW_1` | Flags for fourth argument of `nftw`. |
| `FTW_2` | Return values from callback functions. |
| `FTW_3` | Structure used for fourth argument to callback function for `nftw`. |
| `gaicb` | Structure used as control block for asynchronous lookup. |
| `gmonparam` | The profiling data structures are housed in this structure. |
| `hsearch_data` | Data type for reentrant functions. |
| `icmp` | Structure of an icmp header. |
| `ICMP` | For IPv6 transition related ICMP errors. |
| `icmp6_filter` | icmp6 filter structures. |
| `icmp6_namelookup` | icmp6 namelookup |
| `icmp6_nodeinfo` | icmp6 node information |
| `icmp6_router_renum` | Router Renumbering. as router-renum-08.txt |
| `icmp_ra_addr` | ICMP Router Advertisement data |
| `iconv_allocation_t` | GNU interfaces for iconv |
| `iconv_t` | The `iconv_t` type that represents an instance of a converter. |
| `idtype_t` | Posix states that `idtype_t` should be an enumeration type, but the kernel headers define `P_ALL`, `P_PID` and `P_PGID` as constant macros... |
| `ifaddr` | The ifaddr structure contains information about one address of an interface. |
| `ifaddrs` | Returned by `getifaddrs()` and freed by `freeifaddrs()`. |
| `IFF` | Standard interface flags. |
| `ip` | Structure of an internet header, naked of options. |
| `IP6` | Router alert values (in network byte order) |
| `ip6_dest` | Destination options header XXX should we pad it to force alignment on an 8-byte boundary? |
| `ip6_ext` | Extension Headers |
| `ip6_frag` | Fragment header |
| `ip6_hbh` | Hop-by-Hop options header XXX should we pad it to force alignment on an 8-byte boundary? |
| `ip6_hdr` | Definition for internet protocol version 6. |
| `ip6_opt` | IPv6 options: common part |
| `ip6_opt_jumbo` | Jumbo Payload Option |
| `ip6_opt_nsap` | NSAP Address Option |
| `ip6_opt_router` | Router Alert Option |
| `ip6_opt_tunnel` | Tunnel Limit Option |
| `ip6_rthdr` | Routing header |
| `ip6_rthdr0` | Type 0 Routing header |
| `ip_timestamp` | Time stamp option structure. |
| `IPPORT` | Standard well-known ports. |
| `ippseudo` | This is the real IPv4 pseudo header, used for computing the TCP and UDP checksums. |
| `IPTOS` | Definitions for IP type of service (`ip_tos`) |
| `jmp_buf` | The type of the buffer used by setjmp()/longjmp(). |
| `kern_ctl_info` | Kernel Control Sockets |
| `kern_event_info` | Kernel Event Sockets |
| `Kevent64` | One event for `kevent64`. |
| `Kevent_Fflags` | The filter-specific flags of a user event (`EVFILT_USER`); the values are the `NOTE_FF` and `NOTE_TRIGGER` constants. |
| `Kevent_Filter` | What an event is about; the values are the `EVFILT_` constants. |
| `Kevent_Flags` | How an event is registered and what it reports; the values are the `EV_` constants. |
| `knote` | Temporary solution for BootX to use inode.h till kqueue moves to vfs layer |
| `link_map` | Used by the dynamic linker to communicate with the debugger. |
| `LIO` | Operation codes for `aio_lio_opcode`. |
| `LIO_1` | Synchronization options for `lio_listio` function. |
| `Lmid_t` | Type for namespace indices. |
| `loadavg` | Load average structure. |
| `malloc_type_callsite_flags_v0_t` | Information about where and how malloc was called |
| `malloc_type_descriptor_v0_t` | @field hash Hash of the type layout of the allocated type, or if type inference failed, the hash of the callsite's file, line and column. |
| `malloc_type_kind_v0_t` | @constant `MALLOC_TYPE_KIND_V0_OTHER` Default allocation type, used for most calls to malloc |
| `malloc_type_layout_semantics_v0_t` | @field `contains_data_pointer` True if the allocated type or any of its fields is a pointer to a data type (i.e. the pointee contains no pointers) |
| `malloc_type_summary_v0_t` | @field version Versioning field of the type summary. |
| `malloc_zone_malloc_options_t` | @constant `MALLOC_ZONE_MALLOC_OPTION_NONE` Empty placeholder option. |
| `malloc_zone_t` | Only zone implementors should depend on the layout of this structure; Regular callers should use the access functions below |
| `mld_hdr` | Multicast Listener Discovery |
| `MM` | Values to control `fmtmsg` function. |
| `MM_1` | Values to be for SEVERITY parameter of `fmtmsg`. |
| `MM_2` | Possible return values of `fmtmsg`. |
| `MS` | These are the fs-independent mount-flags: up to 16 flags are supported |
| `mtconfiginfo` | Structure for MTIOCGETCONFIG/MTIOCSETCONFIG primarily intended as an interim solution for QIC-02 until DDI is fully implemented. |
| `mtx_t` | The type for a mutex. |
| `mymsg` | Example structure describing a message whose address is to be passed as the second argument to the functions `msgrcv` and `msgsnd`. |
| `nd_opt_adv_interval` | Mobile IPv6 extension: Advertisement Interval. |
| `nd_opt_home_agent_info` | Mobile IPv6 extension: Home Agent Info. |
| `nd_router_solicit` | Neighbor Discovery |
| `ndrv_info` | `PF_NDRV` Sockets |
| `netfs_status` | NetFS mount status - returned by `VFS_CTL_NSTATUS` |
| `nfds_t` | The type of a file descriptor count, used by `poll` and `ppoll`. |
| `NI` | Constants for `getnameinfo()` |
| `once_flag` | The type used by `call_once()`. |
| `os_block_t` | A C block, which these declarations only pass around as a pointer. |
| `os_unfair_lock` | Low-level lock that allows waiters to block efficiently on contention. |
| `os_unfair_lock_flags_t` | @const `OS_UNFAIR_LOCK_FLAG_ADAPTIVE_SPIN` This flag allows the caller of `os_unfair_lock_lock_with_flags` API to spin temporarily before blocking... |
| `os_unfair_lock_s` | Low-level lock that allows waiters to block efficiently on contention. |
| `os_unfair_lock_t` | Low-level lock that allows waiters to block efficiently on contention. |
| `OSSpinLock` | Data type for a spinlock. |
| `ostat` | XXX So deprecated, it would make your head spin |
| `PA` | Codes returned by `parse_printf_format` for basic types. |
| `print_task_printer_t` | Print function for the `print_task()` operation. |
| `printf_arginfo_function` | Old version of '`printf_arginfo_function`' without a SIZE parameter. |
| `printf_arginfo_size_function` | Type of a printf specifier-arginfo function. |
| `printf_function` | Type of a printf specifier-handler function. |
| `printf_va_arg_function` | Type of a function to get a value of a user-defined from the variable argument list. |
| `PTHREAD` | Scheduler inheritance. |
| `PTHREAD_CANCEL` | Cancellation |
| `PTHREAD_CREATE` | Detach state. |
| `pthread_jit_write_callback_t` | Returns a result code to be returned to the caller of @{link `pthread_jit_write_with_callback_np`}. |
| `PTHREAD_MUTEX_1` | Robust mutex or not flags. |
| `PTHREAD_PRIO` | Mutex protocols. |
| `PTHREAD_PROCESS` | Process shared or private flag. |
| `PTHREAD_SCOPE` | Scope handling. |
| `r_debug` | Used by the dynamic linker to communicate with the debugger. |
| `random_data` | Reentrant versions of the `random` family of functions. |
| `rawarc` | a raw arc, with pointers to the calling site and the called site and a count. |
| `re_registers` | This is the structure we store register match data in. |
| `reg_errcode_t` | If any error codes are removed, changed, or added, update the '`__re_error_msgid`' table in regcomp.c. |
| `reg_syntax_t` | The following bits are used to determine the regexp syntax we recognize. |
| `regoff_t` | POSIX says `regoff_t` is at least as large as the larger of `ptrdiff_t` and `ssize_t`. |
| `RTLD_DI` | These are the possible values for the REQUEST argument to `dlinfo`. |
| `RTLD_DL` | These are the possible values for the FLAGS argument to `dladdr1`. |
| `s_reg_t` | The following two types have to be signed and unsigned integer type wide enough to hold a value of a pointer. |
| `sa_endpoints` | sockaddr endpoints |
| `sa_endpoints_t` | sockaddr endpoints |
| `semun_t` | Union used as the fourth argment to `semctl` in all cases. |
| `sf_hdtr` | sendfile(2) header/trailer struct |
| `sgttyb` | On some systems this type is not defined by <bits/ioctl-types.h>; in that case, the functions are just stubs that return ENOSYS. |
| `sigjmp_buf` | The type of the buffer used by sigsetjmp()/siglongjmp(). |
| `so_np_extensions` | Structure to control non-portable Sockets extension to POSIX |
| `sockproto` | Structure used by kernel to pass protocol information in raw sockets. |
| `spwd` | A record in the shadow database. |
| `StringList` | Simple string list |
| `TFD_TIMER` | Bits to be set in the FLAGS parameter of `timerfd_settime`. |
| `thrd_start_t` | The type of the function passed to `thrd_create()` to create a new thread. |
| `thrd_t` | The type for a thread. |
| `timespec` | Waits for the specific system property identified by `pi` to be updated past `old_serial`. |
| `tss_dtor_t` | The type for a thread-specific storage destructor. |
| `tss_t` | The type for a thread-specific storage key. |
| `ttysize` | Pun for SunOS prior to 3.2. |
| `uio_rw` | IO direction for `uio_t`. |
| `un_sockinfo` | Unix Domain Sockets |
| `user_fpregs` | The whole purpose of this file is for GDB and GDB only. |
| `utsname` | The information returned by `uname`. |
| `vfsconf` | Reserved fields preserve binary compatibility |
| `vinfo_stat` | A copy of stat64 with static sized fields. |
| `VISIT` | Constants given to the `twalk` visitor. |
| `voucher_mach_msg_state_t` | Opaque object encapsulating state changed by `voucher_mach_msg_adopt`. |
| `vsock_sockinfo` | VSock Sockets |
| `vtagtype` | Vnode tag types. |
| `vtype` | Vnode types. |
| `wordexp_t` | Structure describing a word-expansion run. |
| `WRDE` | Possible nonzero return values from `wordexp`. |

## Constants

| Name | Summary |
| --- | --- |
| `__DARWIN_IPPORT_RESERVED` | Local port number conventions: |
| `__DTF_ATEND` | there's nothing more to read in the kernel |
| `__DTF_READALL` | everything has been read |
| `__DTF_SKIPREAD` | assume internal buffer is populated |
| `__RES` | Revision information. |
| `__STD_UTF_16__` | On Android, `char16_t` is UTF-16. |
| `__STD_UTF_32__` | On Android, `char32_t` is UTF-32. |
| `__USE_GNU_GETTEXT` | We define an additional symbol to signal that we use the GNU implementation of gettext. |
| `_CTYPE_A` | Internal implementation detail. |
| `_CTYPE_B` | Internal implementation detail. |
| `_CTYPE_C` | Internal implementation detail. |
| `_CTYPE_D` | Internal implementation detail. |
| `_CTYPE_L` | Internal implementation detail. |
| `_CTYPE_N` | Internal implementation detail. |
| `_CTYPE_P` | Internal implementation detail. |
| `_CTYPE_R` | Internal implementation detail. |
| `_CTYPE_S` | Internal implementation detail. |
| `_CTYPE_U` | Internal implementation detail. |
| `_CTYPE_X` | Internal implementation detail. |
| `_GLOB_ERR_BLOCK` | (internal) error callback is a block |
| `_IFUNC_ARG_HWCAP` | If this bit is set in the first argument to an ifunc resolver, the second argument is a pointer to a data structure of type `__ifunc_arg_t`. |
| `_JBLEN` | _JBLEN is the number of ints required to save the following: r21-r29, sp, fp, lr == 12 registers, 8 bytes each. d8-d15 are another 8 registers, each 8 bytes long. |
| `_LC_LAST` | marks end |
| `_LIBICONV_VERSION` | Compatible |
| `_PASSWORD_CHGNOW` | special day to force password change at next login |
| `_PASSWORD_EFMT1` | extended encryption format |
| `_PASSWORD_LEN` | max length, not counting NULL |
| `_PASSWORD_NOCHG` | flag for no specified change. |
| `_PASSWORD_NOEXP` | flag for no specified expire. |
| `_PASSWORD_NOGID` | flag for no specified gid. |
| `_PASSWORD_NOUID` | flag for no specified uid. |
| `_PASSWORD_WARNDAYS` | days to warn about expiry |
| `_PATH_BSHELL` | Path to the default system shell. |
| `_PATH_CONSOLE` | Path to the system console. |
| `_PATH_DEFPATH` | Default shell search path. |
| `_PATH_DEV` | Path to the directory containing device files. |
| `_PATH_DEVNULL` | Path to `/dev/null`. |
| `_PATH_KLOG` | Path to the kernel log. |
| `_PATH_MOUNTED` | Path to `/proc/mounts` for `setmntent`. |
| `_PATH_STDPATH` | All standard utilities path. |
| `_PATH_TTY` | Path to the calling process' tty. |
| `_POSIX2_C_VERSION` | This symbol was required until the 2001 edition of POSIX. |
| `_PRINTF_NAN_LEN_MAX` | Maximum length of printf output for a NaN. |
| `_PTHREAD_MUTEX_POLICY_FAIRSHARE` | Mutex policy attributes |
| `_PW_KEYBYNAME` | stored by name |
| `_PW_KEYBYNUM` | stored by entry in the "file" |
| `_PW_KEYBYUID` | stored by uid |
| `_RE_SYNTAX_POSIX_COMMON` | Syntax bits common to both basic and extended POSIX regex syntax. |
| `_SS_MAXSIZE` | RFC 2553: protocol-independent placeholder for socket addresses |
| `_UTX_USERSIZE` | matches MAXLOGNAME |
| `_XOPEN_XCU_VERSION` | Commands and utilities from XPG4 are available. |
| `_XOPEN_XPG2` | We are compatible with the old published standards as well. |
| `ACCESSPERMS` | 0777 |
| `ACCT_BYTEORDER` | Accounting file is little endian. |
| `ACL_MAX_ENTRIES` | Implementation constants. |
| `AF_CCITT` | CCITT protocols, X.25 etc |
| `AF_CHAOS` | mit CHAOS protocols |
| `AF_CNT` | Computer Network Technology |
| `AF_COIP` | connection-oriented IP, aka ST II |
| `AF_DATAKIT` | datakit protocols |
| `AF_DLI` | DEC Direct data link interface |
| `AF_E164` | CCITT E.164 recommendation |
| `AF_ECMA` | European computer manufacturers |
| `AF_HYLINK` | NSC Hyperchannel |
| `AF_IEEE80211` | IEEE 802.11 protocol |
| `AF_IMPLINK` | arpanet imp addresses |
| `AF_ISO` | ISO protocols |
| `AF_LAT` | LAT |
| `AF_LINK` | Link layer interface |
| `AF_NATM` | native ATM access |
| `AF_NDRV` | Network Driver 'raw' access |
| `AF_NETBIOS` | NetBIOS |
| `AF_NS` | XEROX NS protocols |
| `AF_OSI` | ISO protocols |
| `AF_PPP` | PPP communication protocol |
| `AF_PUP` | pup protocols: e.g. BSP |
| `AF_RESERVED_36` | Reserved for internal usage |
| `AF_SIP` | Simple Internet Protocol |
| `AF_SYSTEM` | Kernel event messages |
| `AI_ADDRCONFIG` | only if any address is assigned |
| `AI_ALL` | IPv6 and IPv4-mapped (with `AI_V4MAPPED`) |
| `AI_CANONIDN` | Translate canonical name from IDN format. |
| `AI_CANONNAME` | fill `ai_canonname` |
| `AI_DEFAULT` | special recommended flags for getipnodebyname |
| `AI_IDN` | IDN encode input (assuming it is encoded in the current locale's character set) before looking it up. |
| `AI_MASK` | valid flags for addrinfo (not a standard def, apps should not use it) |
| `AI_NUMERICHOST` | prevent host name resolution |
| `AI_NUMERICSERV` | prevent service name resolution |
| `AI_PASSIVE` | get address to use `bind()` |
| `AI_UNUSABLE` | return addresses even if unusable (i.e. opposite of `AI_DEFAULT`) |
| `AI_V4MAPPED` | accept IPv4-mapped IPv6 address |
| `AI_V4MAPPED_CFG` | accept IPv4-mapped if kernel supports |
| `ALLOCATEALL` | allocate all requested space |
| `ALLOCATECONTIG` | allocate contigious space |
| `ALLOCATEFROMPEOF` | allocate from the physical eof |
| `ALLOCATEFROMVOL` | allocate from the volume offset |
| `ALLOCATEPERSIST` | do not deallocate allocated but unfilled blocks at close(2) |
| `ALLPERMS` | 07777 |
| `AR_EFMT1` | extended format #1 |
| `ARCDENSITY` | Percent of text space to allocate for tostructs. |
| `AREGTYPE` | Alternate regular file type flag. |
| `ARFMAG` | The contents of every `ar_hdr::ar_fmag` field. |
| `ARMAG` | The magic at the beginning of a `.a` file. |
| `ARPD_UPDATE` | Support for the user space arp daemon, arpd. |
| `ARPHRD_IEEE802154_PHY` | IEEE 802.15.4 PHY header. |
| `ATF_MAGIC` | Automatically added entry. |
| `ATM_MIN_CALLED` | Codes for `ATM_SUBAID_INFO` |
| `ATM_SUBAID_INFO` | Subclasses for MACH ATM Voucher Attribute Manager (ATM) |
| `ATM_VALUE_REPLACED` | Codes for `ATM_GETVALUE_INFO` |
| `ATM_VALUE_UNREGISTERED` | Codes for `ATM_UNREGISTER_INFO` |
| `ATTR_BULK_REQUIRED` | Required attributes for getattrlistbulk(2) |
| `ATTR_CMN_GEN_COUNT` | The following were defined as: #define `ATTR_CMN_NAMEDATTRCOUNT` 0x00080000 #define `ATTR_CMN_NAMEDATTRLIST` 0x00100000... |
| `ATTR_CMN_NAMEDATTRCOUNT` | Obsolete, implemented, not supported |
| `ATTR_CMN_RETURNED_ATTRS` | `ATTR_CMN_RETURNED_ATTRS` is only valid with getattrlist(2) and getattrlistbulk(2). |
| `ATTR_CMN_SETMASK` | The settable `ATTR_CMN_*` attributes include the following: `ATTR_CMN_SCRIPT` `ATTR_CMN_CRTIME`... |
| `ATTR_CMNEXT_RELPATH` | CMNEXT attributes extend the common attributes, but in the forkattr field |
| `ATTR_DIR_LINKCOUNT` | File/directory attributes: |
| `ATTR_FILE_CLUMPSIZE` | obsolete |
| `ATTR_FILE_DATAEXTENTS` | obsolete, HFS-specific |
| `ATTR_FILE_FILETYPE` | always zero |
| `ATTR_FILE_RSRCEXTENTS` | obsolete, HFS-specific |
| `ATTR_FILE_SETMASK` | Settable `ATTR_FILE_*` attributes include: `ATTR_FILE_DEVTYPE` |
| `ATTR_FORK_TOTALSIZE` | Deprecated fork attributes |
| `ATTR_MAX_BUFFER` | XXX this value needs to be raised - 3893388 |
| `ATTR_VOL_SETMASK` | The list of settable `ATTR_VOL_*` attributes include the following: `ATTR_VOL_NAME` `ATTR_VOL_INFO` |
| `B_ADAPTORSHIFT` | Constants for converting boot-style device number to type, adaptor (uba, mba, etc), unit number and partition number. |
| `BANK_ACCOUNT_INFO` | Trace points related to bank account struct |
| `BANK_SECURE_ORIGINATOR_CHANGED` | Secure Originator changed. |
| `BANK_SETTLE_CPU_TIME` | Bank ledger(chit) rolled up to tasks. |
| `BANK_SETTLE_ENERGY` | Bank ledger(energy field) rolled up to tasks. |
| `BANK_TASK_INFO` | Trace points related to bank task struct |
| `BLKTYPE` | Block special file type flag. |
| `BSD_KEVENT_KQ_PROCESS_BEGIN` | Codes for BSD subcode class `DBG_BSD_KEVENT` |
| `BSD_MEMSTAT_CLEAR_ERRORS` | reset termination error state |
| `BSD_MEMSTAT_COMPACTOR_RUN` | run VM compactor after process kill |
| `BSD_MEMSTAT_DIRTY_CLEAR` | clear the process state |
| `BSD_MEMSTAT_DIRTY_SET` | set the process state |
| `BSD_MEMSTAT_DIRTY_TRACK` | track the process state |
| `BSD_MEMSTAT_FAST_JETSAM` | Aggressive jetsam ("clear-the-deck") |
| `BSD_MEMSTAT_FREEZE` | freeze process |
| `BSD_MEMSTAT_FREEZE_DISABLE` | disable freeze and kill frozen processes |
| `BSD_MEMSTAT_FREEZE_SCAN` | select a process to freeze and freeze it |
| `BSD_MEMSTAT_IDLE_DEMOTE` | idle demotion fired |
| `BSD_MEMSTAT_JETSAM` | LRU jetsam |
| `BSD_MEMSTAT_JETSAM_HIWAT` | highwater jetsam |
| `BSD_MEMSTAT_RELAUNCH_FLAGS` | flags representing jetsam behavior; based on launchd data |
| `BSD_MEMSTAT_SCAN` | memorystatus thread awake |
| `BSD_MEMSTAT_UPDATE` | priority update |
| `BSD_PROC_EXEC` | process spawn / exec |
| `BSD_PROC_EXIT` | process exit |
| `BSD_PROC_EXITREASON_COMMIT` | exit reason commited to a proc |
| `BSD_PROC_EXITREASON_CREATE` | exit reason creation |
| `BSD_PROC_FRCEXIT` | Kernel force termination |
| `C_IRGRP` | Readable by group mode field bit. |
| `C_IROTH` | Readable by other mode field bit. |
| `C_IRUSR` | Readable by user mode field bit. |
| `C_ISBLK` | Block special file mode field type. |
| `C_ISCHR` | Character special file mode field type. |
| `C_ISCTG` | Reserved. |
| `C_ISDIR` | Directory mode field type. |
| `C_ISFIFO` | FIFO mode field type. |
| `C_ISGID` | Set-GID mode field bit. |
| `C_ISLNK` | Symbolic link mode field type. |
| `C_ISREG` | Regular file mode field type. |
| `C_ISSOCK` | Socket mode field type. |
| `C_ISUID` | Set-UID mode field bit. |
| `C_ISVTX` | Directory restricted deletion mode field bit. |
| `C_IWGRP` | Writable by group mode field bit. |
| `C_IWOTH` | Writable by other mode field bit. |
| `C_IWUSR` | Writable by user mode field bit. |
| `C_IXGRP` | Executable by group mode field bit. |
| `C_IXOTH` | Executable by other mode field bit. |
| `C_IXUSR` | Executable by user mode field bit. |
| `CBRK` | compat |
| `CEOL` | XXX avoid `_POSIX_VDISABLE` |
| `CHRTYPE` | Character special file type flag. |
| `CLONE_ACL` | Copy access control lists from source |
| `CLONE_NOFOLLOW` | Don't follow symbolic links |
| `CLONE_NOFOLLOW_ANY` | Don't follow any symbolic links in the path |
| `CLONE_NOOWNERCOPY` | Don't copy ownership information from source |
| `CLONE_RESOLVE_BENEATH` | path must reside in the hierarchy beneath the starting directory |
| `CONNECT_DATA_AUTHENTICATED` | data includes security that replaces the TFO-cookie |
| `CONNECT_DATA_IDEMPOTENT` | data is idempotent |
| `CONNECT_RESUME_ON_READ_WRITE` | resume `connect()` on read/write |
| `CONTTYPE` | Reserved type flag. |
| `COPYFILE_ACL` | flags for copyfile |
| `COPYFILE_CHECK` | return flags for xattr or acls if set |
| `COPYFILE_EXCL` | fail if destination exists |
| `COPYFILE_MOVE` | unlink src after copy |
| `COPYFILE_NOCACHE` | when using `fcopyfile` force the fd to turn caching off |
| `COPYFILE_NOFOLLOW_DST` | don't follow if dst is a symlink |
| `COPYFILE_NOFOLLOW_SRC` | don't follow if source is a symlink |
| `COPYFILE_RECURSIVE` | Descend into hierarchies |
| `COPYFILE_UNLINK` | unlink dst before copy |
| `CQUIT` | FS, ^\ |
| `CRYPTEX_AUTH_STRUCT_VERSION` | Cryptex authentication |
| `CTF_MODEL_ILP32` | object data model is ILP32 |
| `CTF_MODEL_LP64` | object data model is LP64 |
| `CTF_MODEL_NATIVE` | object data model is LP64 |
| `CTL_DEBUG` | debugging parameters |
| `CTL_DEBUG_NAME` | string: variable name |
| `CTL_DEBUG_VALUE` | int: variable value |
| `CTL_HW` | generic cpu/io |
| `CTL_KERN` | "high kernel": proc, limits |
| `CTL_MACHDEP` | machine dependent |
| `CTL_MAXID` | number of valid top-level ids |
| `CTL_MAXNAME` | largest number of components supported |
| `CTL_NET` | network, see socket.h |
| `CTL_UNSPEC` | unused |
| `CTL_USER` | user-level |
| `CTL_VFS` | file system, mount type is next |
| `CTL_VM` | virtual memory |
| `CTLFLAG_ANYBODY` | All users can set this var |
| `CTLFLAG_EXPERIMENT` | Allows read/write w/ the trial experiment entitlement. |
| `CTLFLAG_KERN` | valid inside the kernel |
| `CTLFLAG_KERNEL_PRIVATE_MASK` | mask of flags which are kernel private and will be masked for user space |
| `CTLFLAG_LEGACY_EXPERIMENT` | Allows writing w/ the legacy trial experiment entitlement. |
| `CTLFLAG_LOCKED` | node will handle locking itself |
| `CTLFLAG_MASKED` | deprecated variable, do not display |
| `CTLFLAG_NOAUTO` | do not auto-register |
| `CTLFLAG_NOLOCK` | XXX Don't Lock |
| `CTLFLAG_OID2` | struct `sysctl_oid` has version info |
| `CTLFLAG_OID_AUTO` | Remembers `OID_AUTO` to restore `oid_number` on unregister |
| `CTLFLAG_RD` | Allow reads of variable |
| `CTLFLAG_SECURE` | Permit set only if securelevel<=0 |
| `CTLFLAG_WR` | Allow writes to the variable |
| `CTLTYPE` | Mask for the type |
| `CTLTYPE_INT` | name describes an integer |
| `CTLTYPE_NODE` | name is a node |
| `CTLTYPE_OPAQUE` | name describes a structure |
| `CTLTYPE_QUAD` | name describes a 64-bit number |
| `CTLTYPE_STRING` | name describes a string |
| `CTLTYPE_STRUCT` | name describes a structure |
| `DBC_MACH_IO_MMIO_READ` | Codes for `DBG_MACH_IO` |
| `DBG_ACFS` | Xsan-specific events; see the XsanFS project |
| `DBG_APFS` | APFS-specific events; see the apfs project |
| `DBG_APP_LOGINWINDOW` | Kernel Debug Sub Classes for Applications (`DBG_APPS`) |
| `DBG_BOOTCACHE` | bootcache operations |
| `DBG_BOOTER` | booter related events |
| `DBG_BSD_AIO` | aio (POSIX async IO) |
| `DBG_BSD_EXCP_SC` | System Calls |
| `DBG_BSD_KDEBUG_TEST` | for testing kdebug |
| `DBG_BSD_KEVENT` | kqueue / kevent related |
| `DBG_BSD_MEMSTAT` | memorystatus / jetsam operations |
| `DBG_BSD_PROC` | process/signals related |
| `DBG_BSD_SC_EXTENDED_INFO` | System Calls, extended info |
| `DBG_BSD_SC_EXTENDED_INFO2` | System Calls, extended info |
| `DBG_CONTENT_PROT` | Content Protection Events: see bsd/sys/cprotect.h |
| `DBG_CS_IO` | The Kernel Debug Sub Classes for `DBG_CORESTORAGE` |
| `DBG_CSEG_BUSY` | Codes for VM Compressor (`DBG_MACH_VM_COMPRESSOR`) |
| `DBG_DAEMON_COREDUET` | Kernel Debug Sub Classes for daemons (`DBG_DAEMON`) |
| `DBG_DECMP` | Decmpfs-specific events |
| `DBG_DKRW` | reads and writes to the disk |
| `DBG_DLIL_IF_FLT` | DLIL Interface FIlter |
| `DBG_DLIL_IF_MOD` | DLIL Interface Module |
| `DBG_DLIL_PR_FLT` | DLIL Protocol Filter |
| `DBG_DLIL_PR_MOD` | DLIL Protocol Module |
| `DBG_DLIL_STATIC` | Static DLIL code |
| `DBG_DRVACCESSORY` | Accessories |
| `DBG_DRVANE` | Apple Neural Engine |
| `DBG_DRVAUDIO` | Audio |
| `DBG_DRVBLUETOOTH` | Bluetooth |
| `DBG_DRVCELLULAR` | Cellular |
| `DBG_DRVCORECAPTURE` | CoreCapture |
| `DBG_DRVDISK` | OBSOLETE: Use `DBG_DRVSTORAGE` instead |
| `DBG_DRVETHERNET` | Ethernet |
| `DBG_DRVFIBRECHANNEL` | FiberChannel |
| `DBG_DRVFIREWIRE` | FireWire |
| `DBG_DRVGRAPHICS` | Graphics |
| `DBG_DRVHID` | HID Devices |
| `DBG_DRVINFINIBAND` | Infiniband |
| `DBG_DRVKEYBOARD` | Keyboard |
| `DBG_DRVMACEFIMANAGER` | Mac EFI Manager |
| `DBG_DRVMCC` | Memory Cache Controller |
| `DBG_DRVNAND` | NAND drivers and layers |
| `DBG_DRVNETWORK` | Network layers |
| `DBG_DRVPARALLELATA` | Parallel ATA |
| `DBG_DRVPARALLELSCSI` | Parallel SCSI |
| `DBG_DRVPOINTING` | OBSOLETE: Use `DBG_DRVHID` instead |
| `DBG_DRVSAM` | SCSI Architecture Model layers |
| `DBG_DRVSAS` | SAS |
| `DBG_DRVSATA` | Serial ATA |
| `DBG_DRVSD` | Secure Digital |
| `DBG_DRVSERIAL` | Serial |
| `DBG_DRVSMC` | System Management Controller |
| `DBG_DRVSPI` | SPI |
| `DBG_DRVSPMI` | System Power Management Interface |
| `DBG_DRVSSM` | System State Manager(AppleSSM) |
| `DBG_DRVSTORAGE` | Storage layers |
| `DBG_DRVUSB` | USB |
| `DBG_DRVVIRTIO` | Hypervisor VirtIO |
| `DBG_DRVWLAN_802_11` | WLAN 802.11 |
| `DBG_DYLD_UUID` | The Kernel Debug Sub Classes for `DBG_DYLD` |
| `DBG_DYLD_UUID_MAP_A` | Kernel Debug codes for the `DBG_DYLD_UUID` subclass |
| `DBG_EXFAT` | ExFAT-specific events; see the exfat project |
| `DBG_FSLOOOKUP` | namei and other lookup-related operations |
| `DBG_FSRW` | reads and writes to the filesystem |
| `DBG_FSVN` | vnode operations (inc. locking/unlocking) |
| `DBG_FUNC_START` | Function qualifiers for debug IDs. |
| `DBG_HFS` | HFS-specific events; see the hfs project |
| `DBG_HFS_UPDATE_ACCTIME` | For Kernel Debug Sub Class `DBG_HFS`, state bits for `hfs_update` event |
| `DBG_HIBERNATE` | hibernation related events |
| `DBG_INTR_TYPE_IPI` | interprocessor interrupt |
| `DBG_INTR_TYPE_OTHER` | other (usually external) interrupt |
| `DBG_INTR_TYPE_PMI` | performance monitor interrupt |
| `DBG_INTR_TYPE_RSVD1` | reserved interrupt kind |
| `DBG_INTR_TYPE_TIMER` | timer interrupt |
| `DBG_INTR_TYPE_UNKNOWN` | default/unknown interrupt |
| `DBG_IOAFK` | AppleFirmwareKit |
| `DBG_IOAUDIO` | Audio |
| `DBG_IOAUDIO2` | Audio (extended) |
| `DBG_IOBLUETOOTH` | Bluetooth |
| `DBG_IOCLKES` | Clock event source |
| `DBG_IOCMDQ` | Command queue latencies |
| `DBG_IOCPUPM` | CPU Power Management |
| `DBG_IOCTL` | ioctl to the disk |
| `DBG_IODARTPA` | DART page mappings |
| `DBG_IODISK` | OBSOLETE: Use `DBG_IOSTORAGE` instead |
| `DBG_IOFIBRECHANNEL` | FiberChannel |
| `DBG_IOFIREWIRE` | FireWire |
| `DBG_IOGRAPHICS` | Graphics |
| `DBG_IOHID` | HID Devices |
| `DBG_IOINFINIBAND` | Infiniband |
| `DBG_IOINTC` | Interrupt controller |
| `DBG_IOINTES` | Interrupt event source |
| `DBG_IOKEYBOARD` | Keyboard |
| `DBG_IOMCURS` | Memory Cursor |
| `DBG_IOMDESC` | Memory Descriptors |
| `DBG_IOMDPA` | IOMemoryDescriptor page mappings |
| `DBG_IONETWORK` | Network layers |
| `DBG_IOPARALLELATA` | Parallel ATA |
| `DBG_IOPARALLELSCSI` | Parallel SCSI |
| `DBG_IOPOINTING` | OBSOLETE: Use `DBG_IOHID` instead |
| `DBG_IOPORT` | IOPort |
| `DBG_IOPOWER` | Power Managerment |
| `DBG_IOREGISTRY` | Registry |
| `DBG_IOSAM` | SCSI Architecture Model layers |
| `DBG_IOSAS` | SAS |
| `DBG_IOSATA` | Serial-ATA |
| `DBG_IOSERIAL` | Serial |
| `DBG_IOSERVICE` | Matching etc. |
| `DBG_IOSTORAGE` | Storage layers |
| `DBG_IOSURFACEPA` | IOSurface page mappings |
| `DBG_IOTHUNDERBOLT` | Thunderbolt |
| `DBG_IOTTY` | TTY layers |
| `DBG_IOUSB` | USB |
| `DBG_IOWORKLOOP` | Work from work loop |
| `DBG_JOURNAL` | journaling operations |
| `DBG_LIVEFS` | LiveFS events; see the FSKit project |
| `DBG_MACH_CHUD` | deprecated name |
| `DBG_MACH_CLOCK` | clock |
| `DBG_MACH_COALITION` | Coalitions |
| `DBG_MACH_ENERGY_PERF` | Energy/performance resource stats |
| `DBG_MACH_EPOCH_SYNC` | Epoch Sync |
| `DBG_MACH_EXCP_ALNG` | Alignment Exception |
| `DBG_MACH_EXCP_DECI` | Decrementer Interrupt |
| `DBG_MACH_EXCP_DFLT` | deprecated name |
| `DBG_MACH_EXCP_EMUL` | Instruction emulated |
| `DBG_MACH_EXCP_FP` | FP Unavail |
| `DBG_MACH_EXCP_IFLT` | deprecated name |
| `DBG_MACH_EXCP_INTR` | Interrupts |
| `DBG_MACH_EXCP_KTRAP_x86` | Kernel Traps on x86 |
| `DBG_MACH_EXCP_SC` | System Calls |
| `DBG_MACH_EXCP_SERR_ARM` | arm/arm64 SError (async) exception |
| `DBG_MACH_EXCP_SYNC_ARM` | arm/arm64 synchronous exception |
| `DBG_MACH_EXCP_TRACE` | Trace exception |
| `DBG_MACH_EXCP_UTRAP_x86` | User Traps on x86 |
| `DBG_MACH_HV` | Hypervisor subsystem |
| `DBG_MACH_IHDLR` | Interrupt Handlers |
| `DBG_MACH_IO` | I/O |
| `DBG_MACH_IPC` | Inter Process Comm |
| `DBG_MACH_KCOV` | Kernel coverage sanitizer |
| `DBG_MACH_LEAKS` | alloc/free |
| `DBG_MACH_LOCKS` | new lock APIs |
| `DBG_MACH_MACHDEP_EXCP_SC_ARM` | Machine Dependent System Calls on arm |
| `DBG_MACH_MACHDEP_EXCP_SC_x86` | Machine Dependent System Calls on x86 |
| `DBG_MACH_MEMINFO` | General system memory information |
| `DBG_MACH_MP` | MP related |
| `DBG_MACH_MSGID_INVALID` | Messages - invalid |
| `DBG_MACH_PMAP` | pmap |
| `DBG_MACH_RESOURCE` | tracing limits, etc |
| `DBG_MACH_SCHED` | Scheduler |
| `DBG_MACH_SCHED_CLUTCH` | Clutch scheduler |
| `DBG_MACH_SFI` | Selective Forced Idle (SFI) |
| `DBG_MACH_SHAREDREGION` | Shared region |
| `DBG_MACH_SIGNPOST` | kernel signposts |
| `DBG_MACH_STACKSHOT` | Stackshot/Microstackshot subsystem |
| `DBG_MACH_SUSPENSION` | Task/thread suspend and resume |
| `DBG_MACH_SYSDIAGNOSE` | sysdiagnose |
| `DBG_MACH_THREAD_GROUP` | Thread groups |
| `DBG_MACH_VM` | Virtual Memory |
| `DBG_MACH_VM_COMPRESSOR` | Mach VM Compressor |
| `DBG_MACH_VM_LOCK_PERF` | Performance of VM Locks |
| `DBG_MACH_VM_PAGEOUT` | Mach VM Page Replacement |
| `DBG_MACH_VM_PRESSURE` | Memory Pressure Events |
| `DBG_MACH_VM_RECLAIM` | Deferred Memory Reclamation |
| `DBG_MACH_WORKGROUP` | Workgroup subsystem |
| `DBG_MACH_WORKINGSET` | private subclass for working set related debugging |
| `DBG_MACH_ZALLOC` | Zone allocator |
| `DBG_MEMINFO_CONTENTION1` | VM lock contention statistics |
| `DBG_MEMINFO_CSEG1` | Compressor statistics |
| `DBG_MEMINFO_CSWAP1` | Compactor/Swapper statistics |
| `DBG_MEMINFO_DEMAND1` | Page demand statistics |
| `DBG_MEMINFO_DEMAND3` | Page demand statistics, cont. |
| `DBG_MEMINFO_MTE1` | MTE refill thread/subsystem statistics |
| `DBG_MEMINFO_PGCNT1` | system memory state |
| `DBG_MEMINFO_PGOUT1` | Page eviction statistics |
| `DBG_MEMINFO_WIRED1` | Wired memory breakdown |
| `DBG_MISC_COREBRIGHTNESS` | The Kernel Debug Sub Classes for `DBG_MISC` |
| `DBG_MOUNT` | Mounting/unmounting operations |
| `DBG_MSDOS` | FAT-specific events; see the msdosfs project |
| `DBG_MT_INSTRS_CYCLES` | The Kernel Debug Sub Classes for `DBG_MONOTONIC` |
| `DBG_MT_INSTRS_CYCLES_PROC_EXIT` | Kernel Debug events for the `DBG_MT_RESOURCES_PROC_EXIT` subclass |
| `DBG_MT_INSTRS_CYCLES_THR_EXIT` | Kernel Debug events for the `DBG_MT_RESOURCES_THR_EXIT` subclass |
| `DBG_NETARP` | Address Resolution Protocol |
| `DBG_NETICMP` | Internet Control Message Protocol |
| `DBG_NETIGMP` | Internet Group Management Protocol |
| `DBG_NETIP` | Internet Protocol |
| `DBG_NETIPSEC` | IPsec Protocol |
| `DBG_NETISIS` | Intermediate System to Intermediate System |
| `DBG_NETOSPF` | Open Shortest Path First |
| `DBG_NETRDMA` | RDMA |
| `DBG_NETRIP` | Routing Information Protocol |
| `DBG_NETSNMP` | Simple Network Management Protocol |
| `DBG_NETSOCK` | Socket Layer |
| `DBG_NETTCP` | Transmission Control Protocol |
| `DBG_NETUDP` | User Datagram Protocol |
| `DBG_NETVMNET` | VMNet |
| `DBG_NFS` | NFS-specific events; see the nfs project |
| `DBG_PGOUT_FREE_SPECULATIVE` | Codes for VM Page Replacement (`DBG_MACH_VM_PAGEOUT`) |
| `DBG_SEC_KERNEL` | raw entropy collected by the kernel |
| `DBG_SMB` | SMB-specific events; see the smb project |
| `DBG_SOCDIAGS` | SoC Diagnostics |
| `DBG_SSD` | SSD |
| `DBG_THROTTLE` | I/O Throttling events |
| `DBG_TRACE_DATA` | The Kernel Debug Sub Classes for `DBG_TRACE` |
| `DBG_UMALLOC_EXTERNAL` | Subclasses for the user space allocator |
| `DBG_VFS` | VFS layer events |
| `DBG_VFS_IO_COMPRESSION_STATS` | Codes for Kernel Debug Sub Class `DBG_VFS` |
| `DBG_VM_PURGEABLE_OBJECT_PURGE_ALL` | was: `DBG_VM_PURGEABLE_OBJECT_PURGE` 0x04a |
| `DBG_VM_REFILL_MTE_2` | Previously `DBG_VM_MTE_INFO`* [0x14d,0x150] |
| `DBG_VM_VNODE_PAGEOUT` | Codes for Mach Virtual Memory (`DBG_MACH_VM`) |
| `DBG_ZERO_FILL_FAULT` | Fault Type Enumeration (`DBG_MACH_WORKINGSET`) NB: These are *not* trace codes. |
| `DECR_TRAP_LATENCY` | Kernel trace events associated with timers and timer queues |
| `DEFFILEMODE` | 0666 |
| `DEV_BSIZE` | The unit of `st_blocks` in `struct stat`. |
| `DF_1_IGNMULDEF` | Internal use |
| `DF_1_NODUMP` | Object cannot be dumped with dldump(3) |
| `DF_1_NOHDR` | Internal use |
| `DF_1_NOKSYMS` | Internal use |
| `DF_1_NORELOC` | Internal use |
| `DF_1_NOW` | Perform complete relocation processing. |
| `DIF_DIR_NREGS` | number of DIF integer registers |
| `DIF_DTR_NREGS` | number of DIF tuple registers |
| `DIF_INTOFF_MAX` | highest integer table offset |
| `DIF_OP_ADD` | add r1, r2, rd |
| `DIF_OP_ALLOCS` | allocs r1, rd |
| `DIF_OP_AND` | and r1, r2, rd |
| `DIF_OP_BA` | ba label |
| `DIF_OP_BE` | be label |
| `DIF_OP_BG` | bg label |
| `DIF_OP_BGE` | bge label |
| `DIF_OP_BGEU` | bgeu label |
| `DIF_OP_BGU` | bgu label |
| `DIF_OP_BL` | bl label |
| `DIF_OP_BLE` | ble label |
| `DIF_OP_BLEU` | bleu label |
| `DIF_OP_BLU` | blu label |
| `DIF_OP_BNE` | bne label |
| `DIF_OP_CALL` | call subr, rd |
| `DIF_OP_CMP` | cmp r1, r2 |
| `DIF_OP_COPYS` | copys r1, r2, rd |
| `DIF_OP_FLUSHTS` | flushts |
| `DIF_OP_LDGA` | ldga var, ri, rd |
| `DIF_OP_LDGAA` | ldgaa var, rd |
| `DIF_OP_LDGS` | ldgs var, rd |
| `DIF_OP_LDLS` | ldls var, rd |
| `DIF_OP_LDSB` | ldsb [r1], rd |
| `DIF_OP_LDSH` | ldsh [r1], rd |
| `DIF_OP_LDSW` | ldsw [r1], rd |
| `DIF_OP_LDTA` | ldta var, ri, rd |
| `DIF_OP_LDTAA` | ldtaa var, rd |
| `DIF_OP_LDTS` | ldts var, rd |
| `DIF_OP_LDUB` | ldub [r1], rd |
| `DIF_OP_LDUH` | lduh [r1], rd |
| `DIF_OP_LDUW` | lduw [r1], rd |
| `DIF_OP_LDX` | ldx [r1], rd |
| `DIF_OP_MOV` | mov r1, rd |
| `DIF_OP_MUL` | mul r1, r2, rd |
| `DIF_OP_NOP` | nop |
| `DIF_OP_NOT` | not r1, rd |
| `DIF_OP_OR` | or r1, r2, rd |
| `DIF_OP_POPTS` | popts |
| `DIF_OP_PUSHTR` | pushtr type, rs, rr |
| `DIF_OP_PUSHTV` | pushtv type, rs, rv |
| `DIF_OP_RET` | ret rd |
| `DIF_OP_RLDSB` | rldsb [r1], rd |
| `DIF_OP_RLDSH` | rldsh [r1], rd |
| `DIF_OP_RLDSW` | rldsw [r1], rd |
| `DIF_OP_RLDUB` | rldub [r1], rd |
| `DIF_OP_RLDUH` | rlduh [r1], rd |
| `DIF_OP_RLDUW` | rlduw [r1], rd |
| `DIF_OP_RLDX` | rldx [r1], rd |
| `DIF_OP_SCMP` | scmp r1, r2 |
| `DIF_OP_SDIV` | sdiv r1, r2, rd |
| `DIF_OP_SETS` | sets strindex, rd |
| `DIF_OP_SETX` | setx intindex, rd |
| `DIF_OP_SLL` | sll r1, r2, rd |
| `DIF_OP_SRA` | sra r1, r2, rd |
| `DIF_OP_SREM` | srem r1, r2, rd |
| `DIF_OP_SRL` | srl r1, r2, rd |
| `DIF_OP_STB` | stb r1, [rd] |
| `DIF_OP_STGAA` | stgaa var, rs |
| `DIF_OP_STGS` | stgs var, rs |
| `DIF_OP_STH` | sth r1, [rd] |
| `DIF_OP_STLS` | stls var, rs |
| `DIF_OP_STRIP` | strip r1, key, rd |
| `DIF_OP_STTAA` | sttaa var, rs |
| `DIF_OP_STTS` | stts var, rs |
| `DIF_OP_STW` | stw r1, [rd] |
| `DIF_OP_STX` | stx r1, [rd] |
| `DIF_OP_SUB` | sub r1, r2, rd |
| `DIF_OP_TST` | tst r1 |
| `DIF_OP_UDIV` | udiv r1, r2, rd |
| `DIF_OP_ULDSB` | uldsb [r1], rd |
| `DIF_OP_ULDSH` | uldsh [r1], rd |
| `DIF_OP_ULDSW` | uldsw [r1], rd |
| `DIF_OP_ULDUB` | uldub [r1], rd |
| `DIF_OP_ULDUH` | ulduh [r1], rd |
| `DIF_OP_ULDUW` | ulduw [r1], rd |
| `DIF_OP_ULDX` | uldx [r1], rd |
| `DIF_OP_UREM` | urem r1, r2, rd |
| `DIF_OP_XLARG` | xlarg xlrindex, rd |
| `DIF_OP_XLATE` | xlate xlrindex, rd |
| `DIF_OP_XOR` | xor r1, r2, rd |
| `DIF_REG_R0` | %r0 is always set to zero |
| `DIF_REGISTER_MAX` | highest register number |
| `DIF_STROFF_MAX` | highest string table offset |
| `DIF_SUBR_APPLE_MAX` | max apple-specific subroutine value |
| `DIF_SUBR_APPLE_MIN` | min apple-specific subroutine value |
| `DIF_SUBR_MAX` | max subroutine value |
| `DIF_SUBROUTINE_MAX` | highest subroutine code |
| `DIF_TF_BYREF` | type is passed by reference |
| `DIF_TF_BYUREF` | user type is passed by reference |
| `DIF_TYPE_CTF` | type is a CTF type |
| `DIF_TYPE_STRING` | type is a D string |
| `DIF_VAR_ARG0` | first argument |
| `DIF_VAR_ARG1` | second argument |
| `DIF_VAR_ARG2` | third argument |
| `DIF_VAR_ARG3` | fourth argument |
| `DIF_VAR_ARG4` | fifth argument |
| `DIF_VAR_ARG5` | sixth argument |
| `DIF_VAR_ARG6` | seventh argument |
| `DIF_VAR_ARG7` | eighth argument |
| `DIF_VAR_ARG8` | ninth argument |
| `DIF_VAR_ARG9` | tenth argument |
| `DIF_VAR_ARGS` | arguments array |
| `DIF_VAR_ARRAY_MAX` | highest numbered array variable |
| `DIF_VAR_ARRAY_MIN` | lowest numbered array variable |
| `DIF_VAR_ARRAY_UBASE` | lowest user-defined array |
| `DIF_VAR_CALLER` | caller |
| `DIF_VAR_CPU` | cpu number |
| `DIF_VAR_CPUCYCLES` | cpu cycles |
| `DIF_VAR_CPUINSTRS` | cpu instructions |
| `DIF_VAR_CURTHREAD` | thread pointer |
| `DIF_VAR_DISPATCHQADDR` | Apple specific dispatch queue addr |
| `DIF_VAR_EPID` | enabled probe ID |
| `DIF_VAR_ERRNO` | thread errno |
| `DIF_VAR_EXECNAME` | name of executable |
| `DIF_VAR_GID` | process group ID |
| `DIF_VAR_ID` | probe ID |
| `DIF_VAR_IPL` | interrupt priority level |
| `DIF_VAR_MACHCTIMESTAMP` | `mach_continuous_time` |
| `DIF_VAR_MACHTIMESTAMP` | `mach_absolute_time` |
| `DIF_VAR_OTHER_MAX` | highest numbered scalar or assc |
| `DIF_VAR_OTHER_MIN` | lowest numbered scalar or assc |
| `DIF_VAR_OTHER_UBASE` | lowest user-defined scalar or assc |
| `DIF_VAR_PID` | process ID |
| `DIF_VAR_PPID` | parent process ID |
| `DIF_VAR_PROBEFUNC` | probe function |
| `DIF_VAR_PROBEMOD` | probe module |
| `DIF_VAR_PROBENAME` | probe name |
| `DIF_VAR_PROBEPROV` | probe provider |
| `DIF_VAR_PTHREAD_SELF` | Apple specific `PTHREAD_SELF` (Not currently supported!) |
| `DIF_VAR_REGS` | registers array |
| `DIF_VAR_STACKDEPTH` | stack depth |
| `DIF_VAR_TID` | (per-process) thread ID |
| `DIF_VAR_TIMESTAMP` | timestamp |
| `DIF_VAR_UCALLER` | user-level caller |
| `DIF_VAR_UID` | process user ID |
| `DIF_VAR_UREGS` | user registers array |
| `DIF_VAR_USTACKDEPTH` | user-land stack depth |
| `DIF_VAR_VCYCLES` | virtual cycles |
| `DIF_VAR_VINSTRS` | virtual instructions |
| `DIF_VAR_VMREGS` | virtual machine registers array |
| `DIF_VAR_VTIMESTAMP` | virtual timestamp |
| `DIF_VAR_WALLTIMESTAMP` | wall-clock timestamp |
| `DIF_VAR_ZONENAME` | zone name associated with process |
| `DIF_VARIABLE_MAX` | highest variable identifier |
| `DIF_VERSION` | latest DIF instruction set version |
| `DIF_VERSION_1` | DIF version 1: Solaris 10 Beta |
| `DIF_VERSION_2` | DIF version 2: Solaris 10 FCS |
| `DIFV_F_MOD` | variable is written by DIFO |
| `DIFV_F_REF` | variable is referenced by DIFO |
| `DIFV_KIND_ARRAY` | variable is an array of quantities |
| `DIFV_KIND_SCALAR` | variable is a scalar quantity |
| `DIFV_SCOPE_GLOBAL` | variable has global scope |
| `DIFV_SCOPE_LOCAL` | variable has local scope |
| `DIFV_SCOPE_THREAD` | variable has thread scope |
| `DIR_MNTSTATUS_MNTPOINT` | `ATTR_DIR_MOUNTSTATUS` Flags: |
| `DIRBLKSIZ` | definitions for library routines operating on directories. |
| `DIRTYPE` | Directory type flag. |
| `DK_FEATURE_BARRIER` | Definitions |
| `DKIO_DONE` | The Kernel Debug modifiers for the `DBG_DKRW` sub class |
| `DKIO_THROTTLE` | Deprecated, still provided so `fs_usage` doesn't break |
| `DOF_ENCODE_NONE` | `DOF_ID_ENCODING` |
| `DOF_FL_VALID` | mask of all valid `dofh_flags` bits |
| `DOF_ID_DIFIREG` | DIF integer registers used by compiler |
| `DOF_ID_DIFTREG` | DIF tuple registers used by compiler |
| `DOF_ID_DIFVERS` | DIF instruction set version |
| `DOF_ID_ENCODING` | DOF data encoding (see below) |
| `DOF_ID_MAG0` | first byte of magic number |
| `DOF_ID_MAG1` | second byte of magic number |
| `DOF_ID_MAG2` | third byte of magic number |
| `DOF_ID_MAG3` | fourth byte of magic number |
| `DOF_ID_MODEL` | DOF data model (see below) |
| `DOF_ID_PAD` | start of padding bytes (all zeroes) |
| `DOF_ID_SIZE` | total size of `dofh_ident`[] in bytes |
| `DOF_ID_VERSION` | DOF file format major version (see below) |
| `DOF_MAG_MAG0` | `DOF_ID_MAG`[0-3] |
| `DOF_MODEL_NONE` | `DOF_ID_MODEL` |
| `DOF_RELO_NONE` | empty relocation entry |
| `DOF_RELO_SETX` | relocate setx value |
| `DOF_SECF_LOAD` | section should be loaded |
| `DOF_SECIDX_NONE` | null value for section indices |
| `DOF_SECT_ACTDESC` | `dof_actdesc_t` array |
| `DOF_SECT_COMMENTS` | compiler comments |
| `DOF_SECT_DIF` | `uint32_t` array of byte code |
| `DOF_SECT_DIFOHDR` | `dof_difohdr_t` (variable length) |
| `DOF_SECT_ECBDESC` | `dof_ecbdesc_t` |
| `DOF_SECT_INTTAB` | `uint64_t` array |
| `DOF_SECT_KRELHDR` | `dof_relohdr_t` (kernel relocations) |
| `DOF_SECT_NONE` | null section |
| `DOF_SECT_OPTDESC` | `dof_optdesc_t` array |
| `DOF_SECT_PRARGS` | `uint8_t` array (probe arg mappings) |
| `DOF_SECT_PRENOFFS` | `uint32_t` array (enabled offsets) |
| `DOF_SECT_PREXPORT` | `dof_secidx_t` array (exported objs) |
| `DOF_SECT_PROBEDESC` | `dof_probedesc_t` |
| `DOF_SECT_PROBES` | `dof_probe_t` array |
| `DOF_SECT_PROFFS` | `uint32_t` array (probe arg offsets) |
| `DOF_SECT_PROVIDER` | `dof_provider_t` |
| `DOF_SECT_RELTAB` | `dof_relodesc_t` array |
| `DOF_SECT_SOURCE` | D program source code |
| `DOF_SECT_STRTAB` | string table |
| `DOF_SECT_TYPTAB` | `dtrace_diftype_t` array |
| `DOF_SECT_URELHDR` | `dof_relohdr_t` (user relocations) |
| `DOF_SECT_UTSNAME` | struct utsname |
| `DOF_SECT_VARTAB` | `dtrace_difv_t` array |
| `DOF_SECT_XLEXPORT` | `dof_xlator_t` |
| `DOF_SECT_XLIMPORT` | `dof_xlator_t` |
| `DOF_SECT_XLMEMBERS` | `dof_xlmember_t` array |
| `DOF_SECT_XLTAB` | `dof_xlref_t` array |
| `DOF_STRIDX_NONE` | null value for string indices |
| `DOF_VERSION` | Latest DOF version |
| `DOF_VERSION_1` | DOF version 1: Solaris 10 FCS |
| `DOF_VERSION_2` | DOF version 2: Solaris Express 6/06 |
| `DOF_VERSION_3` | DOF version 3: Minimum version for Leopard |
| `DST_AUST` | Australian style dst |
| `DST_CAN` | Canada |
| `DST_EET` | Eastern European dst |
| `DST_MET` | Middle European dst |
| `DST_NONE` | not on dst |
| `DST_USA` | USA style dst |
| `DST_WET` | Western European dst |
| `DT_AARCH64_MEMTAG_MODE` | TODO: upstreamed to FreeBSD as https://github.com/freebsd/freebsd-src/pull/1141/. |
| `DT_ANDROID_REL` | `DT_LOOS` + 2 |
| `DT_ANDROID_RELA` | `DT_LOOS` + 4 |
| `DT_ANDROID_RELASZ` | `DT_LOOS` + 5 |
| `DT_ANDROID_RELSZ` | `DT_LOOS` + 3 |
| `DT_BLK` | `d_type` value for a block device. |
| `DT_CHR` | `d_type` value for a character device. |
| `DT_DIR` | `d_type` value for a directory. |
| `DT_FIFO` | `d_type` value for a FIFO. |
| `DT_LNK` | `d_type` value for a symbolic link. |
| `DT_REG` | `d_type` value for a regular file. |
| `DT_SOCK` | `d_type` value for a socket. |
| `DT_UNKNOWN` | `d_type` value when the type is not known. |
| `DTF_HIDEW` | hide whiteout entries |
| `DTF_NODUP` | don't return duplicate names |
| `DTF_REWIND` | rewind after reading union stack |
| `DTRACE_AGGIDNONE` | invalid aggregation identifier |
| `DTRACE_AGGVARIDNONE` | invalid aggregation variable ID |
| `DTRACE_ARGNONE` | invalid argument index |
| `DTRACE_CACHEIDNONE` | invalid predicate cache |
| `DTRACE_CLASS_COMMON` | common to all systems |
| `DTRACE_CLASS_CPU` | CPU-module-specific |
| `DTRACE_CLASS_GROUP` | hardware-group-specific (uname -m) |
| `DTRACE_CLASS_ISA` | ISA-specific (uname -p) |
| `DTRACE_CLASS_MAX` | maximum valid class |
| `DTRACE_CLASS_PLATFORM` | platform-specific (uname -i) |
| `DTRACE_CLASS_UNKNOWN` | unknown architectural dependency |
| `DTRACE_CPUALL` | all CPUs |
| `DTRACE_EPIDNONE` | invalid enabled probe identifier |
| `DTRACE_IDNONE` | invalid probe identifier |
| `DTRACE_LLQUANTIZE_NSTEPMASK` | The largest `u16`, 65535. |
| `DTRACE_METAPROVNONE` | invalid meta-provider identifier |
| `DTRACE_PROVNONE` | invalid provider identifier |
| `DTRACE_STABILITY_EVOLVING` | less rapidly changing |
| `DTRACE_STABILITY_EXTERNAL` | not controlled by Sun |
| `DTRACE_STABILITY_INTERNAL` | private to DTrace itself |
| `DTRACE_STABILITY_MAX` | maximum valid stability |
| `DTRACE_STABILITY_OBSOLETE` | scheduled for removal |
| `DTRACE_STABILITY_PRIVATE` | private to Sun (see docs) |
| `DTRACE_STABILITY_STABLE` | mature interface from Sun |
| `DTRACE_STABILITY_STANDARD` | industry standard |
| `DTRACE_STABILITY_UNSTABLE` | new or rapidly changing |
| `DTRACE_WAKE_BUF_LIMIT` | dtrace client woke up because of a over limit buffer |
| `DTRACE_WAKE_TIMEOUT` | dtrace client woke up because of a timeout |
| `DTRACEACT_AGGREGATION` | DTrace Aggregating Actions |
| `DTRACEACT_APPLEBINARY` | Apple DT perf. tool action |
| `DTRACEACT_DIFEXPR` | action is DIF expression |
| `DTRACEACT_EXIT` | `exit()` action |
| `DTRACEACT_LIBACT` | library-controlled action |
| `DTRACEACT_NONE` | no action |
| `DTRACEACT_PIDRESUME` | Dtrace `stop()` will `task_suspend` the currently running process. |
| `DTRACEACT_PRINTA` | `printa()` action |
| `DTRACEACT_PRINTF` | `printf` action |
| `DTRACEACT_TRACEMEM` | `tracemem()` action |
| `DTRACEACT_TRACEMEM_DYNSIZE` | dynamic `tracemem()` size |
| `DTRACEFLT_BADADDR` | Bad address |
| `DTRACEFLT_BADALIGN` | Bad alignment |
| `DTRACEFLT_BADSTACK` | Bad stack |
| `DTRACEFLT_DIVZERO` | Divide-by-zero |
| `DTRACEFLT_ILLOP` | Illegal operation |
| `DTRACEFLT_KPRIV` | Illegal kernel access |
| `DTRACEFLT_LIBRARY` | Library-level fault |
| `DTRACEFLT_NOSCRATCH` | Out of scratch space |
| `DTRACEFLT_TUPOFLOW` | Tuple stack overflow |
| `DTRACEFLT_UNKNOWN` | Unknown fault |
| `DTRACEFLT_UPRIV` | Illegal user access |
| `DTRACEHIOC_ADDDOF` | add helper DOF |
| `DTRACEHIOC_REMOVE` | remove helper |
| `DTRACEIOC` | coding this as `IOC_VOID` allows this driver to handle its own copyin/copuout |
| `DTRACEIOC_AGGDESC` | get agg. desc. |
| `DTRACEIOC_AGGSNAP` | snapshot agg. |
| `DTRACEIOC_BUFSNAP` | snapshot buffer |
| `DTRACEIOC_CONF` | get config. |
| `DTRACEIOC_DOFGET` | get DOF |
| `DTRACEIOC_ENABLE` | enable probes |
| `DTRACEIOC_EPROBE` | get eprobe desc. |
| `DTRACEIOC_FORMAT` | get format str |
| `DTRACEIOC_GO` | start tracing |
| `DTRACEIOC_MODUUIDSLIST` | APPLE ONLY, query for modules with missing symbols |
| `DTRACEIOC_PROBEARG` | get probe arg |
| `DTRACEIOC_PROBEMATCH` | match probes |
| `DTRACEIOC_PROBES` | probe query |
| `DTRACEIOC_PROCWAITFOR` | APPLE ONLY, wait for process exec |
| `DTRACEIOC_PROVIDER` | provider query |
| `DTRACEIOC_PROVMODSYMS` | APPLE ONLY, provide missing symbols for a given module |
| `DTRACEIOC_REPLICATE` | replicate enab |
| `DTRACEIOC_SIGNAL` | APPLE ONLY, signal sleeping process |
| `DTRACEIOC_SLEEP` | APPLE ONLY, sleep |
| `DTRACEIOC_STATUS` | get status |
| `DTRACEIOC_STOP` | stop tracing |
| `DTRACEMNR_DTRACE` | node for DTrace ops |
| `DTRACEMNR_HELPER` | node for helpers |
| `DTRACEMNRN_CLONE` | first clone minor |
| `DTRACEMNRN_DTRACE` | minor for DTrace ops |
| `DTRACEMNRN_HELPER` | minor for helpers |
| `DTRACEOPT_AGGHIST` | histogram aggregation output |
| `DTRACEOPT_AGGPACK` | packed aggregation output |
| `DTRACEOPT_AGGRATE` | aggregation snapshot rate |
| `DTRACEOPT_AGGSIZE` | aggregation size |
| `DTRACEOPT_AGGSORTKEY` | sort aggregations by key |
| `DTRACEOPT_AGGSORTKEYPOS` | agg. key position to sort on |
| `DTRACEOPT_AGGSORTPOS` | agg. position to sort on |
| `DTRACEOPT_AGGSORTREV` | reverse-sort aggregations |
| `DTRACEOPT_AGGZOOM` | zoomed aggregation scaling |
| `DTRACEOPT_BUFLIMIT` | buffer signaling limit in % of the size |
| `DTRACEOPT_BUFPOLICY` | buffer policy |
| `DTRACEOPT_BUFPOLICY_FILL` | fill buffer, then stop |
| `DTRACEOPT_BUFPOLICY_RING` | ring buffer |
| `DTRACEOPT_BUFPOLICY_SWITCH` | switch buffers |
| `DTRACEOPT_BUFRESIZE` | buffer resizing policy |
| `DTRACEOPT_BUFRESIZE_AUTO` | automatic resizing |
| `DTRACEOPT_BUFRESIZE_MANUAL` | manual resizing |
| `DTRACEOPT_BUFSIZE` | buffer size |
| `DTRACEOPT_CLEANRATE` | dynvar cleaning rate |
| `DTRACEOPT_CPU` | CPU to trace |
| `DTRACEOPT_DESTRUCTIVE` | destructive actions allowed |
| `DTRACEOPT_DYNVARSIZE` | dynamic variable size |
| `DTRACEOPT_FLOWINDENT` | indent function entry/return |
| `DTRACEOPT_GRABANON` | grab anonymous state, if any |
| `DTRACEOPT_JSTACKFRAMES` | number of `jstack()` frames |
| `DTRACEOPT_JSTACKSTRSIZE` | size of `jstack()` string table |
| `DTRACEOPT_MAX` | number of options |
| `DTRACEOPT_NSPEC` | number of speculations |
| `DTRACEOPT_QUIET` | only output explicitly traced data |
| `DTRACEOPT_RAWBYTES` | always print bytes in raw form |
| `DTRACEOPT_SPECSIZE` | speculation size |
| `DTRACEOPT_STACKFRAMES` | number of stack frames |
| `DTRACEOPT_STACKINDENT` | output indent for stack traces |
| `DTRACEOPT_STACKSYMBOLS` | clear to prevent stack symbolication |
| `DTRACEOPT_STATUSRATE` | status rate |
| `DTRACEOPT_STRSIZE` | string size |
| `DTRACEOPT_SWITCHRATE` | buffer switching rate |
| `DTRACEOPT_TEMPORAL` | temporally ordered output |
| `DTRACEOPT_UNSET` | unset option |
| `DTRACEOPT_USTACKFRAMES` | number of user stack frames |
| `EAI_ADDRFAMILY` | address family for hostname not supported |
| `EAI_AGAIN` | temporary failure in name resolution |
| `EAI_ALLDONE` | All requests done. |
| `EAI_BADFLAGS` | invalid value for `ai_flags` |
| `EAI_BADHINTS` | invalid value for hints |
| `EAI_CANCELED` | Request canceled. |
| `EAI_FAIL` | non-recoverable failure in name resolution |
| `EAI_FAMILY` | `ai_family` not supported |
| `EAI_IDN_ENCODE` | IDN encoding failed. |
| `EAI_INPROGRESS` | Processing request in progress. |
| `EAI_INTR` | Interrupted by a signal. |
| `EAI_MEMORY` | memory allocation failure |
| `EAI_NODATA` | no address associated with hostname |
| `EAI_NONAME` | hostname nor servname provided, or not known |
| `EAI_NOTCANCELED` | Request not canceled. |
| `EAI_OVERFLOW` | argument buffer overflow |
| `EAI_PROTOCOL` | resolved protocol is unknown |
| `EAI_SERVICE` | servname not supported for `ai_socktype` |
| `EAI_SOCKTYPE` | `ai_socktype` not supported |
| `EAI_SYSTEM` | system error returned in errno |
| `EF_IS_PURGEABLE` | file is purgeable |
| `EF_IS_SPARSE` | file has at least one sparse region |
| `EF_IS_SYNC_ROOT` | file is a sync root for iCloud |
| `EF_IS_SYNTHETIC` | a synthetic directory/symlink |
| `EF_MAY_SHARE_BLOCKS` | file may share blocks with another file |
| `EF_NO_XATTRS` | file has no xattrs at all |
| `EF_RISCV_FLOAT_ABI` | FreeBSD spells this slightly differently to Linux. |
| `EF_SHARES_ALL_BLOCKS` | file shares all of its blocks with another file |
| `EFD_CLOEXEC` | The `eventfd` flag for a close-on-exec file descriptor. |
| `EFD_NONBLOCK` | The `eventfd` flag for a non-blocking file descriptor. |
| `EFD_SEMAPHORE` | The `eventfd` flag to provide semaphore-like semantics for reads. |
| `ENOTSUP` | On Linux, ENOTSUP and EOPNOTSUPP are the same despite POSIX saying they should be distinct. |
| `EPROC_CTTY` | controlling tty vnode active |
| `EPROC_SLEADER` | session leader |
| `ETHER_ADDR_LEN` | length of an Ethernet address |
| `ETHER_CRC_LEN` | length of the Ethernet CRC |
| `ETHER_MAX_LEN` | maximum frame length, including CRC |
| `ETHER_MAX_LEN_JUMBO` | maximum jumbo frame len, including CRC |
| `ETHER_MIN_LEN` | minimum frame length, including CRC |
| `ETHER_TYPE_LEN` | length of the Ethernet type field |
| `ETHERTYPE_AARP` | AppleTalk ARP |
| `ETHERTYPE_AT` | AppleTalk protocol |
| `ETHERTYPE_PUP` | Xerox PUP |
| `ETHERTYPE_SPRITE` | Sprite |
| `EV_ADD` | add event to kq (implies enable) |
| `EV_CLEAR` | clear event state after reporting |
| `EV_DELETE` | delete event from kq |
| `EV_DISABLE` | disable event (not reported) |
| `EV_DISPATCH` | disable event after reporting |
| `EV_ENABLE` | enable event |
| `EV_EOF` | EOF detected |
| `EV_ERROR` | error, data contains errno |
| `EV_FLAG0` | filter-specific flag |
| `EV_FLAG1` | filter-specific flag |
| `EV_ONESHOT` | only report one occurrence |
| `EV_OOBAND` | filter-specific flag |
| `EV_POLL` | Filter specific flags for `EVFILT_READ` |
| `EV_RECEIPT` | force immediate event output ... with or without `EV_ERROR` ... use `KEVENT_FLAG_ERROR_EVENTS` on syscalls supporting flags |
| `EV_SYSFLAGS` | reserved by system |
| `EV_UDATA_SPECIFIC` | unique kevent per udata value |
| `EV_VANISHED` | report that source has vanished ... only valid with `EV_DISPATCH2` |
| `EVFILT_AIO` | attached to aio requests |
| `EVFILT_EXCEPT` | Exception events |
| `EVFILT_FS` | Filesystem events |
| `EVFILT_LIO` | attached to lio requests |
| `EVFILT_MACHPORT` | Mach portsets |
| `EVFILT_PROC` | attached to struct proc |
| `EVFILT_READ` | Filter types |
| `EVFILT_SIGNAL` | attached to struct proc |
| `EVFILT_THREADMARKER` | Internal use only |
| `EVFILT_TIMER` | timers |
| `EVFILT_USER` | User events |
| `EVFILT_VM` | Virtual memory events |
| `EVFILT_VNODE` | attached to vnodes |
| `EX__BASE` | Base value for error messages. |
| `EX__MAX` | Maximum listed value. |
| `EX_CANTCREAT` | Can't create (user) output file. |
| `EX_CONFIG` | Configuration error. |
| `EX_DATAERR` | Data format error. |
| `EX_IOERR` | Input/output error. |
| `EX_NOHOST` | The specified host did not exist. |
| `EX_NOINPUT` | Cannot open input. |
| `EX_NOPERM` | Permission denied. |
| `EX_NOUSER` | The specified user did not exist. |
| `EX_OK` | Successful termination. |
| `EX_OSERR` | An operating system error has been detected. |
| `EX_OSFILE` | Critical OS file error. |
| `EX_PROTOCOL` | Remote error in protocol. |
| `EX_SOFTWARE` | An internal software error has been detected. |
| `EX_TEMPFAIL` | Temporary failure; user is invited to retry. |
| `EX_UNAVAILABLE` | A service is unavailable. |
| `EX_USAGE` | Command line usage error. |
| `F_GETLK64` | Flag for `flock`. |
| `F_SETLK64` | Flag for `flock`. |
| `F_SETLKW64` | Flag for `flock`. |
| `FE_DENORMALOPERAND` | `FE_DENORMALOPERAND` An Intel-specific flag that is raised when an operand to a floating-point arithmetic operation is denormal, or a single- or double-precision denormal value is loaded on the x87... |
| `FE_FLUSHTOZERO` | `FE_FLUSHTOZERO` An ARM-specific flag that is raised when a denormal is flushed to zero. |
| `FIFOTYPE` | FIFO special file type flag. |
| `FLT_EVAL_METHOD` | Characteristics of floating point types, C99 5.2.4.2.2 |
| `FNM_CASEFOLD` | `fnmatch` flag for a case-insensitive search. |
| `FNM_EXTMATCH` | Use ksh-like extended matching. |
| `FNM_FILE_NAME` | Synonym for `FNM_PATHNAME`: slashes must be matched by slashes. |
| `FNM_IGNORECASE` | Synonym for `FNM_CASEFOLD`: case-insensitive search. |
| `FNM_LEADING_DIR` | `fnmatch` flag to ignore /... after a match. |
| `FNM_NOESCAPE` | `fnmatch` flag to disable backslash escaping. |
| `FNM_NOMATCH` | Returned by `fnmatch` if matching failed. |
| `FNM_NOSYS` | Returned by `fnmatch` if the function is not supported. |
| `FNM_PATHNAME` | `fnmatch` flag to ensure that slashes must be matched by slashes. |
| `FNM_PERIOD` | `fnmatch` flag to ensure that periods must be matched by periods. |
| `FP_ILOGBNAN` | The largest `s32`, 2147483647. |
| `FP_QNAN` | Taxonomy of floating point data types |
| `FP_SNAN` | Taxonomy of floating point data types |
| `FP_SUPERNORMAL` | legacy PowerPC support; this is otherwise unused |
| `FSETLOCKING_BYCALLER` | `__fsetlocking()` constant to set locking to be maintained by the caller. |
| `FSETLOCKING_INTERNAL` | `__fsetlocking()` constant to set locking to be maintained by stdio. |
| `FSETLOCKING_QUERY` | `__fsetlocking()` constant to query locking type. |
| `FSOPT_PACK_INVAL_ATTRS` | The following option only valid when requesting `ATTR_CMN_RETURNED_ATTRS` |
| `FSRW_BIO_ACQUIRE_ERROR` | 0x3010620 |
| `FSRW_BIO_BIODONE` | 0x301060c |
| `FSRW_BIO_BRELSE` | 0x3010610 |
| `FSRW_BIO_BRELSE_SHADOW` | 0x3010640 |
| `FSRW_BIO_BUF_INVALIDATEBLKS` | 0x301063c |
| `FSRW_BIO_CREATE_SHADOW` | 0x3010634 |
| `FSRW_BIO_DUMPED_BUF` | 0x3010618 |
| `FSRW_BIO_FLUSHDIRTY` | 0x301062c |
| `FSRW_BIO_GETBLK` | 0x3010608 |
| `FSRW_BIO_GETBLK_LIST_REQ` | 0x3010604 |
| `FSRW_BIO_GETBLK_MSLEEP` | 0x3010630 |
| `FSRW_BIO_MAKE_PRIVATE` | 0x3010638 |
| `FSRW_BIO_RECOVERED_BUF` | 0x3010614 |
| `FSRW_BIO_WRITE_ASYNC` | 0x3010624 |
| `FSRW_BIO_WRITE_DELAYED` | 0x301061c |
| `FSRW_BIO_WRITE_LIST_REQ` | 0x3010600 |
| `FSRW_BIO_WRITE_SYNC` | 0x3010628 |
| `FSRW_CL_ADV_ABORT1` | 0x30100f8 |
| `FSRW_CL_ADV_ABORT2` | 0x30100fc |
| `FSRW_CL_ADV_FAULT_LIST` | 0x30100f4 |
| `FSRW_CL_ADVISORY_RD` | 0x30100f0 |
| `FSRW_CL_BP` | 0x301004c |
| `FSRW_CL_CMAP` | 0x3010060 |
| `FSRW_CL_DRT_6` | 0x301015c |
| `FSRW_CL_DRT_ALLOCTABLE` | 0x3010150 |
| `FSRW_CL_DRT_EMPTYFREE` | 0x3010148 |
| `FSRW_CL_DRT_FREETABLE` | 0x3010160 |
| `FSRW_CL_DRT_INSERT` | 0x3010154 |
| `FSRW_CL_DRT_MARK` | 0x3010158 |
| `FSRW_CL_DRT_RETCLUSTER` | 0x301014c |
| `FSRW_CL_IO` | 0x3010058 |
| `FSRW_CL_IO_TYPE` | 0x3010178 |
| `FSRW_CL_IOABORT` | 0x3010070 |
| `FSRW_CL_IODONE` | 0x3010050 |
| `FSRW_CL_IODONE_FINISH` | 0x3010064 |
| `FSRW_CL_IOREAD` | 0x3010068 |
| `FSRW_CL_IOWRITE` | 0x301006c |
| `FSRW_CL_NCPR_CLIO` | 0x3010124 |
| `FSRW_CL_NCPR_GETUPL` | 0x3010120 |
| `FSRW_CL_NCPR_UIOMV` | 0x301011c |
| `FSRW_CL_NCPW_CLIO` | 0x3010134 |
| `FSRW_CL_NCPW_GETUPL` | 0x3010130 |
| `FSRW_CL_PAGEIN` | 0x30100e0 |
| `FSRW_CL_PAGEOUT` | 0x30100d0 |
| `FSRW_CL_PHYS_UIOMOVE` | 0x3010088 |
| `FSRW_CL_PUSH` | 0x30100d4 |
| `FSRW_CL_PUSH_SPARSE_SYNC` | 0x30100dc |
| `FSRW_CL_PUSH_SPARSE_WAIT` | 0x30100d8 |
| `FSRW_CL_RD_AHEAD` | 0x30100c0 |
| `FSRW_CL_RD_PREFABORT` | 0x30100c8 |
| `FSRW_CL_RD_PREFETCH` | 0x30100c4 |
| `FSRW_CL_READ_ABORT` | 0x301007c |
| `FSRW_CL_READ_COMMIT` | 0x301008c |
| `FSRW_CL_READ_CONTIG_GETUPL` | 0x3010170 |
| `FSRW_CL_READ_COPY` | 0x3010080 |
| `FSRW_CL_READ_DIRECT` | 0x3010118 |
| `FSRW_CL_READ_LIST_REQ` | 0x3010084 |
| `FSRW_CL_RELEASE` | 0x3010144 |
| `FSRW_CL_SPARSE_ADD` | 0x3010140 |
| `FSRW_CL_SPARSE_COLLECT` | 0x3010138 |
| `FSRW_CL_SPARSE_PUSH` | 0x301013c |
| `FSRW_CL_TRY_PUSH` | 0x30100e4 |
| `FSRW_CL_UBC_DUMP` | 0x3010054 |
| `FSRW_CL_VNODE_WAITFORWRITES` | 0x3010280 |
| `FSRW_CL_WAIT_IO` | 0x301017c |
| `FSRW_CL_WRDEL_COMMIT` | 0x3010078 |
| `FSRW_CL_WRITE_ABORT` | 0x30100b4 |
| `FSRW_CL_WRITE_CONTIG_GETUPL` | 0x3010174 |
| `FSRW_CL_WRITE_COPY` | 0x30100a0 |
| `FSRW_CL_WRITE_DELAYED` | 0x30100b0 |
| `FSRW_CL_WRITE_DIRECT` | 0x301012c |
| `FSRW_CL_WRITE_LIST_REQ` | 0x30100a4 |
| `FSRW_CL_WRITE_UIOMOVE` | 0x30100a8 |
| `FSRW_CL_WRITE_ZEROS` | 0x30100ac |
| `FSRW_CL_WRITEPUSH` | 0x30100cc |
| `FSRW_CL_ZERO` | 0x301005c |
| `FSRW_CL_ZERO_COMMIT` | 0x3010074 |
| `FSRW_CL_ZERO_INFO` | 0x30100b8 |
| `FST_EOF` | end-of-file offset |
| `FTS_AGAIN` | read node again |
| `FTS_COMFOLLOW` | follow command line symlinks |
| `FTS_D` | preorder directory |
| `FTS_DC` | directory that causes cycles |
| `FTS_DEFAULT` | none of the above |
| `FTS_DNR` | unreadable directory |
| `FTS_DONTCHDIR` | don't chdir .. to the parent |
| `FTS_DOT` | dot or dot-dot |
| `FTS_DP` | postorder directory |
| `FTS_ERR` | error; errno is set |
| `FTS_F` | regular file |
| `FTS_FOLLOW` | follow symbolic link |
| `FTS_FOR_FTW` | (private) fts is being called by ftw/nftw |
| `FTS_INIT` | initialized only |
| `FTS_LOGICAL` | logical walk |
| `FTS_NAMEONLY` | (private) child names only |
| `FTS_NOCHDIR` | don't change directories |
| `FTS_NOINSTR` | no instructions |
| `FTS_NOSTAT` | don't get stat info |
| `FTS_NS` | stat(2) failed |
| `FTS_NSOK` | no stat(2) requested |
| `FTS_OPTIONMASK` | valid user option mask |
| `FTS_PHYSICAL` | physical walk |
| `FTS_SEEDOT` | return dot and dot-dot |
| `FTS_SKIP` | discard node |
| `FTS_SL` | symbolic link |
| `FTS_SLNONE` | symbolic link without target |
| `FTS_STOP` | (private) unrecoverable error |
| `FTS_SYMFOLLOW` | followed a symlink to get here |
| `FTS_W` | whiteout object |
| `FTS_WHITEOUT` | return whiteout information |
| `FTS_XDEV` | don't cross devices |
| `FTW_CHDIR` | Change to a directory before reading it. |
| `FTW_D` | Directory. |
| `FTW_DEPTH` | Subdirs visited before the dir itself. |
| `FTW_DNR` | Directory without read permission. |
| `FTW_DP` | Directory with subdirectories visited. |
| `FTW_F` | File. |
| `FTW_MOUNT` | The walk does not cross a mount point. |
| `FTW_NS` | Unknown type; `stat_t` failed. |
| `FTW_PHYS` | Physical walk, don't follow sym links. |
| `FTW_SL` | Symbolic link. |
| `FTW_SLN` | Sym link that names a nonexistent file. |
| `GAI_WAIT` | Lookup mode. |
| `GLOB_ABEND` | Previous versions of this file defined `GLOB_ABEND` instead of `GLOB_ABORTED`. |
| `GLOB_ABORTED` | Unignored error. |
| `GLOB_ALTDIRFUNC` | Use `gl_opendir` et al functions. |
| `GLOB_APPEND` | Append to output from previous call. |
| `GLOB_BRACE` | Expand "{a,b}" to "a" "b". |
| `GLOB_DOOFFS` | Prepend `gl_offs` null pointers (leaving space for exec, say). |
| `GLOB_ERR` | Return on error. |
| `GLOB_LIMIT` | limit number of returned paths |
| `GLOB_MAGCHAR` | Set in `gl_flags` if any metachars seen. |
| `GLOB_MARK` | Append "/" to the names of returned directories. |
| `GLOB_MAXPATH` | source compatibility, these are the old names |
| `GLOB_NOCHECK` | Return pattern itself if nothing matches. |
| `GLOB_NOESCAPE` | Disable backslash escaping. |
| `GLOB_NOMAGIC` | If no magic chars, return the pattern. |
| `GLOB_NOMATCH` | No match and `GLOB_NOCHECK` was not set. |
| `GLOB_NOSORT` | Don't sort. |
| `GLOB_NOSPACE` | Malloc call failed. |
| `GLOB_NOSYS` | Not implemented. |
| `GLOB_ONLYDIR` | Match only directories. |
| `GLOB_PERIOD` | Leading `.` can be matched by metachars. |
| `GLOB_QUOTE` | Quote special chars with \. |
| `GLOB_TILDE` | Expand ~user and ~ to home directories. |
| `GLOB_TILDE_CHECK` | Like `GLOB_TILDE` but return an error if the user name is not available. |
| `GMON_PROF_ON` | Possible states of profiling. |
| `GPROF_COUNT` | struct: profile tick count buffer |
| `GPROF_FROMS` | struct: from location hash bucket |
| `GPROF_GMONPARAM` | struct: profiling parameters (see above) |
| `GPROF_STATE` | int: profiling enabling variable |
| `GPROF_TOS` | struct: destination/count structure |
| `GRP_MASKOS` | http://www.sco.com/developers/gabi/latest/ch4.sheader.html |
| `HASHFRACTION` | Fraction of text space to allocate for from hash buckets. |
| `HISTFRACTION` | fraction of text space to allocate for histogram counters here, 1/2 |
| `HOST_NOT_FOUND` | Authoritative Answer Host not found |
| `HV_X86_ENTER` | Codes for x86 Hypervisor (`DBG_MACH_HV`) |
| `HW_AVAILCPU` | int: number of available CPUs |
| `HW_BUS_FREQ` | int: Bus Frequency |
| `HW_BYTEORDER` | int: machine byte order |
| `HW_CACHELINE` | int: Cache Line Size in Bytes |
| `HW_CPU_FREQ` | int: CPU Frequency |
| `HW_DISKNAMES` | strings: disk drive names |
| `HW_DISKSTATS` | struct: diskstats[] |
| `HW_EPOCH` | int: 0 for Legacy, else NewWorld |
| `HW_FLOATINGPT` | int: has HW floating point? |
| `HW_L1DCACHESIZE` | int: L1 D Cache Size in Bytes |
| `HW_L1ICACHESIZE` | int: L1 I Cache Size in Bytes |
| `HW_L2CACHESIZE` | int: L2 Cache Size in Bytes |
| `HW_L2SETTINGS` | int: L2 Cache Settings |
| `HW_L3CACHESIZE` | int: L3 Cache Size in Bytes |
| `HW_L3SETTINGS` | int: L3 Cache Settings |
| `HW_MACHINE` | string: machine class (deprecated: use `HW_PRODUCT`) |
| `HW_MACHINE_ARCH` | string: machine architecture |
| `HW_MAXID` | number of valid hw ids |
| `HW_MEMSIZE` | `uint64_t`: physical ram size |
| `HW_MODEL` | string: specific machine model (deprecated: use `HW_TARGET`) |
| `HW_NCPU` | int: number of cpus |
| `HW_PAGESIZE` | int: software page size |
| `HW_PHYSMEM` | int: total memory |
| `HW_PRODUCT` | string: product identifier |
| `HW_TARGET` | string: model identifier |
| `HW_TB_FREQ` | int: Bus Frequency |
| `HW_USERMEM` | int: non-kernel memory |
| `HW_VECTORUNIT` | int: has HW vector unit? |
| `ICMP6_DST_UNREACH` | dest unreachable, codes: |
| `ICMP6_DST_UNREACH_ADDR` | address unreachable |
| `ICMP6_DST_UNREACH_ADMIN` | administratively prohibited |
| `ICMP6_DST_UNREACH_BEYONDSCOPE` | beyond scope of source address |
| `ICMP6_DST_UNREACH_NOPORT` | port unreachable |
| `ICMP6_DST_UNREACH_NOROUTE` | no route to destination |
| `ICMP6_DST_UNREACH_NOTNEIGHBOR` | not a neighbor(obsolete) |
| `ICMP6_DST_UNREACH_POLICY` | source address failed ingress/egress policy |
| `ICMP6_DST_UNREACH_REJROUTE` | reject route to destination |
| `ICMP6_DST_UNREACH_SOURCERT` | error in source routing header |
| `ICMP6_ECHO_REPLY` | echo reply |
| `ICMP6_ECHO_REQUEST` | echo service |
| `ICMP6_FILTER` | BEGIN android-changed Linux and *BSD kernels use opposite values to indicate pass/block in ICMPv6 filters, and assign a different value to the `ICMP6_FILTER` sockopt. |
| `ICMP6_FQDN_QUERY` | FQDN query |
| `ICMP6_FQDN_REPLY` | FQDN reply |
| `ICMP6_INFOMSG_MASK` | all informational messages |
| `ICMP6_MEMBERSHIP_QUERY` | group membership query |
| `ICMP6_MEMBERSHIP_REDUCTION` | group membership termination |
| `ICMP6_MEMBERSHIP_REPORT` | group membership report |
| `ICMP6_NI_QUERY` | node information request |
| `ICMP6_NI_REFUSED` | node information request is refused |
| `ICMP6_NI_REPLY` | node information reply |
| `ICMP6_NI_SUBJ_FQDN` | Query Subject is a Domain name |
| `ICMP6_NI_SUBJ_IPV4` | Query Subject is an IPv4 address |
| `ICMP6_NI_SUBJ_IPV6` | Query Subject is an IPv6 address |
| `ICMP6_NI_SUCCESS` | node information successful reply |
| `ICMP6_NI_UNKNOWN` | unknown Qtype |
| `ICMP6_PACKET_TOO_BIG` | packet too big |
| `ICMP6_PARAM_PROB` | ip6 header bad |
| `ICMP6_PARAMPROB_HEADER` | erroneous header field |
| `ICMP6_PARAMPROB_NEXTHEADER` | unrecognized next header |
| `ICMP6_PARAMPROB_OPTION` | unrecognized option |
| `ICMP6_ROUTER_RENUMBERING` | router renumbering |
| `ICMP6_ROUTER_RENUMBERING_COMMAND` | rr command |
| `ICMP6_ROUTER_RENUMBERING_RESULT` | rr result |
| `ICMP6_ROUTER_RENUMBERING_SEQNUM_RESET` | rr seq num reset |
| `ICMP6_TIME_EXCEED_REASSEMBLY` | ttl==0 in reass |
| `ICMP6_TIME_EXCEED_TRANSIT` | ttl==0 in transit |
| `ICMP6_TIME_EXCEEDED` | time exceeded, code: |
| `ICMP6_WRUREPLY` | who are you reply |
| `ICMP6_WRUREQUEST` | who are you request |
| `ICMP_ADVLENMIN` | min |
| `ICMP_ALTHOSTADDR` | alternate host address |
| `ICMP_DATACONVERR` | data conversion error |
| `ICMP_IPV6_IAMHERE` | IPv6 i-am-here |
| `ICMP_IPV6_WHEREAREYOU` | IPv6 where-are-you |
| `ICMP_IREQ` | information request |
| `ICMP_IREQREPLY` | information reply |
| `ICMP_MASKLEN` | address mask |
| `ICMP_MASKREPLY` | address mask reply |
| `ICMP_MASKREQ` | address mask request |
| `ICMP_MINLEN` | abs minimum |
| `ICMP_MOBILE_REDIRECT` | mobile host redirect |
| `ICMP_MOBILE_REGREPLY` | mobile registration reply |
| `ICMP_MOBILE_REGREQUEST` | mobile registration req |
| `ICMP_PARAMPROB` | ip header bad |
| `ICMP_PARAMPROB_ERRATPTR` | req. opt. absent |
| `ICMP_PARAMPROB_LENGTH` | bad length |
| `ICMP_PARAMPROB_OPTABSENT` | req. opt. absent |
| `ICMP_PHOTURIS` | Photuris |
| `ICMP_PHOTURIS_AUTH_FAILED` | auth failed |
| `ICMP_PHOTURIS_DECRYPT_FAILED` | decrypt failed |
| `ICMP_PHOTURIS_UNKNOWN_INDEX` | unknown sec index |
| `ICMP_REDIRECT_HOST` | for host |
| `ICMP_REDIRECT_NET` | for network |
| `ICMP_REDIRECT_TOSHOST` | for tos and host |
| `ICMP_REDIRECT_TOSNET` | for tos and net |
| `ICMP_ROUTERADVERT` | router advertisement |
| `ICMP_ROUTERADVERT_NORMAL` | normal advertisement |
| `ICMP_ROUTERADVERT_NOROUTE_COMMON` | selective routing |
| `ICMP_ROUTERSOLICIT` | router solicitation |
| `ICMP_SKIP` | SKIP |
| `ICMP_SOURCEQUENCH` | packet lost, slow down |
| `ICMP_TIMXCEED` | time exceeded, code: |
| `ICMP_TIMXCEED_INTRANS` | ttl==0 in transit |
| `ICMP_TIMXCEED_REASS` | ttl==0 in reass |
| `ICMP_TRACEROUTE` | traceroute |
| `ICMP_TSLEN` | timestamp |
| `ICMP_TSTAMP` | timestamp request |
| `ICMP_TSTAMPREPLY` | timestamp reply |
| `ICMP_UNREACH` | dest unreachable, codes: |
| `ICMP_UNREACH_FILTER_PROHIB` | prohibited access |
| `ICMP_UNREACH_HOST` | bad host |
| `ICMP_UNREACH_HOST_PRECEDENCE` | precedence violat'n |
| `ICMP_UNREACH_HOST_PROHIB` | ditto |
| `ICMP_UNREACH_HOST_UNKNOWN` | unknown host |
| `ICMP_UNREACH_ISOLATED` | src host isolated |
| `ICMP_UNREACH_NEEDFRAG` | `IP_DF` caused drop |
| `ICMP_UNREACH_NET` | bad net |
| `ICMP_UNREACH_NET_PROHIB` | for crypto devs |
| `ICMP_UNREACH_NET_UNKNOWN` | unknown net |
| `ICMP_UNREACH_PORT` | bad port |
| `ICMP_UNREACH_PRECEDENCE_CUTOFF` | precedence cutoff |
| `ICMP_UNREACH_PROTOCOL` | bad protocol |
| `ICMP_UNREACH_SRCFAIL` | src route failed |
| `ICMP_UNREACH_TOSHOST` | bad tos for host |
| `ICMP_UNREACH_TOSNET` | bad tos for net |
| `ICMP_V6ADVLENMIN` | For IPv6 transition related ICMP errors. |
| `ICMPV6_PLD_MAXLEN` | `IPV6_MMTU` - sizeof(struct `ip6_hdr`) |
| `ICONV_TRIVIALP` | `iconvctl` request macros |
| `IGMP_DELAYING_MEMBER` | States for the IGMP v2 state table. |
| `IGMP_DVMRP` | DVMRP routing message |
| `IGMP_HOST_LEAVE_MESSAGE` | Leave-group message |
| `IGMP_HOST_MEMBERSHIP_QUERY` | The following four defininitions are for backwards compatibility. |
| `IGMP_HOST_MEMBERSHIP_REPORT` | Ver. 1 membership report |
| `IGMP_HOST_NEW_MEMBERSHIP_REPORT` | Ver. 2 membership report |
| `IGMP_MAX_HOST_REPORT_DELAY` | max delay for response to |
| `IGMP_MEMBERSHIP_QUERY` | membership query |
| `IGMP_MRDISC_ADV` | From RFC4286. |
| `IGMP_MTRACE` | mcast traceroute messages |
| `IGMP_MTRACE_RESP` | traceroute resp.(to sender) |
| `IGMP_PIM` | PIM routing message |
| `IGMP_TIMER_SCALE` | denotes that the igmp code field |
| `IGMP_V1_MEMBERSHIP_REPORT` | Ver. 1 membership report |
| `IGMP_v1_ROUTER` | States for IGMP router version cache. |
| `IGMP_V2_LEAVE_GROUP` | Leave-group message |
| `IGMP_V2_MEMBERSHIP_REPORT` | Ver. 2 membership report |
| `IMP_ASSERTION` | Task takes/drops a boost assertion |
| `IMP_BOOST` | Task boost level changed |
| `IMP_BOOSTED` | Codes for `IMP_BOOST` |
| `IMP_DONOR_CHANGE` | The `iit_donor` bit changed |
| `IMP_DONOR_UPDATE_LIVE_DONOR_STATE` | Codes for `IMP_DONOR_CHANGE` |
| `IMP_DROP` | Task drops a boost assertion |
| `IMP_EXTERN` | boost assertion moved from kernel to userspace responsibility (externalized) |
| `IMP_HOLD` | Task holds a boost assertion |
| `IMP_MAIN_THREAD_QOS` | The task's main thread QoS was set |
| `IMP_MSG` | boosting message sent by donating task on donating port |
| `IMP_MSG_DELV` | boosting message delivered to task |
| `IMP_MSG_SEND` | boosting message sent by donating task on donating port |
| `IMP_QUERY_GPU_ROLE` | Driver queries GPU Role |
| `IMP_RUNAWAY_MITIGATION` | Runaway mitigation status change |
| `IMP_SET_GPU_ROLE` | Update GPU Role |
| `IMP_SYNC_IPC_QOS` | Sync IPC QOS override |
| `IMP_SYNC_IPC_QOS_APPLIED` | Code for `IMP_SYNC_IPC_QOS` |
| `IMP_TASK_APPTYPE` | Task launched with apptype |
| `IMP_TASK_POLICY_BASE_LATENCY_AND_THROUGHPUT_QOS` | latency as value1, throughput as value2 |
| `IMP_TASK_POLICY_BOOST` | unused, was `IMP_TASK_POLICY_TAL` 0x28 |
| `IMP_TASK_POLICY_DARWIN_BG` | thread and task attributes |
| `IMP_TASK_POLICY_DARWIN_BG_IOPOL` | task only attributes |
| `IMP_TASK_POLICY_OVERRIDE_LATENCY_AND_THROUGHPUT_QOS` | latency as value1, throughput as value2 |
| `IMP_TASK_POLICY_PIDBIND_BG` | thread only attributes |
| `IMP_TASK_POLICY_QOS_AND_RELPRIO` | QoS as value1, relative priority as value2 |
| `IMP_TASK_POLICY_QOS_IPC_OVERRIDE` | legacy name |
| `IMP_TASK_POLICY_QOS_OVERRIDE` | unused 0x33 reserved 0x35 |
| `IMP_TASK_POLICY_TERMINATED` | unused 0x2B |
| `IMP_TASK_SUPPRESSION` | Task changed suppression behaviors |
| `IMP_THREAD_PROMOTE_ABOVE_TASK` | Thread is turnstile boosted above task clamp |
| `IMP_UNBOOSTED` | Task drops a boost assertion |
| `IMP_UPDATE` | Requested -> effective calculation |
| `IMP_UPDATE_TASK_CREATE` | Codes for `IMP_UPDATE` |
| `IMP_USYNCH_ADD_OVERRIDE` | add override for a contended resource |
| `IMP_USYNCH_QOS_OVERRIDE` | Userspace synchronization applied QoS override to resource owning thread |
| `IMP_USYNCH_REMOVE_OVERRIDE` | remove override for a contended resource |
| `IMP_WATCHPORT` | port marked as watchport, and boost was transferred to the watched task |
| `IN_CLASSD_HOST` | routing needn't know. |
| `IN_CLASSD_NET` | These ones aren't really |
| `IN_CLASSD_NSHIFT` | net and host fields, but |
| `IN_LINKLOCALNETNUM` | 169.254.0.0 |
| `INADDR_ALLMDNS_GROUP` | 224.0.0.251 |
| `INADDR_ALLRPTS_GROUP` | 224.0.0.22, IGMPv3 |
| `INADDR_CARP_GROUP` | 224.0.0.18 |
| `INADDR_PFSYNC_GROUP` | 224.0.0.240 |
| `INI_IPV4` | IPv4 and IPv6 Sockets |
| `INT_FAST16_MAX` | The largest `s32`, 2147483647. |
| `INT_FAST16_MIN` | The smallest `s32`, -2147483648. |
| `INT_FAST32_MAX` | The largest `s32`, 2147483647. |
| `INT_FAST32_MIN` | The smallest `s32`, -2147483648. |
| `INT_FAST64_MAX` | The largest `s64`, 9223372036854775807. |
| `INT_FAST64_MIN` | The smallest `s64`, -9223372036854775808. |
| `INT_FAST8_MAX` | The largest `s8`, 127. |
| `INT_FAST8_MIN` | The smallest `s8`, -128. |
| `INT_LEAST16_MAX` | The largest `s16`, 32767. |
| `INT_LEAST16_MIN` | The smallest `s16`, -32768. |
| `INT_LEAST32_MAX` | The largest `s32`, 2147483647. |
| `INT_LEAST32_MIN` | The smallest `s32`, -2147483648. |
| `INT_LEAST64_MAX` | The largest `s64`, 9223372036854775807. |
| `INT_LEAST64_MIN` | The smallest `s64`, -9223372036854775808. |
| `INT_LEAST8_MAX` | The largest `s8`, 127. |
| `INT_LEAST8_MIN` | The smallest `s8`, -128. |
| `INTMAX_MAX` | The largest `s64`, 9223372036854775807. |
| `INTMAX_MIN` | The smallest `s64`, -9223372036854775808. |
| `INTPTR_MAX` | The largest `s64`, 9223372036854775807. |
| `INTPTR_MIN` | The smallest `s64`, -9223372036854775808. |
| `IOCS_BUFFER_NUM_SIZE_BUCKETS` | Structure for vnode level IO compression stats |
| `IOCS_PATH_END_BYTES_TO_COPY` | Includes null termination |
| `IP6_ALERT_MLD` | Router alert values (in network byte order) |
| `IP6F_MORE_FRAG` | more-fragments flag |
| `IP6F_OFF_MASK` | mask out offset from _offlg |
| `IP6F_RESERVED_MASK` | reserved bits in `ip6f_offlg` |
| `IP6FLOW_DSCP_MASK` | To access the 6 bits of the DSCP value in the 32 bits `ip6_flow` field |
| `IP6OPT_EID` | 10 0 01010 |
| `IP6OPT_JUMBO` | 11 0 00010 = 194 |
| `IP6OPT_NSAP_ADDR` | 11 0 00011 |
| `IP6OPT_PAD1` | 00 0 00000 |
| `IP6OPT_PADN` | 00 0 00001 |
| `IP6OPT_ROUTER_ALERT` | (RFC3542 def, recommended) |
| `IP6OPT_RTALERT` | 00 0 00101 (KAME definition) |
| `IP6OPT_RTALERT_ACTNET` | contains an Active Networks msg |
| `IP6OPT_RTALERT_MLD` | Datagram contains an MLD message |
| `IP6OPT_RTALERT_RSVP` | Datagram contains an RSVP message |
| `IP6OPT_TUNNEL_LIMIT` | 00 0 00100 |
| `IP6TOS_CE` | congestion experienced |
| `IP6TOS_ECT` | ECN-capable transport |
| `IP_BOUND_IF` | int; set/get bound interface |
| `IP_DF` | dont fragment flag |
| `IP_DONTFRAG` | don't fragment packet |
| `IP_DUMMYNET_CONFIGURE` | add/configure a dummynet pipe |
| `IP_DUMMYNET_DEL` | delete a dummynet pipe from chain |
| `IP_DUMMYNET_FLUSH` | flush dummynet |
| `IP_DUMMYNET_GET` | get entire dummynet pipes |
| `IP_FAITH` | deprecated |
| `IP_FW_ADD` | add a firewall rule to chain |
| `IP_FW_DEL` | delete a firewall rule from chain |
| `IP_FW_FLUSH` | flush firewall rule chain |
| `IP_FW_GET` | get entire firewall rule chain |
| `IP_FW_RESETLOG` | reset logging counters |
| `IP_FW_ZERO` | clear single/all firewall counter(s) |
| `IP_MAX_GROUP_SRC_FILTER` | sources per group |
| `IP_MAX_SOCK_MUTE_FILTER` | XXX no longer used |
| `IP_MAX_SOCK_SRC_FILTER` | sources per socket/group |
| `IP_MAXPACKET` | maximum packet size |
| `IP_MF` | more fragments flag |
| `IP_MIN_MEMBERSHIPS` | The `imo_membership` vector for each socket is now dynamically allocated at run-time, bounded by `USHRT_MAX`, and is reallocated when needed, sized according to a power-of-two... |
| `IP_MSS` | default maximum segment size |
| `IP_MULTICAST_IFINDEX` | int*; set/get IP multicast i/f index |
| `IP_MULTICAST_VIF` | set/get IP mcast virt. iface |
| `IP_NAT__XXX` | set/get NAT opts XXX Deprecated, do not use |
| `IP_OFFMASK` | mask for fragmenting bits |
| `IP_OLD_FW_ADD` | add a firewall rule to chain |
| `IP_OLD_FW_DEL` | delete a firewall rule from chain |
| `IP_OLD_FW_FLUSH` | flush firewall rule chain |
| `IP_OLD_FW_GET` | get entire firewall rule chain |
| `IP_OLD_FW_RESETLOG` | reset logging counters |
| `IP_OLD_FW_ZERO` | clear single/all firewall counter(s) |
| `IP_PORTRANGE` | int; range to choose for unspec port |
| `IP_PORTRANGE_DEFAULT` | default range |
| `IP_PORTRANGE_HIGH` | "high" - request firewall bypass |
| `IP_PORTRANGE_LOW` | "low" - vouchsafe security |
| `IP_RECVDSTADDR` | bool; receive IP dst addr w/dgram |
| `IP_RECVIF` | bool; receive reception if w/dgram |
| `IP_RECVPKTINFO` | receive pktinfo w/dgram |
| `IP_RF` | reserved fragment flag |
| `IP_RSVP_OFF` | disable RSVP in kernel |
| `IP_RSVP_ON` | enable RSVP in kernel |
| `IP_RSVP_VIF_OFF` | unset RSVP per-vif socket |
| `IP_RSVP_VIF_ON` | set RSVP per-vif socket |
| `IP_STRIPHDR` | bool: drop receive of raw IP header |
| `IP_TRAFFIC_MGT_BACKGROUND` | int*; get background IO flags; set background IO |
| `IPCTL_ACCEPTSOURCEROUTE` | may accept source routed packets |
| `IPCTL_DEFTTL` | default TTL |
| `IPCTL_DIRECTEDBROADCAST` | may re-broadcast received packets |
| `IPCTL_FASTFORWARDING` | use fast IP forwarding code |
| `IPCTL_FORWARDING` | act as router |
| `IPCTL_GIF_TTL` | default TTL for gif encap packet |
| `IPCTL_INTRQDROPS` | number of netisr q drops |
| `IPCTL_INTRQMAXLEN` | max length of netisr queue |
| `IPCTL_KEEPFAITH` | deprecated |
| `IPCTL_RTEXPIRE` | cloned route expiration time |
| `IPCTL_RTMAXCACHE` | trigger level for dynamic expire |
| `IPCTL_RTMINEXPIRE` | min value for expiration time |
| `IPCTL_SENDREDIRECTS` | may send redirects when forwarding |
| `IPCTL_SOURCEROUTE` | may perform source routes |
| `IPCTL_STATS` | ipstat structure |
| `IPDEFTTL` | default ttl, from RFC 1340 |
| `IPFRAGTTL` | time to live for frags, slowhz |
| `IPOPT_EOL` | end of option list |
| `IPOPT_LSRR` | loose source route |
| `IPOPT_MINOFF` | min value of above |
| `IPOPT_NOP` | no operation |
| `IPOPT_OFFSET` | offset within option |
| `IPOPT_OLEN` | option length |
| `IPOPT_OPTVAL` | option ID |
| `IPOPT_RR` | record packet route |
| `IPOPT_SATID` | satnet id |
| `IPOPT_SECUR_UNCLASS` | bits for security (not byte swapped) |
| `IPOPT_SECURITY` | provide s,c,h,tcc |
| `IPOPT_SSRR` | strict source route |
| `IPOPT_TS` | timestamp |
| `IPOPT_TS_PRESPEC` | specified modules only |
| `IPOPT_TS_TSANDADDR` | timestamps and addresses |
| `IPOPT_TS_TSONLY` | timestamps only |
| `IPPORT_HIFIRSTAUTO` | Default local port range to use by setting `IP_PORTRANGE_HIGH` |
| `IPPORT_RESERVEDSTART` | Scanning for a free reserved port return a value below `IPPORT_RESERVED`, but higher than `IPPORT_RESERVEDSTART`. |
| `IPPROTO_3PC` | Third Party Connect |
| `IPPROTO_ADFS` | Any distributed FS |
| `IPPROTO_AHIP` | any host internal protocol |
| `IPPROTO_APES` | any private encr. scheme |
| `IPPROTO_ARGUS` | Argus |
| `IPPROTO_AX25` | AX.25 Frames |
| `IPPROTO_BHA` | BHA |
| `IPPROTO_BLT` | Bulk Data Transfer |
| `IPPROTO_BRSATMON` | BackRoom SATNET Monitoring |
| `IPPROTO_CFTP` | CFTP |
| `IPPROTO_CHAOS` | Chaos |
| `IPPROTO_CMTP` | Control Message Transport |
| `IPPROTO_CPHB` | Comp. |
| `IPPROTO_CPNX` | Comp. |
| `IPPROTO_DDP` | Datagram Delivery |
| `IPPROTO_DGP` | dissimilar gateway prot. |
| `IPPROTO_DIVERT` | divert pseudo-protocol |
| `IPPROTO_DONE` | last return value of *`_input()`, meaning "all job for this pkt is done". |
| `IPPROTO_EMCON` | EMCON |
| `IPPROTO_EON` | ISO cnlp |
| `IPPROTO_ETHERIP` | Ethernet IP encapsulation |
| `IPPROTO_GGP` | gateway^2 (deprecated) |
| `IPPROTO_GMTP` | GMTP |
| `IPPROTO_HELLO` | "hello" routing protocol |
| `IPPROTO_HMP` | Host Monitoring |
| `IPPROTO_IDPR` | InterDomain Policy Routing |
| `IPPROTO_IDRP` | InterDomain Routing |
| `IPPROTO_IGP` | NSFNET-IGP |
| `IPPROTO_IGRP` | Cisco/GXS IGRP |
| `IPPROTO_IL` | IL transport protocol |
| `IPPROTO_INLSP` | Integ. |
| `IPPROTO_INP` | Merit Internodal |
| `IPPROTO_IPCOMP` | payload compression (IPComp) |
| `IPPROTO_IPCV` | Packet Core Utility |
| `IPPROTO_IPEIP` | IP encapsulated in IP |
| `IPPROTO_IPPC` | Pluribus Packet Core |
| `IPPROTO_IPV4` | IPv4 encapsulation |
| `IPPROTO_IRTP` | Reliable Transaction |
| `IPPROTO_KRYPTOLAN` | Kryptolan |
| `IPPROTO_LARP` | Locus Address Resoloution |
| `IPPROTO_LEAF1` | Leaf-1 |
| `IPPROTO_LEAF2` | Leaf-2 |
| `IPPROTO_MAXID` | don't list to `IPPROTO_MAX` |
| `IPPROTO_MEAS` | DCN Measurement Subsystems |
| `IPPROTO_MHRP` | Mobile Host Routing |
| `IPPROTO_MICP` | Mobile Int.ing control |
| `IPPROTO_MUX` | Multiplexing |
| `IPPROTO_ND` | Sun net disk proto (temp.) |
| `IPPROTO_NHRP` | Next Hop Resolution |
| `IPPROTO_NSP` | Network Services |
| `IPPROTO_NVPII` | network voice protocol |
| `IPPROTO_OSPFIGP` | OSPFIGP |
| `IPPROTO_PGM` | PGM |
| `IPPROTO_PIGP` | private interior gateway |
| `IPPROTO_PRM` | Packet Radio Measurement |
| `IPPROTO_PVP` | Packet Video Protocol |
| `IPPROTO_RCCMON` | BBN RCC Monitoring |
| `IPPROTO_RDP` | Reliable Data |
| `IPPROTO_RVD` | Remote Virtual Disk |
| `IPPROTO_SATEXPAK` | SATNET/Backroom EXPAK |
| `IPPROTO_SATMON` | Satnet Monitoring |
| `IPPROTO_SCCSP` | Semaphore Comm. security |
| `IPPROTO_SDRP` | Source Demand Routing |
| `IPPROTO_SEP` | Sequential Exchange |
| `IPPROTO_SRPC` | Strite RPC protocol |
| `IPPROTO_ST` | Stream protocol II |
| `IPPROTO_SVMTP` | Secure VMTP |
| `IPPROTO_SWIPE` | IP with encryption |
| `IPPROTO_TCF` | TCF |
| `IPPROTO_TPXX` | TP++ Transport |
| `IPPROTO_TRUNK1` | Trunk-1 |
| `IPPROTO_TRUNK2` | Trunk-2 |
| `IPPROTO_TTP` | TTP |
| `IPPROTO_VINES` | Banyon VINES |
| `IPPROTO_VISA` | VISA Protocol |
| `IPPROTO_VMTP` | VMTP |
| `IPPROTO_WBEXPAK` | WIDEBAND EXPAK |
| `IPPROTO_WBMON` | WIDEBAND Monitoring |
| `IPPROTO_WSN` | Wang Span Network |
| `IPPROTO_XNET` | Cross Net Debugger |
| `IPPROTO_XTP` | XTP |
| `IPTOS_CE` | congestion experienced |
| `IPTOS_CLASS_MASK` | In RFC 2474, Section 4.2.2.1, the Class Selector Codepoints subsume the old ToS Precedence values. |
| `IPTOS_DSCP_MASK` | Definitions for IP differentiated services code points (DSCP) |
| `IPTOS_ECN_CE` | congestion experienced |
| `IPTOS_ECN_ECT0` | ECN-capable transport (0) |
| `IPTOS_ECN_ECT1` | ECN-capable transport (1) |
| `IPTOS_ECN_MASK` | ECN field mask |
| `IPTOS_ECN_NOTECT` | not-ECT |
| `IPTOS_ECT` | ECN-capable transport |
| `IPTOS_LOWDELAY` | Definitions for IP type of service (`ip_tos`) |
| `IPTOS_PREC_MASK` | Definitions for IP precedence (also in `ip_tos`) [also deprecated.] |
| `IPTOS_PREC_NETCONTROL` | Definitions for IP precedence (also in `ip_tos`) (hopefully unused) |
| `IPTOS_TOS_MASK` | Definitions for IP type of service (`ip_tos`) [deprecated; use DSCP and CS definitions above instead.] |
| `IPTTLDEC` | subtracted when forwarding |
| `IPV6_DEFHLIM` | default hlim |
| `IPV6_FLOW_ECN_MASK` | the 2 ECN bits |
| `IPV6_FLOWINFO_MASK` | flow info (28 bits) |
| `IPV6_FLOWLABEL_MASK` | flow label (20 bits) |
| `IPV6_FRAGTTL` | ttl for fragment packets, in slowtimo tick |
| `IPV6_HLIMDEC` | subtracted when forwarding |
| `IPV6_MAXHLIM` | maximum hoplimit |
| `IPV6_MAXOPTHDR` | max option header size, 256 64-bit words |
| `IPV6_MAXPACKET` | ip6 max packet size without Jumbo payload |
| `IPV6_MMTU` | minimal MTU and reassembly. 1024 + 256 |
| `IPVERSION` | Definitions for internet protocol version 4. |
| `KCOV_STKSZ_DELTA` | thread stack change is larger than delta. |
| `KCOV_STKSZ_THRESHOLD_ABOVE` | thread stack is above threshold |
| `KCOV_STKSZ_THRESHOLD_BELOW` | thread stack is below threshold |
| `KERN_AFFINITY` | xxx |
| `KERN_AIOMAX` | int: max aio requests |
| `KERN_AIOPROCMAX` | int: max aio requests per process |
| `KERN_AIOTHREADS` | int: max aio worker threads |
| `KERN_ARGMAX` | int: max arguments to exec |
| `KERN_BOOTFILE` | string: name of booted kernel |
| `KERN_BOOTTIME` | struct: time kernel was booted |
| `KERN_CHECKOPENEVT` | spi: check the VOPENEVT flag on vnodes at open time |
| `KERN_CLASSIC` | XXX backwards compat |
| `KERN_CLASSICHANDLER` | XXX backwards compatibility |
| `KERN_CLOCKRATE` | struct: struct clockrate |
| `KERN_COREDUMP` | int: whether to coredump at all |
| `KERN_COREFILE` | string: corefile format string |
| `KERN_DOMAINNAME` | string: YP domain name |
| `KERN_DUMMY` | unused |
| `KERN_DUMPDEV` | `dev_t`: device to dump on |
| `KERN_EXEC` | xxx |
| `KERN_FILE` | struct: file entries |
| `KERN_HOSTID` | int: host identifier |
| `KERN_HOSTNAME` | string: hostname |
| `KERN_IPC` | node: anything related to IPC |
| `KERN_JOB_CONTROL` | int: is job control available |
| `KERN_KDEBUG` | int: kernel trace points |
| `KERN_KDEFLAGS` | `KERN_KDEBUG` types |
| `KERN_KDGETENTROPY` | obsolete |
| `KERN_KDPIDEX` | Don't use 13 as it is overloaded with `KERN_VNODE` |
| `KERN_KDREADCURTHRMAP` | 20 unused |
| `KERN_KDSETRTCDEC` | obsolete |
| `KERN_LOGSIGEXIT` | int: do we log sigexit procs? |
| `KERN_LOW_PRI_DELAY` | int: set/reset throttle delay - milliseconds |
| `KERN_LOW_PRI_WINDOW` | int: set/reset throttle window - milliseconds |
| `KERN_MAXFILES` | int: max open files |
| `KERN_MAXFILESPERPROC` | int: max open files per proc |
| `KERN_MAXID` | number of valid kern ids |
| `KERN_MAXPARTITIONS` | int: number of partitions/disk |
| `KERN_MAXPROC` | int: max processes |
| `KERN_MAXPROCPERUID` | int: max processes per uid |
| `KERN_MAXVNODES` | int: max vnodes |
| `KERN_NETBOOT` | int: are we netbooted? 1=yes,0=no |
| `KERN_NGROUPS` | int: # of supplemental group ids |
| `KERN_NISDOMAINNAME` | string: YP domain name |
| `KERN_NTP_PLL` | node: NTP PLL control |
| `KERN_NX_PROTECTION` | int: whether no-execute protection is enabled |
| `KERN_OPENEVT_PROC` | `KERN_OPENEVT` types |
| `KERN_OSRELDATE` | int: OS release date |
| `KERN_OSRELEASE` | string: system release |
| `KERN_OSREV` | int: system revision |
| `KERN_OSTYPE` | string: system version |
| `KERN_OSVERSION` | for build number i.e. 9A127 |
| `KERN_POSIX` | node: posix tunables |
| `KERN_POSIX1` | int: POSIX.1 version |
| `KERN_PROC` | struct: process entries |
| `KERN_PROC_ALL` | everything |
| `KERN_PROC_LCID` | by login context id |
| `KERN_PROC_PGRP` | by process group id |
| `KERN_PROC_PID` | by process id |
| `KERN_PROC_RUID` | by real uid |
| `KERN_PROC_SESSION` | by session of pid |
| `KERN_PROC_TTY` | by controlling tty |
| `KERN_PROC_UID` | by effective uid |
| `KERN_PROCDELAYTERM` | int: set/reset current proc for delayed termination during shutdown |
| `KERN_PROCNAME` | setup process program name(2*MAXCOMLEN) |
| `KERN_PROF` | node: kernel profiling info |
| `KERN_PS_STRINGS` | int: address of `PS_STRINGS` |
| `KERN_RAGE_PROC` | `KERN_RAGEVNODE` types |
| `KERN_RAGEVNODE` |  |
| `KERN_SAFEBOOT` | are we booted safe? |
| `KERN_SAVED_IDS` | int: saved set-user/group-ID |
| `KERN_SECURELVL` | int: system security level |
| `KERN_SHREG_PRIVATIZABLE` | int: can shared regions be privatized ? |
| `KERN_SPECULATIVE_READS` | int: whether speculative reads are disabled |
| `KERN_SUGID_COREDUMP` | int: whether to dump SUGID cores |
| `KERN_SYMFILE` | string: kernel symbol filename |
| `KERN_SYSV` | node: System V IPC information |
| `KERN_TFP` | Task for pid settings |
| `KERN_TFP_POLICY` | `KERN_TFP` types |
| `KERN_TFP_POLICY_DEFAULT` | Default Mode: related ones allowed and upcall authentication |
| `KERN_TFP_POLICY_DENY` | Deny Mode: None allowed except privileged |
| `KERN_THALTSTACK` | for compat with older x86 and does nothing |
| `KERN_THREADNAME` | set/get thread name |
| `KERN_TRANSLATE` | xxx |
| `KERN_TTY` | node: tty settings |
| `KERN_UPDATEINTERVAL` | int: update process sleep time |
| `KERN_USRSTACK` | LP64 user stack query |
| `KERN_USRSTACK32` | int: address of USRSTACK |
| `KERN_USRSTACK64` | LP64 user stack query |
| `KERN_VERSION` | string: compile time info |
| `KERN_VFSNSPACE_HANDLE_PROC` | `KERN_VFSNSPACE` subtypes |
| `KERN_VNODE` | struct: vnode structures |
| `KEVENT_FLAG_ERROR_EVENTS` | output events only include change errors |
| `KEVENT_FLAG_IMMEDIATE` | immediate timeout |
| `KEVENT_FLAG_NONE` | no flag value |
| `KIPC_MAX_DATALEN` | int: max length of data? |
| `KIPC_MAX_HDR` | int: max total length of headers |
| `KIPC_MAX_LINKHDR` | int: max length of link header |
| `KIPC_MAX_PROTOHDR` | int: max length of network header |
| `KIPC_MAXSOCKBUF` | int: max size of a socket buffer |
| `KIPC_MBSTAT` | struct: mbuf usage statistics |
| `KIPC_NMBCLUSTERS` | int: maximum mbuf clusters |
| `KIPC_SOCKBUF_WASTE` | int: wastage factor in sockbuf |
| `KIPC_SOMAXCONN` | int: max length of connection q |
| `KIPC_SOQLIMITCOMPAT` | int: socket queue limit |
| `KLOG_CLEAR` | Used with `klogctl`. |
| `KLOG_CLOSE` | Used with `klogctl`. |
| `KLOG_CONSOLE_LEVEL` | Used with `klogctl`. |
| `KLOG_CONSOLE_OFF` | Used with `klogctl`. |
| `KLOG_CONSOLE_ON` | Used with `klogctl`. |
| `KLOG_OPEN` | Used with `klogctl`. |
| `KLOG_READ` | Used with `klogctl`. |
| `KLOG_READ_ALL` | Used with `klogctl`. |
| `KLOG_READ_CLEAR` | Used with `klogctl`. |
| `KLOG_SIZE_BUFFER` | Used with `klogctl`. |
| `KLOG_SIZE_UNREAD` | Used with `klogctl`. |
| `L_INCR` | Seek from current position. |
| `L_SET` | Old BSD names for the same constants; just for compatibility. |
| `L_XTND` | Seek from end of file. |
| `LC_GLOBAL_LOCALE` | This value can be passed to `uselocale` and may be returned by it. |
| `LM_ID_BASE` | Initial namespace. |
| `LM_ID_NEWLM` | For dlmopen: request new namespace. |
| `LNKTYPE` | Link type flag. |
| `LOCAL_PEERCRED` | retrieve peer credentials |
| `LOCAL_PEEREPID` | retrieve eff. peer pid |
| `LOCAL_PEEREUUID` | retrieve eff. peer UUID |
| `LOCAL_PEERPID` | retrieve peer pid |
| `LOCAL_PEERTOKEN` | retrieve peer audit token |
| `LOCAL_PEERUUID` | retrieve peer UUID |
| `LOCALDOMAINPARTS` | min levels in name that is "local" |
| `LOG_ALERT` | Corresponds to the Android ERROR log priority. |
| `LOG_AUTH` | Currently ignored on Android. |
| `LOG_AUTHPRIV` | Currently ignored on Android. |
| `LOG_CONS` | `openlog` option ignored on Android. |
| `LOG_CRIT` | Corresponds to the Android ERROR log priority. |
| `LOG_CRON` | Currently ignored on Android. |
| `LOG_DAEMON` | Currently ignored on Android. |
| `LOG_DEBUG` | Corresponds to the Android DEBUG log priority. |
| `LOG_EMERG` | Corresponds to the Android ERROR log priority. |
| `LOG_ERR` | Corresponds to the Android ERROR log priority. |
| `LOG_FTP` | Currently ignored on Android. |
| `LOG_INFO` | Corresponds to the Android INFO log priority. |
| `LOG_KERN` | Currently ignored on Android. |
| `LOG_LOCAL0` | Currently ignored on Android. |
| `LOG_LOCAL1` | Currently ignored on Android. |
| `LOG_LOCAL2` | Currently ignored on Android. |
| `LOG_LOCAL3` | Currently ignored on Android. |
| `LOG_LOCAL4` | Currently ignored on Android. |
| `LOG_LOCAL5` | Currently ignored on Android. |
| `LOG_LOCAL6` | Currently ignored on Android. |
| `LOG_LOCAL7` | Currently ignored on Android. |
| `LOG_LPR` | Currently ignored on Android. |
| `LOG_MAIL` | Currently ignored on Android. |
| `LOG_NDELAY` | `openlog` option ignored on Android. |
| `LOG_NEWS` | Currently ignored on Android. |
| `LOG_NOTICE` | Corresponds to the Android INFO log priority. |
| `LOG_NOWAIT` | `openlog` option ignored on Android. |
| `LOG_ODELAY` | `openlog` option ignored on Android. |
| `LOG_PERROR` | `openlog` option to log to stderr as well as the system log. |
| `LOG_PID` | `openlog` option ignored on Android. |
| `LOG_SYSLOG` | Currently ignored on Android. |
| `LOG_USER` | Currently ignored on Android. |
| `LOG_UUCP` | Currently ignored on Android. |
| `LOG_WARNING` | Corresponds to the Android WARN log priority. |
| `LONG_LONG_MAX` | The largest `s64`, 9223372036854775807. |
| `LONG_LONG_MIN` | The smallest `s64`, -9223372036854775808. |
| `LSCALE` | scaling for "fixed point" arithmetic |
| `M_1_PI` | 1/pi |
| `M_1_PIf` | 1/pi |
| `M_1_PIf32` | 1/pi |
| `M_1_PIf32x` | 1/pi |
| `M_1_PIf64` | 1/pi |
| `M_2_PI` | 2/pi |
| `M_2_PIf` | 2/pi |
| `M_2_PIf32` | 2/pi |
| `M_2_PIf32x` | 2/pi |
| `M_2_PIf64` | 2/pi |
| `M_2_SQRTPI` | 2/sqrt(pi) |
| `M_2_SQRTPIf` | 2/sqrt(pi) |
| `M_2_SQRTPIf32` | 2/sqrt(pi) |
| `M_2_SQRTPIf32x` | 2/sqrt(pi) |
| `M_2_SQRTPIf64` | 2/sqrt(pi) |
| `M_E` | e |
| `M_Ef` | e |
| `M_Ef32` | e |
| `M_Ef32x` | e |
| `M_Ef64` | e |
| `M_GRAIN` | UNUSED in this malloc |
| `M_KEEP` | UNUSED in this malloc |
| `M_LN10` | log e10 |
| `M_LN10f` | `log_e` 10 |
| `M_LN10f32` | `log_e` 10 |
| `M_LN10f32x` | `log_e` 10 |
| `M_LN10f64` | `log_e` 10 |
| `M_LN2` | log e2 |
| `M_LN2f` | `log_e` 2 |
| `M_LN2f32` | `log_e` 2 |
| `M_LN2f32x` | `log_e` 2 |
| `M_LN2f64` | `log_e` 2 |
| `M_LOG10E` | log 10e |
| `M_LOG10Ef` | `log_10` e |
| `M_LOG10Ef32` | `log_10` e |
| `M_LOG10Ef32x` | `log_10` e |
| `M_LOG10Ef64` | `log_10` e |
| `M_LOG2E` | log 2e |
| `M_LOG2Ef` | `log_2` e |
| `M_LOG2Ef32` | `log_2` e |
| `M_LOG2Ef32x` | `log_2` e |
| `M_LOG2Ef64` | `log_2` e |
| `M_MXFAST` | maximum request size for "fastbins" |
| `M_NLBLKS` | UNUSED in this malloc |
| `M_PI` | pi |
| `M_PI_2` | pi/2 |
| `M_PI_2f` | pi/2 |
| `M_PI_2f32` | pi/2 |
| `M_PI_2f32x` | pi/2 |
| `M_PI_2f64` | pi/2 |
| `M_PI_4` | pi/4 |
| `M_PI_4f` | pi/4 |
| `M_PI_4f32` | pi/4 |
| `M_PI_4f32x` | pi/4 |
| `M_PI_4f64` | pi/4 |
| `M_PIf` | pi |
| `M_PIf32` | pi |
| `M_PIf32x` | pi |
| `M_PIf64` | pi |
| `M_SQRT1_2` | 1/sqrt(2) |
| `M_SQRT1_2f` | 1/sqrt(2) |
| `M_SQRT1_2f32` | 1/sqrt(2) |
| `M_SQRT1_2f32x` | 1/sqrt(2) |
| `M_SQRT1_2f64` | 1/sqrt(2) |
| `M_SQRT2` | sqrt(2) |
| `M_SQRT2f` | sqrt(2) |
| `M_SQRT2f32` | sqrt(2) |
| `M_SQRT2f32x` | sqrt(2) |
| `M_SQRT2f64` | sqrt(2) |
| `M_TRIM_THRESHOLD` | mallopt options that actually do something |
| `MACH_AMP_PERFCTL_POLICY_CHANGE` | AMP policy for perfctl cluster recommendation |
| `MACH_AMP_RECOMMENDATION_CHANGE` | Thread group recommendation change |
| `MACH_AMP_SIGNAL_SPILL` | AMP spill signal sent to cpuid |
| `MACH_AMP_STEAL` | AMP thread stolen or spilled |
| `MACH_BLOCK` | thread block |
| `MACH_BRIDGE_OBSV_RATE` | out of range observed rates |
| `MACH_BRIDGE_RCV_TS` | receive timestamp pair from interrupt handler |
| `MACH_BRIDGE_REMOTE_TIME` | calculate remote timestamp |
| `MACH_BRIDGE_RESET_TS` | reset timestamp conversion parameters |
| `MACH_BRIDGE_SKIP_TS` | skip timestamp |
| `MACH_BRIDGE_TS_MISMATCH` | mismatch between predicted and received remote timestamp |
| `MACH_BRIDGE_TS_PARAMS` | recompute timestamp conversion parameters |
| `MACH_CALL_CONT` | `call_continuation()` |
| `MACH_CALLOUT` | callouts |
| `MACH_CANCEL_RT_DEADLINE` | cancel thread->realtime.deadline |
| `MACH_COALITION_NEW` | Codes for coalitions (`DBG_MACH_COALITION`) |
| `MACH_CPU_THROTTLE_DISABLE` | Global CPU Throttle Disable |
| `MACH_DEEP_IDLE` | deep idle on master processor |
| `MACH_DISPATCH` | context switch completed |
| `MACH_EPOCH_CHANGE` | wake epoch change |
| `MACH_EPOCH_SYNC_WAIT_STALE` | Codes for Epoch Sync (`DBG_MACH_EPOCH_SYNC`) |
| `MACH_EXEC_DEMOTE` | Thread demoted from exec boost |
| `MACH_EXEC_PROMOTE` | Thread promoted by exec boost |
| `MACH_FAILSAFE` | tripped fixed-pri/RT failsafe |
| `MACH_FLOOR_DEMOTE` | unpromoted upon request |
| `MACH_FLOOR_PROMOTE` | promoted upon request |
| `MACH_GET_URGENCY` | Urgency queried by platform |
| `MACH_IDLE` | processor idling |
| `MACH_INT_HANDLED_EXPIRED` | interrupt handling threshold crossed |
| `MACH_INT_MASKED_EXPIRED` | interrupt masked threshold crossed |
| `MACH_INT_MASKED_RESET` | interrupt masked threshold reset |
| `MACH_IPC_DESTROY_GUARDED_DESC` | Unable to receive a guarded descriptor |
| `MACH_IPC_KMSG_FREE` | kernel free of kmsg data |
| `MACH_IPC_KMSG_INFO` | Send/Receive info for a kmsg |
| `MACH_IPC_KMSG_LINK` | link a kernel kmsg pointer to user `mach_msg_header_t` |
| `MACH_IPC_MSG_RECV` | `mach_msg` receive |
| `MACH_IPC_MSG_RECV_VOUCHER_REFUSED` | `mach_msg` receive, voucher refused |
| `MACH_IPC_MSG_SEND` | mach msg send, uniq msg info |
| `MACH_IPC_PORT_ENTRY_MODIFY` | A port space gained or lost a port right (reference) |
| `MACH_IPC_VOUCHER_CREATE` | Voucher added to global voucher hashtable |
| `MACH_IPC_VOUCHER_CREATE_ATTR_DATA` | Attr data for newly created voucher |
| `MACH_IPC_VOUCHER_DESTROY` | Voucher removed from global voucher hashtable |
| `MACH_MAKE_RUNNABLE` | make thread runnable |
| `MACH_MODE_DEMOTE_FAILSAFE` | Sched mode demotion - failsafe |
| `MACH_MODE_DEMOTE_RT_DISALLOWED` | Sched mode demotion - rt not allowed |
| `MACH_MODE_DEMOTE_THROTTLED` | Sched mode demotion - throttled |
| `MACH_MODE_UNDEMOTE_FAILSAFE` | Sched mode undemotion - failsafe |
| `MACH_MODE_UNDEMOTE_RT_DISALLOWED` | Sched mode undemotion - rt not allowed |
| `MACH_MODE_UNDEMOTE_THROTTLED` | Sched mode undemotion - throttling |
| `MACH_MOVED` | did not use original scheduling decision |
| `MACH_PENDING_AST_URGENT` | CPU `pending_AST_URGENT` set/cleared |
| `MACH_PREEMPTION_EXPIRED` | preemption disable threshold crossed |
| `MACH_PROCESSOR_SHUTDOWN` | processor was shut down |
| `MACH_QUANTUM_HANDOFF` | quantum handoff occurred |
| `MACH_QUIESCENT_COUNTER` | quiescent counter tick |
| `MACH_REC_CORES_FAILSAFE` | recommended processor failsafe kicked in |
| `MACH_REDISPATCH` | "next thread" thread redispatched |
| `MACH_REMOTE_AST` | AST signal issued to remote processor |
| `MACH_REMOTE_CANCEL_AST` | Canceled deferred AST for remote processor |
| `MACH_REMOTE_DEFERRED_AST` | Deferred AST started against remote processor |
| `MACH_RT_DISALLOWED_WORK_INTERVAL` | RT disallowed due to unmet work interval requirements |
| `MACH_RT_SIGNAL_SPILL` | RT spill signal sent to cpuid |
| `MACH_RT_STEAL` | RT thread stolen or spilled |
| `MACH_RW_DEMOTE` | promotion due to RW lock undone |
| `MACH_RW_PROMOTE` | promoted due to RW lock promotion |
| `MACH_SCHED` | Scheduler |
| `MACH_SCHED_AST_CHECK` | run ast check interrupt handler |
| `MACH_SCHED_CHANGE_PRIORITY` | thread sched priority changed |
| `MACH_SCHED_CHOOSE_PROCESSOR` | Result of `choose_processor` |
| `MACH_SCHED_CLUTCH_ROOT_BUCKET_STATE` | `__unused` |
| `MACH_SCHED_CLUTCH_TG_BUCKET_PRI` | Clutch bucket priority update event |
| `MACH_SCHED_CLUTCH_TG_BUCKET_STATE` | `__unused` |
| `MACH_SCHED_CLUTCH_THR_COUNT` | Clutch scheduler runnable thread counts |
| `MACH_SCHED_CLUTCH_THREAD_SELECT` | Thread selection events for Clutch scheduler |
| `MACH_SCHED_CLUTCH_THREAD_STATE` | `__unused` |
| `MACH_SCHED_EDGE_CLUSTER_OVERLOAD` | Cluster experienced overload; migrating threads to other clusters |
| `MACH_SCHED_EDGE_CLUSTER_SHARED_LOAD` | Per-cluster shared resource load |
| `MACH_SCHED_EDGE_LOAD_AVG` | Per-cluster load average |
| `MACH_SCHED_EDGE_REBAL_RUNNABLE` | Rebalance runnable threads on a foreign cluster |
| `MACH_SCHED_EDGE_REBAL_RUNNING` | Rebalance running threads on a foreign cluster |
| `MACH_SCHED_EDGE_RSRC_HEAVY_THREAD` | Resource heavy thread state |
| `MACH_SCHED_EDGE_SHARED_RSRC_MIGRATE` | `__unused` |
| `MACH_SCHED_EDGE_SHOULD_YIELD` | Edge decisions for thread yield |
| `MACH_SCHED_EDGE_STEAL` | Per-cluster avg. thread execution time |
| `MACH_SCHED_EDGE_STIR_THE_POT` | Rotate running threads on and off P-cores to share time and make roughly equal forward progress |
| `MACH_SCHED_LOAD` | load update |
| `MACH_SCHED_LOAD_EFFECTIVE` | Effective scheduler load |
| `MACH_SCHED_MAINTENANCE` | periodic maintenance thread |
| `MACH_SCHED_MODE_CHANGE` | thread scheduling mode change |
| `MACH_SCHED_NEXT_PROCESSOR` | Result of `choose_next_rt_processor_for_IPI` |
| `MACH_SCHED_ONCORE_PREEMPT` | CLPC requested thread preemption |
| `MACH_SCHED_PREEMPT_TIMER_ACTIVE` | preempt timer is armed |
| `MACH_SCHED_PREFERRED_PSET` | Recommendation change for a thread group at a specific QoS |
| `MACH_SCHED_PSET_BITMASKS` | Migration, rotation, and recommendation bitmasks for each pset |
| `MACH_SCHED_QUANTUM_EXPIRED` | thread quantum expired |
| `MACH_SCHED_SMT_BALANCE` | SMT load balancing ASTs |
| `MACH_SCHED_THREAD_HANDOFF` | attempt direct context switch to identified thread |
| `MACH_SCHED_THREAD_SELECT` | Result of `thread_select` |
| `MACH_SCHED_THREAD_SWITCH` | attempt direct context switch to hinted thread |
| `MACH_SCHED_UPDATE_REC_CORES` | Change to recommended processor bitmask |
| `MACH_SCHED_WI_AUTO_JOIN` | work interval auto join events |
| `MACH_SCHED_WI_DEFERRED_FINISH` | work interval pending finish events for auto-join thread groups |
| `MACH_SCHED_WI_EXTERNAL_WAKEUP` | WI thread woken by a thread outside its same work interval |
| `MACH_SET_RT_DEADLINE` | set thread->realtime.deadline |
| `MACH_STACK_ATTACH` | `stack_attach()` |
| `MACH_STACK_DEPTH` | stack depth at switch |
| `MACH_STACK_HANDOFF` | `stack_handoff()` |
| `MACH_STACK_WAIT` | Thread could not be switched-to because of kernel stack shortage |
| `MACH_SUSPEND_DRIVERKIT_USERSPACE` | one driverkit process is suspended/unsuspended by iokit |
| `MACH_SUSPEND_USERSPACE` | userspace threads are suspended |
| `MACH_TASK_RESUME` | Resumed a task |
| `MACH_TASK_SUSPEND` | Suspended a task |
| `MACH_THREAD_BIND` | Thread was bound (or unbound) to a processor |
| `MACH_THREAD_GROUP_NEW` | Codes for thread groups (`DBG_MACH_THREAD_GROUP`) |
| `MACH_THREAD_RESUME` | Resumed a thread |
| `MACH_THREAD_SET_VOUCHER` | Codes for IPC (`DBG_MACH_IPC`) unused `MACH_TASK_SUSPEND` 0x0 was: Suspended a task unused `MACH_TASK_RESUME`... |
| `MACH_THREAD_SUSPEND` | Suspended a thread |
| `MACH_TURNSTILE_KERNEL_CHANGE` | sched priority change because of turnstile |
| `MACH_TURNSTILE_USER_CHANGE` | base priority change because of turnstile |
| `MACH_UPDATE_POWERED_CORES` | CLPC requested cores powerup/powerdown |
| `MACH_URGENCY` | Urgency (RT/BG/NORMAL) communicated to platform |
| `MACH_WAIT` | thread wait assertion |
| `MACH_WAITQ_DEMOTE` | Thread demoted from waitq boost |
| `MACH_WAITQ_PROMOTE` | Thread promoted by waitq boost |
| `MADV_FREE_REUSABLE` | pages can be reused (by anyone) |
| `MADV_FREE_REUSE` | caller wants to reuse those pages |
| `MADV_ZERO` | zero pages without faulting in additional pages |
| `MADV_ZERO_WIRED_PAGES` | zero the wired pages that have not been unwired before the entry is deleted |
| `MAGIC` | cpio file magic. |
| `MALLOC_ADMIN_REGION_RANGE_TYPE` | for region used internally |
| `MALLOC_GUARD_REGION_RANGE_TYPE` | for region used as guards |
| `MALLOC_PTR_IN_USE_RANGE_TYPE` | for allocated pointers |
| `MALLOC_PTR_REGION_RANGE_TYPE` | for region containing pointers |
| `MALLOC_VERBOSE_PRINT_LEVEL` | The value of "level" when passed to `print_task()` that corresponds to verbose passed to `print()` |
| `MALLOC_ZONE_MALLOC_DEFAULT_ALIGN` | @constant `MALLOC_ZONE_MALLOC_DEFAULT_ALIGN` Default alignment for `malloc_type_zone_malloc_with_options` |
| `MALLOC_ZONE_SPECIFIC_FLAGS` | bits reserved for zone-specific purposes |
| `MAP_ANON` | Alternative spelling of the `MAP_ANONYMOUS` flag for `mmap`. |
| `MAP_COPY` | Obsolete |
| `MAP_FAILED` | Return value of `mmap` in case of an error. |
| `MAP_HASSEMAPHORE` | region may contain semaphores |
| `MAP_JIT` | Allocate a region that will be used for JIT purposes |
| `MAP_NOCACHE` | don't cache pages for this mapping |
| `MAP_NOEXTEND` | for `MAP_FILE`, don't change file size |
| `MAP_RENAME` | Sun: rename private pages to file |
| `MAP_RESERVED0080` | previously unimplemented `MAP_INHERIT` |
| `MAP_RESILIENT_CODESIGN` | no code-signing failures |
| `MAP_RESILIENT_MEDIA` | no backing-store failures |
| `MAP_TPRO` | Allocate a region that will be protected by TPRO |
| `MAP_TRANSLATED_ALLOW_EXECUTE` | allow execute in translated processes |
| `MAP_UNIX03` | UNIX03 compliance |
| `MAX_DQ_TIME` | (7*24*60*60) 1 week |
| `MAX_IQ_TIME` | (7*24*60*60) 1 week |
| `MAX_SACK_BLKS` | Max # SACK blocks stored at sender side |
| `MAX_TCPOPTLEN` | Absolute maximum TCP options len |
| `MAXARCS` | Maximum number of arcs we want to allow. |
| `MAXPATHLEN` | A historical name for `PATH_MAX`. |
| `MAXTC` | Maximum time constant of the PLL. |
| `MAXTTL` | maximum time to live (seconds) |
| `MCAST_UNDEFINED` | fmode: not yet defined |
| `MFSNAMELEN` | length of fs type name, not inc. null |
| `MFSTYPENAMELEN` | length of fs type name including null |
| `MICROSTACKSHOT_RECORD` | Codes for Stackshot/Microstackshot (`DBG_MACH_STACKSHOT`) |
| `MINARCS` | Always allocate at least this many tostructs. |
| `MINCORE_ANONYMOUS` | Page belongs to an anonymous object |
| `MINCORE_COPIED` | Page has been copied |
| `MINCORE_INCORE` | Page is incore |
| `MINCORE_MODIFIED` | Page has been modified by us |
| `MINCORE_MODIFIED_OTHER` | Page has been modified |
| `MINCORE_PAGED_OUT` | Page has been paged out |
| `MINCORE_REFERENCED` | Page has been referenced by us |
| `MINCORE_REFERENCED_OTHER` | Page has been referenced |
| `MLD_LISTENER_DONE` | multicast listener done |
| `MLD_LISTENER_QUERY` | multicast listener query |
| `MLD_LISTENER_REDUCTION` | RFC3542 definition |
| `MLD_LISTENER_REPORT` | multicast listener report |
| `MLD_MTRACE` | mtrace messages |
| `MLD_MTRACE_RESP` | mtrace response(to sender) |
| `MLDV2_LISTENER_REPORT` | RFC3810 listener report |
| `MM_NULLLBL` | Macros which can be used as null values for the arguments of `fmtmsg`. |
| `MNAMELEN` | length of buffer for returned name |
| `MNT_ASYNC` | file system written asynchronously |
| `MNT_AUTOMOUNTED` | filesystem was mounted by automounter |
| `MNT_CPROTECT` | file system supports content protection |
| `MNT_DEFWRITE` | filesystem should defer writes |
| `MNT_DETACH` | The `umount2` flag to lazy unmount. |
| `MNT_DONTBROWSE` | file system is not appropriate path to user data |
| `MNT_DOVOLFS` | FS supports volfs (deprecated flag in Mac OS X 10.5) |
| `MNT_DWAIT` | synchronized I/O data integrity completion |
| `MNT_EXPIRE` | The `umount2` flag to mark a mount point as expired. |
| `MNT_EXPORTED` | file system is exported |
| `MNT_EXT_FSKIT` | this is an FSKit mount |
| `MNT_EXT_ROOT_DATA_VOL` | Data volume of root volume group |
| `MNT_FORCE` | The `umount2` flag to force unmounting. |
| `MNT_IGNORE_OWNERSHIP` | VFS will ignore ownership information on filesystem objects |
| `MNT_JOURNALED` | filesystem is journaled |
| `MNT_LOCAL` | filesystem is stored locally |
| `MNT_MULTILABEL` | MAC support for individual labels |
| `MNT_NOATIME` | disable update of file access time |
| `MNT_NOBLOCK` | don't block unmount if not responding |
| `MNT_NODEV` | don't interpret special files |
| `MNT_NOEXEC` | can't exec from filesystem |
| `MNT_NOFOLLOW` | don't follow symlink when resolving mount point |
| `MNT_NOSUID` | don't honor setuid bits on fs |
| `MNT_NOUSERXATTR` | Don't allow user extended attributes |
| `MNT_NOWAIT` | start all I/O, but do not wait for it |
| `MNT_QUARANTINE` | file system is quarantined |
| `MNT_QUOTA` | quotas are enabled on filesystem |
| `MNT_RDONLY` | read only filesystem |
| `MNT_RELOAD` | reload filesystem data |
| `MNT_REMOVABLE` | Denotes storage which can be removed from the system by the user. |
| `MNT_ROOTFS` | identifies the root filesystem |
| `MNT_SNAPSHOT` | The mount is a snapshot |
| `MNT_STRICTATIME` | enable strict update of file access time |
| `MNT_SYNCHRONOUS` | file system written synchronously |
| `MNT_UNION` | union with underlying filesystem |
| `MNT_UNKNOWNPERMISSIONS` | backwards compatibility only |
| `MNT_UPDATE` | not a real mount, just an update |
| `MNT_VISFLAGMASK` | XXX I think that this could now become (~(`MNT_CMDFLAGS`)) but the 'mount' program may need changing to handle this. |
| `MNT_WAIT` | synchronized I/O file integrity completion |
| `MNTTAB` | Deprecated alias. |
| `MOUNTED` | Path to `/proc/mounts` for `setmntent`. |
| `MS_DEACTIVATE` | deactivate pages, leave mapped |
| `MS_KILLPAGES` | invalidate pages, leave mapped |
| `MSG_FLUSH` | Start of 'hold' seq; dump `so_temp`, deprecated |
| `MSG_HAVEMORE` | Data ready to be read |
| `MSG_HOLD` | Hold frag in `so_temp`, deprecated |
| `MSG_NEEDSA` | Fail receive if socket address cannot be allocated |
| `MSG_RCVMORE` | Data remains in current pkt |
| `MSG_SEND` | Send the packet in `so_temp`, deprecated |
| `MSG_WAITSTREAM` | wait up to full request.. may return partial |
| `MTIOCGETCONFIG` | Get tape config. |
| `MTIOCSETCONFIG` | Set tape config. |
| `NBBY` | BSD names for some <limits.h> values. |
| `ND_NEIGHBOR_ADVERT` | neighbor advertisement |
| `ND_NEIGHBOR_SOLICIT` | neighbor solicitation |
| `ND_OPT_CAPTIVE_PORTAL` | RFC 7710 |
| `ND_OPT_DNSSL` | RFC 6016 |
| `ND_OPT_MAP` | RFC 5380 |
| `ND_OPT_PREF64` | RFC-ietf-6man-ra-pref64-09 |
| `ND_OPT_RDNSS` | RFC 6016 |
| `ND_OPT_ROUTE_INFO` | RFC 4191 |
| `ND_RA_FLAG_RTPREF_HIGH` | 00001000 |
| `ND_RA_FLAG_RTPREF_LOW` | 00011000 |
| `ND_RA_FLAG_RTPREF_MASK` | 00011000 |
| `ND_RA_FLAG_RTPREF_MEDIUM` | 00000000 |
| `ND_RA_FLAG_RTPREF_RSV` | 00010000 |
| `ND_REDIRECT` | redirect |
| `ND_REDIRECT_ONLINK` | redirect to an on-link node |
| `ND_REDIRECT_ROUTER` | redirect to a better router |
| `ND_ROUTER_ADVERT` | router advertisement |
| `ND_ROUTER_SOLICIT` | router solicitation |
| `NET_RT_DUMP` | dump; may limit to a.f. |
| `NET_RT_DUMP2` | dump; may limit to a.f. |
| `NET_RT_FLAGS` | by flags, e.g. RESOLVING |
| `NET_RT_FLAGS_PRIV` | Allows read access non-local host's MAC address if the process has neighbor cache entitlement. |
| `NET_RT_IFLIST` | survey interface list |
| `NET_RT_IFLIST2` | interface list with addresses |
| `NET_RT_STAT` | routing statistics |
| `NET_RT_TRASH` | routes not in table but not freed |
| `NET_SERVICE_TYPE_AV` | Multimedia Audio/Video Streaming |
| `NET_SERVICE_TYPE_BE` | Best effort |
| `NET_SERVICE_TYPE_BK` | Background system initiated |
| `NET_SERVICE_TYPE_OAM` | Operations, Administration, and Management |
| `NET_SERVICE_TYPE_RD` | Responsive Data |
| `NET_SERVICE_TYPE_RV` | Responsive Multimedia Audio/Video |
| `NET_SERVICE_TYPE_SIG` | Signaling |
| `NET_SERVICE_TYPE_VI` | Interactive Video |
| `NET_SERVICE_TYPE_VO` | Interactive Voice |
| `NETDB_INTERNAL` | see errno |
| `NETDB_SUCCESS` | no problem |
| `NETSVC_MRKNG_LVL_L2` | Default marking at layer 2 (for example Wi-Fi WMM) |
| `NETSVC_MRKNG_LVL_L3L2_ALL` | Layer 3 DSCP marking and layer 2 marking for all Network Service Types |
| `NETSVC_MRKNG_LVL_L3L2_BK` | The system policy limits layer 3 DSCP marking and layer 2 marking to background Network Service Types |
| `NETSVC_MRKNG_UNKNOWN` | The outgoing network interface is not known |
| `NFS_MAX_FH_SIZE` | Generic file handle |
| `NGROUPS` | A historical name for `NGROUPS_MAX`. |
| `NI_IDN` | Convert name from IDN format. |
| `NI_MAXHOST` | Constants for `getnameinfo()` |
| `NI_NODEADDR_FLAG_ANYCAST` | just experimental. not in spec |
| `NI_NOFQDN` | Flag values for `getnameinfo()` |
| `NI_QTYPE_DNSNAME` | DNS Name |
| `NI_QTYPE_FQDN` | FQDN (draft 04) |
| `NI_QTYPE_IPV4ADDR` | IPv4 Addresses |
| `NI_QTYPE_NODEADDR` | Node Addresses |
| `NI_QTYPE_NOOP` | NOOP |
| `NI_QTYPE_SUPTYPES` | Supported Qtypes |
| `NO_ADDRESS` | no address, look for MX record |
| `no_argument` | A `has_arg` value for `struct option`. |
| `NO_DATA` | Valid name, no data record of requested type |
| `NO_RECOVERY` | Non recoverable errors, FORMERR, REFUSED, NOTIMP |
| `NODEV` | Non-existent device. |
| `NOTE_ABSOLUTE` | absolute timeout |
| `NOTE_ATTRIB` | attributes changed |
| `NOTE_BACKGROUND` | system does maximum timer coalescing |
| `NOTE_CHILD` | am a child process |
| `NOTE_CRITICAL` | system does minimal timer coalescing |
| `NOTE_DELETE` | vnode was removed |
| `NOTE_EXEC` | process exec'd |
| `NOTE_EXIT` | process exited |
| `NOTE_EXIT_DETAIL` | provide details on reasons for exit |
| `NOTE_EXIT_DETAIL_MASK` | If `NOTE_EXIT_DETAIL` is present, these bits indicate specific reasons for exiting. |
| `NOTE_EXIT_REPARENTED` | exited while reparented |
| `NOTE_EXITSTATUS` | exit status to be returned, valid for child process or when allowed to signal target pid |
| `NOTE_EXTEND` | size increased |
| `NOTE_FFAND` | and fflags |
| `NOTE_FFCOPY` | copy fflags |
| `NOTE_FFCTRLMASK` | mask for operations |
| `NOTE_FFNOP` | ignore input fflags |
| `NOTE_FFOR` | or fflags |
| `NOTE_FORK` | process forked |
| `NOTE_FUNLOCK` | vnode was unlocked by flock(2) |
| `NOTE_LEASE_DOWNGRADE` | lease downgrade requested |
| `NOTE_LEASE_RELEASE` | lease release requested |
| `NOTE_LEEWAY` | ext[1] holds leeway for power aware timers |
| `NOTE_LINK` | link count changed |
| `NOTE_LOWAT` | low water mark |
| `NOTE_MACHTIME` | data is mach absolute time units |
| `NOTE_NONE` | No specific vnode event: to test for `EVFILT_READ` activation |
| `NOTE_NSECONDS` | data is nanoseconds |
| `NOTE_OOB` | OOB data |
| `NOTE_PDATAMASK` | mask for signal & exit status |
| `NOTE_REAP` | 0x10000000 |
| `NOTE_RENAME` | vnode was renamed |
| `NOTE_REVOKE` | vnode access was revoked |
| `NOTE_SECONDS` | data is seconds |
| `NOTE_SIGNAL` | shared with `EVFILT_SIGNAL` |
| `NOTE_TRACK` | follow across forks |
| `NOTE_TRACKERR` | could not track child |
| `NOTE_TRIGGER` | On input, `NOTE_TRIGGER` causes the event to be triggered for output. |
| `NOTE_USECONDS` | data is microseconds |
| `NOTE_VM_ERROR` | there was an error |
| `NOTE_VM_PRESSURE` | will react on memory pressure |
| `NOTE_VM_PRESSURE_SUDDEN_TERMINATE` | will quit immediately on memory pressure |
| `NOTE_VM_PRESSURE_TERMINATE` | will quit on memory pressure, possibly after cleaning up dirty state |
| `NOTE_WRITE` | data contents changed |
| `NR_DQHASH` | Just an arbitrary number any suggestions ? |
| `NR_DQUOTS` | Number of quotas active at one time |
| `NSS_BUFLEN_GROUP` | Reasonable value for the buffer sized used in the reentrant functions below. |
| `NSS_BUFLEN_PASSWD` | Reasonable value for the buffer sized used in the reentrant functions below. |
| `O_ASYNC` | Flag for `open`. |
| `O_RSYNC` | Flag for `open`. |
| `OARMAG1` | Pre-4BSD archives had these magic numbers in them. |
| `OFF_MAX` | The largest `s64`, 9223372036854775807. |
| `OFF_MIN` | The smallest `s64`, -9223372036854775808. |
| `OID_AUTO` | USE THIS instead of a hardwired number from the categories below to get dynamically assigned sysctl entries using the linker-set technology. |
| `OID_AUTO_START` | conventional |
| `OPEN_THROTTLE_WINDOW` | Kernel Debug codes for Throttling (`DBG_THROTTLE`) |
| `optional_argument` | A `has_arg` value for `struct option`. |
| `OS_LOCK_API_VERSION` | @header Low-level lock API. |
| `OS_SPINLOCK_INIT` | The default value for an `[OSSpinLock]`. |
| `PA_FLAG_MASK` | Flag bits that can be set in a type returned by `parse_printf_format`. |
| `PERSIST_TIMEOUT` | time after which a connection in persist timeout will terminate. see draft-ananth-tcpm-persist-02.txt |
| `PF_BOND` | 'bond' |
| `PF_CCITT` | CCITT protocols, X.25 etc |
| `PF_CHAOS` | mit CHAOS protocols |
| `PF_CNT` | Computer Network Technology |
| `PF_COIP` | connection-oriented IP, aka ST II |
| `PF_DATAKIT` | datakit protocols |
| `PF_DLI` | DEC Direct data link interface |
| `PF_ECMA` | European computer manufacturers |
| `PF_HYLINK` | NSC Hyperchannel |
| `PF_IMPLINK` | arpanet imp addresses |
| `PF_ISO` | ISO protocols |
| `PF_LAT` | LAT |
| `PF_LINK` | Link layer interface |
| `PF_NATM` | native ATM access |
| `PF_NDRV` | Network Driver 'raw' access |
| `PF_NETBIOS` | NetBIOS |
| `PF_NS` | XEROX NS protocols |
| `PF_OSI` | ISO protocols |
| `PF_PIP` | Help Identify PIP packets |
| `PF_PPP` | PPP communication protocol |
| `PF_PUP` | pup protocols: e.g. BSP |
| `PF_RESERVED_36` | Reserved for internal usage |
| `PF_RTIP` | same format as `AF_INET` |
| `PF_SIP` | Simple Internet Protocol |
| `PF_SYSTEM` | Kernel event messages |
| `PF_VLAN` | 'vlan' |
| `PF_XTP` | really just proto family, no AF |
| `PMAP__CREATE` | Codes for pmap (`DBG_MACH_PMAP`) |
| `PMAP__REUSABLE` | This appears to be unused |
| `POSIX_SPAWN_CLOEXEC_DEFAULT` | mark all fds (except stdin/out/err) as close-on-exec prior to executing registered file actions |
| `POSIX_SPAWN_NP_CSM_ALL` | flags for CPU Security Mitigation attribute `POSIX_SPAWN_NP_CSM_ALL` should be used in most cases, the individual flags are provided only for performance evaluation etc |
| `PREALLOCATE` | preallocate allocation blocks |
| `PRIb16` | `int16_t` |
| `PRIB16` | `int16_t` |
| `PRIb32` | `int32_t` |
| `PRIB32` | `int32_t` |
| `PRIb8` | `int8_t` |
| `PRIB8` | `int8_t` |
| `PRIbFAST8` | `int_fast8_t` |
| `PRIBFAST8` | `int_fast8_t` |
| `PRIbLEAST16` | `int_least16_t` |
| `PRIBLEAST16` | `int_least16_t` |
| `PRIbLEAST32` | `int_least32_t` |
| `PRIBLEAST32` | `int_least32_t` |
| `PRIbLEAST8` | `int_least8_t` |
| `PRIBLEAST8` | `int_least8_t` |
| `PRIbMAX` | `intmax_t` |
| `PRIBMAX` | `intmax_t` |
| `PRId16` | `int16_t` |
| `PRId32` | `int32_t` |
| `PRId8` | `int8_t` |
| `PRIdFAST8` | `int_fast8_t` |
| `PRIdLEAST16` | `int_least16_t` |
| `PRIdLEAST32` | `int_least32_t` |
| `PRIdLEAST8` | `int_least8_t` |
| `PRIdMAX` | `intmax_t` |
| `PRIi16` | `int16_t` |
| `PRIi32` | `int32_t` |
| `PRIi8` | `int8_t` |
| `PRIiFAST8` | `int_fast8_t` |
| `PRIiLEAST16` | `int_least16_t` |
| `PRIiLEAST32` | `int_least32_t` |
| `PRIiLEAST8` | `int_least8_t` |
| `PRIiMAX` | `intmax_t` |
| `PRIo16` | `int16_t` |
| `PRIo32` | `int32_t` |
| `PRIo8` | `int8_t` |
| `PRIoFAST8` | `int_fast8_t` |
| `PRIoLEAST16` | `int_least16_t` |
| `PRIoLEAST32` | `int_least32_t` |
| `PRIoLEAST8` | `int_least8_t` |
| `PRIoMAX` | `intmax_t` |
| `PRIu16` | `uint16_t` |
| `PRIu32` | `uint32_t` |
| `PRIu8` | `uint8_t` |
| `PRIuFAST8` | `uint_fast8_t` |
| `PRIuLEAST16` | `uint_least16_t` |
| `PRIuLEAST32` | `uint_least32_t` |
| `PRIuLEAST8` | `uint_least8_t` |
| `PRIuMAX` | `uintmax_t` |
| `PRIx16` | `uint16_t` |
| `PRIX16` | `uint16_t` |
| `PRIx32` | `uint32_t` |
| `PRIX32` | `uint32_t` |
| `PRIx8` | `uint8_t` |
| `PRIX8` | `uint8_t` |
| `PRIxFAST8` | `uint_fast8_t` |
| `PRIXFAST8` | `uint_fast8_t` |
| `PRIxLEAST16` | `uint_least16_t` |
| `PRIXLEAST16` | `uint_least16_t` |
| `PRIxLEAST32` | `uint_least32_t` |
| `PRIXLEAST32` | `uint_least32_t` |
| `PRIxLEAST8` | `uint_least8_t` |
| `PRIXLEAST8` | `uint_least8_t` |
| `PRIxMAX` | `uintmax_t` |
| `PRIXMAX` | `uintmax_t` |
| `PROC_CHANNEL_FLAGS_MONITOR_TX` | flags |
| `PROC_CHANNEL_TYPE_USER_PIPE` | type |
| `PROC_CSM_ALL` | Set all available mitigations |
| `PROC_CSM_NOSMT` | Set `NO_SMT` - see above |
| `PROC_CSM_TECS` | Execute VERW on every return to user mode |
| `PROC_DIRTY_TRACK` | `proc_track_dirty` flags |
| `PROC_DIRTY_TRACKED` | `proc_get_dirty` flags |
| `PROC_DIRTYCONTROL_TRACK` | used for `proc_dirtycontrol` |
| `PROC_FLAG_CONTROLT` | Has a controlling terminal |
| `PROC_FLAG_CTTY` | process has a control tty |
| `PROC_FLAG_EXEC` | process has called exec |
| `PROC_FLAG_INEXIT` | process is working its way in `exit()` |
| `PROC_FLAG_LP64` | 64bit process |
| `PROC_FLAG_PA_SUSP` | The process is currently suspended due to resource starvation |
| `PROC_FLAG_PA_THROTTLE` | The process is currently throttled due to resource starvation |
| `PROC_FLAG_PC_KILL` | In resource starvation situations, this process is to be terminated |
| `PROC_FLAG_PC_SUSP` | In resource starvation situations, this process is to be suspended |
| `PROC_FLAG_PC_THROTTLE` | In resource starvation situations, this process is to be throttled |
| `PROC_FLAG_PSUGID` | process has set privileges since last exec |
| `PROC_FLAG_SLEADER` | The process is the session leader |
| `PROC_FLAG_SYSTEM` | System process |
| `PROC_FLAG_THCWD` | process has a thread with cwd |
| `PROC_FLAG_TRACED` | process currently being traced, possibly by gdb |
| `PROC_FP_CLEXEC` | close on exec |
| `PROC_FP_CLFORK` | close on fork |
| `PROC_FP_GUARDED` | guarded fd |
| `PROC_FP_SHARED` | shared by more than one fd |
| `PROC_KQUEUE_SELECT` | keep in sync with `KQ_*` in sys/eventvar.h |
| `PROC_LISTPIDSPATH_EXCLUDE_EVTONLY` | @define `PROC_LISTPIDSPATH_EXCLUDE_EVTONLY` |
| `PROC_LISTPIDSPATH_PATH_IS_VOLUME` | @define `PROC_LISTPIDSPATH_PATH_IS_VOLUME` |
| `PROC_PIDFDVNODEINFO` | Flavors for `proc_pidfdinfo` |
| `PROC_PIDFILEPORTPIPEINFO` | out: `pipe_fdinfo` |
| `PROC_PIDFILEPORTPSHMINFO` | out: `pshm_fdinfo` |
| `PROC_PIDFILEPORTSOCKETINFO` | out: `socket_fdinfo` |
| `PROC_PIDFILEPORTVNODEPATHINFO` | out: `vnode_fdinfowithpath` |
| `PROC_PIDLISTFDS` | Flavors for `proc_pidinfo` |
| `PROC_SELFSET_PCONTROL` | used for `proc_setcontrol` |
| `PROC_SETPC_NONE` | A process can use the following api to set its own process control state on resoure starvation. |
| `PROC_UDATA_INFO_GET` | Flavors for `proc_udata_info` |
| `PROP_NAME_MAX` | Deprecated: there's no limit on the length of a property name since API level 26, though the limit on property values (`PROP_VALUE_MAX`) remains. |
| `PROP_VALUE_MAX` | The limit on the length of a property value. |
| `PROX_FDTYPE_ATALK` | defns of process file desc type |
| `pseudo_AF_HDRCMPLT` | Used by BPF to not rewrite headers in interface output routine |
| `pseudo_AF_KEY` | Internal key-management function |
| `pseudo_AF_PIP` | Help Identify PIP packets |
| `pseudo_AF_RTIP` | Help Identify RTIP packets |
| `pseudo_AF_XTP` | eXpress Transfer Protocol (no AF) |
| `PT_ARCH_PRCTL` | Access TLS data. |
| `PT_ATTACHEXC` | attach to running process with signal exception |
| `PT_CONTINUE` | Continue the process. |
| `PT_FIRSTMACH` | for machine-specific requests |
| `PT_FORCEQUOTA` | Enforce quota for root |
| `PT_GET_DEBUGREG` | Get a debug register of a process. |
| `PT_GET_THREAD_AREA` | Get the thread pointer of a process. |
| `PT_GETCRUNCHREGS` | Get the Crunch state of a process. |
| `PT_GETEVRREGS` | Get all SPE registers used by a process. |
| `PT_GETFDPIC` | Get the ELF fdpic loadmap address. |
| `PT_GETFPXREGS` | Get all extended floating point registers used by a processes. |
| `PT_GETHBPREGS` | Get all hardware breakpoint registers. |
| `PT_GETREGS` | Get all general purpose registers used by a process. |
| `PT_GETREGS64` | Same as `PTRACE_GETREGS` except a 32-bit process will obtain the full 64-bit registers. |
| `PT_GETVFPREGS` | Get all VFP registers used by a process. |
| `PT_GETVRREGS` | Get all altivec registers used by a process. |
| `PT_GETVSRREGS` | Get the first 32 VSX registers of a process. |
| `PT_GETWMMXREGS` | Get the iWMMXt state of a process. |
| `PT_PEEKMTETAGS` | Read MTE tags. |
| `PT_POKEMTETAGS` | Write MTE tags. |
| `PT_SET_DEBUGREG` | Set a debug register of a process. |
| `PT_SET_SYSCALL` | Change the syscall number of a process. |
| `PT_SET_THREAD_AREA` | Change a TLS entry in the GDT. |
| `PT_SETCRUNCHREGS` | Set the Crunch state of a process. |
| `PT_SETEVRREGS` | Set all SPE registers used by a process. |
| `PT_SETFPREGS` | Set all floating point registers used by a process. |
| `PT_SETFPXREGS` | Set all extended floating point registers used by a processes. |
| `PT_SETHBPREGS` | Set all hardware breakpoint registers. |
| `PT_SETREGS` | Set all general purpose registers used by a process. |
| `PT_SETREGS64` | Same as `PTRACE_SETREGS` except a 32-bit process will set the full 64-bit registers. |
| `PT_SETVFPREGS` | Set all VFP registers used by a process. |
| `PT_SETVRREGS` | Set all altivec registers used by a process. |
| `PT_SETVSRREGS` | Set the first 32 VSX registers of a process. |
| `PT_SETWMMXREGS` | Set the iWMMXt state of a process. |
| `PT_SIGEXC` | signals as exceptions for `current_proc` |
| `PT_STEPBLOCK` | Execute process until next taken branch. |
| `PT_SYSEMU` | Continue and stop at the next syscall, it will not be executed. |
| `PT_SYSEMU_SINGLESTEP` | Single step the process, the next syscall will not be executed. |
| `PT_THUPDATE` | signal for thread# |
| `PT_TRACE_ME` | glibc exports a different set of PT_ names too... |
| `PTHREAD_ATTR_NO_SIGMASK_NP` | Special return value from `pthread_attr_getsigmask_np` if the signal mask has not been set. |
| `PTHREAD_BARRIER_SERIAL_THREAD` | Value returned by '`pthread_barrier_wait`' for one of the threads after the required number of threads have called this function. -1 is distinct from 0 and all... |
| `PTHREAD_MUTEX_DEFAULT` | Mutex type attributes |
| `PTHREAD_MUTEX_NORMAL` | Mutex type attributes |
| `PTHREAD_MUTEX_POLICY_FAIRSHARE_NP` | Mutex policy attributes |
| `PTRACE_POKEUSER` | glibc uses different PTRACE_ names from the kernel for these two... |
| `PTRDIFF_MAX` | The largest `s64`, 9223372036854775807. |
| `PTRDIFF_MIN` | The smallest `s64`, -9223372036854775808. |
| `QUAD_MAX` | The largest `s64`, 9223372036854775807. |
| `QUAD_MIN` | The smallest `s64`, -9223372036854775808. |
| `R_AARCH64_TLS_DTPREL` | Linux traditionally doesn't have the trailing 64 that BSD has on these. |
| `R_ARM_TLS_DESC` | TODO: upstream these to FreeBSD? |
| `R_RISCV_TLSDESC` | FreeBSD is missing these, found in https://github.com/riscv-non-isa/riscv-elf-psabi-doc/blob/master/riscv-elf.adoc#relocations so I've sent https://github.com/freebsd/freebsd-src/pull/1141 upstream. |
| `R_X86_64_JUMP_SLOT` | FreeBSD spells this slightly differently to Linux. |
| `RB_ALTBOOT` | use /boot.old vs /boot |
| `RB_ASKNAME` | ask for file name to reboot from |
| `RB_AUTOBOOT` | The glibc name for the `reboot` flag `LINUX_REBOOT_CMD_RESTART`. |
| `RB_DFLTROOT` | use compiled-in rootdev |
| `RB_DISABLE_CAD` | The glibc name for the `reboot` flag `LINUX_REBOOT_CMD_CAD_OFF`. |
| `RB_ENABLE_CAD` | The glibc name for the `reboot` flag `LINUX_REBOOT_CMD_CAD_ON`. |
| `RB_HALT` | don't reboot, just halt |
| `RB_HALT_SYSTEM` | The glibc name for the `reboot` flag `LINUX_REBOOT_CMD_HALT`. |
| `RB_INITNAME` | name given for /etc/init |
| `RB_KEXEC` | Reboot system into new kernel. |
| `RB_NOSYNC` | dont sync before reboot |
| `RB_PANIC` | panic the kernel |
| `RB_PANIC_FORCERESET` | do force-reset panic |
| `RB_PANIC_ZPRINT` | add zprint info to panic string |
| `RB_POWER_OFF` | The glibc name for the `reboot` flag `LINUX_REBOOT_CMD_POWER_OFF`. |
| `RB_QUICK` | quick and ungraceful reboot with file system caches flushed |
| `RB_SAFEBOOT` | booting safe |
| `RB_SINGLE` | reboot to single user only |
| `RB_SW_SUSPEND` | Suspend system using software suspend. |
| `RB_UNIPROC` | don't start slaves |
| `RB_UPSDELAY` | Delays restart by 5 minutes |
| `RE_BACKSLASH_ESCAPE_IN_LISTS` | If this bit is not set, then \ inside a bracket expression is literal. |
| `RE_BK_PLUS_QM` | If this bit is not set, then + and ? are operators, and \+ and \? are literals. |
| `RE_CARET_ANCHORS_HERE` | This bit is used internally like `RE_CONTEXT_INDEP_ANCHORS` but only for ^, because it is difficult to scan the regex backwards to find whether ^ should be... |
| `RE_CHAR_CLASSES` | If this bit is set, then character classes are supported. |
| `RE_CONTEXT_INDEP_ANCHORS` | If this bit is set, then ^ and $ are always anchors (outside bracket expressions, of course). |
| `RE_CONTEXT_INDEP_OPS` | If this bit is set, then special characters are always special regardless of where they are in the pattern. |
| `RE_CONTEXT_INVALID_DUP` | If this bit is set, then \{ cannot be first in a regex or immediately after an alternation, open-group or \} operator. |
| `RE_CONTEXT_INVALID_OPS` | If this bit is set, then *, +, ?, and { cannot be first in an re or immediately after an alternation or begin-group operator. |
| `RE_DEBUG` | If this bit is set, turn on internal regex debugging. |
| `RE_DOT_NEWLINE` | If this bit is set, then . matches newline. |
| `RE_DOT_NOT_NULL` | If this bit is set, then . doesn't match NUL. |
| `RE_HAT_LISTS_NOT_NEWLINE` | If this bit is set, nonmatching lists [^...] do not match newline. |
| `RE_ICASE` | If this bit is set, then ignore case when matching. |
| `RE_INTERVALS` | If this bit is set, either \{...\} or {...} defines an interval, depending on `RE_NO_BK_BRACES`. |
| `RE_INVALID_INTERVAL_ORD` | If this bit is set, a syntactically invalid interval is treated as a string of ordinary characters. |
| `RE_LIMITED_OPS` | If this bit is set, +, ? and \| aren't recognized as operators. |
| `RE_NEWLINE_ALT` | If this bit is set, newline is an alternation operator. |
| `RE_NO_BK_BRACES` | If this bit is set, then '{...}' defines an interval, and \{ and \} are literals. |
| `RE_NO_BK_PARENS` | If this bit is set, (...) defines a group, and \( and \) are literals. |
| `RE_NO_BK_REFS` | If this bit is set, then <digit> matches <digit>. |
| `RE_NO_BK_VBAR` | If this bit is set, then \| is an alternation operator, and \\| is literal. |
| `RE_NO_EMPTY_RANGES` | If this bit is set, then an ending range point collating higher than the starting range point, as in [z-a], is invalid. |
| `RE_NO_GNU_OPS` | If this bit is set, do not process the GNU regex operators. |
| `RE_NO_POSIX_BACKTRACKING` | If this bit is set, succeed as soon as we match the whole pattern, without further backtracking. |
| `RE_NO_SUB` | If this bit is set, then `no_sub` will be set to 1 during `re_compile_pattern`. |
| `RE_SYNTAX_ED` | P1003.2/D11.2, section 4.20.7.1, lines 5078ff. |
| `RE_SYNTAX_EMACS` | Define combinations of the above bits for the standard possibilities. |
| `RE_SYNTAX_POSIX_EGREP` | POSIX grep -E behavior is no longer incompatible with GNU. |
| `RE_SYNTAX_POSIX_MINIMAL_BASIC` | Differs from ..._POSIX_BASIC only in that `RE_BK_PLUS_QM` becomes `RE_LIMITED_OPS`, i.e., \? \+ \\| are not recognized. |
| `RE_SYNTAX_POSIX_MINIMAL_EXTENDED` | Differs from ..._POSIX_EXTENDED in that `RE_CONTEXT_INDEP_OPS` is removed and `RE_NO_BK_REFS` is added. |
| `RE_UNMATCHED_RIGHT_PAREN_ORD` | If this bit is set, then an unmatched ) is ordinary. |
| `REG_ATOI` | convert name to number (!) |
| `REG_BACKR` | force use of backref code |
| `REG_BASIC` | `regcomp` flags |
| `REG_ITOA` | convert number to name (!) |
| `REG_LARGE` | force large representation |
| `REG_NOMATCH` | `regerror` flags |
| `REG_NOTBOL` | `regexec` flags |
| `REG_TRACE` | tracing of execution |
| `REGTYPE` | Regular file type flag. |
| `required_argument` | A `has_arg` value for `struct option`. |
| `RES_DEBUG` | print debug messages |
| `RES_DEFNAMES` | use default domain name |
| `RES_DFLRETRY` | Default #/tries. |
| `RES_DNSRCH` | search up local domain tree |
| `RES_IGNTC` | ignore trucation errors |
| `RES_INIT` | address initialized |
| `RES_MAXNDOTS` | should reflect bit field size |
| `RES_MAXRETRANS` | only for resolv.conf/RES_OPTIONS |
| `RES_MAXRETRY` | only for resolv.conf/RES_OPTIONS |
| `RES_MAXTIME` | Infinity, in milliseconds. |
| `RES_NOAAAA` | Suppress AAAA queries. |
| `RES_NOALIASES` | shuts off HOSTALIASES feature |
| `RES_NORELOAD` | No automatic configuration reload. |
| `RES_NOTLDQUERY` | Do not look up unqualified name as a TLD. |
| `RES_PRF_STATS` | Resolver "pfcode" values. |
| `RES_RECURSE` | recursion desired |
| `RES_ROTATE` | rotate ns list after each query |
| `RES_SNGLKUP` | one outstanding request at a time |
| `RES_SNGLKUPREOP` | -"-, but open new socket for each request |
| `RES_STAYOPEN` | Keep TCP socket open |
| `RES_TIMEOUT` | min. seconds between retries |
| `RES_TRUSTAD` | Request AD bit, keep it in responses. |
| `RES_USE_DNSSEC` | use DNSSEC using OK bit in OPT |
| `RES_USE_EDNS0` | Use EDNS0. |
| `RES_USEVC` | use virtual circuit |
| `RMON_ENABLE_CPUUSAGE_MONITOR` | Codes for Mach resource management (`DBG_MACH_RESOURCE`) _K32A/B codes start at double the low nibble |
| `RTF_LINKRT` | link specific - device match |
| `RTF_NOFORWARD` | Forwarding inhibited. |
| `RTF_NOPMTUDISC` | Do not send packets with DF. |
| `RTF_STATIC` | Manually injected route. |
| `RTF_THROW` | Go to next class. |
| `RTF_XRESOLVE` | External resolver. |
| `RTLD_DEFAULT` | If the first argument to `dlsym` or `dlvsym` is set to `RTLD_DEFAULT` the run-time address of the symbol called NAME in the global scope is returned. |
| `RTLD_GLOBAL` | A `dlopen` flag to make symbols from this library available to later libraries. |
| `RTLD_LAZY` | Not supported on Android; Android always uses `RTLD_NOW`. |
| `RTLD_LOCAL` | A `dlopen` flag to not make symbols from this library available to later libraries. |
| `RTLD_MAIN_ONLY` | Search main executable only |
| `RTLD_NEXT` | If the first argument of `dlsym` or `dlvsym` is set to `RTLD_NEXT` the run-time address of the symbol called NAME in the next shared object is returned. |
| `RTLD_NODELETE` | A `dlopen` flag to ignore later `dlclose` calls on this library. |
| `RTLD_NOLOAD` | A `dlopen` flag to not actually load the given library; used to test whether the library is already loaded. |
| `RTLD_NOW` | A `dlopen` flag to resolve all undefined symbols before `dlopen` returns. |
| `RTLD_SELF` | Search this and subsequent objects |
| `RTMSG_AR_FAILED` | Address Resolution failed. |
| `S_BLKSIZE` | Block size for `st_blocks`. |
| `SARMAG` | The length of the magic at the beginning of a `.a` file. |
| `SCM_CREDS` | process creds (struct cmsgcred) |
| `SCM_TIMESTAMP_MONOTONIC` | timestamp (`uint64_t`) |
| `SCNb16` | `uint16_t` |
| `SCNB16` | `uint16_t` |
| `SCNb32` | `uint32_t` |
| `SCNB32` | `uint32_t` |
| `SCNb8` | `uint8_t` |
| `SCNB8` | `uint8_t` |
| `SCNbFAST8` | `uint_fast8_t` |
| `SCNBFAST8` | `uint_fast8_t` |
| `SCNbLEAST16` | `uint_least16_t` |
| `SCNBLEAST16` | `uint_least16_t` |
| `SCNbLEAST32` | `uint_least32_t` |
| `SCNBLEAST32` | `uint_least32_t` |
| `SCNbLEAST8` | `uint_least8_t` |
| `SCNBLEAST8` | `uint_least8_t` |
| `SCNbMAX` | `uintmax_t` |
| `SCNBMAX` | `uintmax_t` |
| `SCNd16` | `int16_t` |
| `SCNd32` | `int32_t` |
| `SCNd8` | `int8_t` |
| `SCNdFAST8` | `int_fast8_t` |
| `SCNdLEAST16` | `int_least16_t` |
| `SCNdLEAST32` | `int_least32_t` |
| `SCNdLEAST8` | `int_least8_t` |
| `SCNdMAX` | `intmax_t` |
| `SCNi16` | `int16_t` |
| `SCNi32` | `int32_t` |
| `SCNi8` | `int8_t` |
| `SCNiFAST8` | `int_fast8_t` |
| `SCNiLEAST16` | `int_least16_t` |
| `SCNiLEAST32` | `int_least32_t` |
| `SCNiLEAST8` | `int_least8_t` |
| `SCNiMAX` | `intmax_t` |
| `SCNo16` | `uint16_t` |
| `SCNo32` | `uint32_t` |
| `SCNo8` | `uint8_t` |
| `SCNoFAST8` | `uint_fast8_t` |
| `SCNoLEAST16` | `uint_least16_t` |
| `SCNoLEAST32` | `uint_least32_t` |
| `SCNoLEAST8` | `uint_least8_t` |
| `SCNoMAX` | `uintmax_t` |
| `SCNu16` | `uint16_t` |
| `SCNu32` | `uint32_t` |
| `SCNu8` | `uint8_t` |
| `SCNuFAST8` | `uint_fast8_t` |
| `SCNuLEAST16` | `uint_least16_t` |
| `SCNuLEAST32` | `uint_least32_t` |
| `SCNuLEAST8` | `uint_least8_t` |
| `SCNuMAX` | `uintmax_t` |
| `SCNx16` | `uint16_t` |
| `SCNx32` | `uint32_t` |
| `SCNx8` | `uint8_t` |
| `SCNxFAST8` | `uint_fast8_t` |
| `SCNxLEAST16` | `uint_least16_t` |
| `SCNxLEAST32` | `uint_least32_t` |
| `SCNxLEAST8` | `uint_least8_t` |
| `SCNxMAX` | `uintmax_t` |
| `SCOPE_DELIMITER` | Scope delimit character |
| `SEARCHFS_MAX_SEARCHPARMS` | we currently aren't anywhere near this amount for a valid fssearchblock.sizeofsearchparams1 or fssearchblock.sizeofsearchparams2 but we put a sanity check in to avoid abuse of the value passed in... |
| `SEM_A` | alter permission |
| `SEM_R` | read permission |
| `SF_APPEND` | writes to file may only append |
| `SF_ARCHIVED` | file is archived |
| `SF_DATALESS` | file is dataless object |
| `SF_FIRMLINK` | file is a firmlink |
| `SF_IMMUTABLE` | file may not be changed |
| `SF_NOUNLINK` | Item may not be removed, renamed or mounted on |
| `SF_RESTRICTED` | entitlement required for writing |
| `SF_SETTABLE` | mask of superuser changeable flags |
| `SF_SUPPORTED` | mask of superuser supported flags |
| `SF_SYNTHETIC` | mask of system read-only synthetic flags |
| `SFI_SET_WINDOW` | Codes for Selective Forced Idle (`DBG_MACH_SFI`) |
| `SHADOW` | Paths to the user database files. |
| `SHMLBA` | `[XSI]` Segment low boundary address multiple |
| `SHT_ANDROID_REL` | Android compressed REL/RELA sections. |
| `SHT_ANDROID_RELR` | Experimental support for `SHT_RELR` sections. |
| `SHT_RELR` | http://www.sco.com/developers/gabi/latest/ch4.sheader.html |
| `SIG_ATOMIC_MAX` | The largest `s32`, 2147483647. |
| `SIG_ATOMIC_MIN` | The smallest `s32`, -2147483648. |
| `SO_DONTTRUNC` | APPLE: Retain unread data (ATOMIC proto) |
| `SO_LABEL` | deprecated |
| `SO_LINGER_SEC` | linger on close if data present (in seconds) |
| `SO_NET_SERVICE_TYPE` | Network service type |
| `SO_NETSVC_MARKING_LEVEL` | Get QoS marking in effect for socket |
| `SO_NKE` | APPLE: Install socket-level NKE |
| `SO_NOADDRERR` | APPLE: Returns EADDRNOTAVAIL when src is not available anymore |
| `SO_NOSIGPIPE` | APPLE: No SIGPIPE on EPIPE |
| `SO_NOTIFYCONFLICT` | APPLE: send notification if there is a bind on a port which is already in use |
| `SO_NP_EXTENSIONS` | To turn off some POSIX behavior |
| `SO_NREAD` | APPLE: get 1st-packet byte count |
| `SO_NUMRCVPKT` | number of datagrams in receive socket buffer |
| `SO_NWRITE` | APPLE: Get number of bytes currently in send socket buffer |
| `SO_PEERLABEL` | deprecated |
| `SO_RANDOMPORT` | APPLE: request local port randomization |
| `SO_RESOLVER_SIGNATURE` | A signed data blob from the system resolver |
| `SO_REUSESHAREUID` | APPLE: Allow reuse of port/socket by different userids |
| `SO_TIMESTAMP_MONOTONIC` | Monotonically increasing timestamp on rcvd dgram |
| `SO_UPCALLCLOSEWAIT` | APPLE: block on close until an upcall returns |
| `SO_USELOOPBACK` | bypass hardware when possible |
| `SO_WANTMORE` | APPLE: Give hint when more data ready |
| `SO_WANTOOBFLAG` | APPLE: Want OOB in `MSG_FLAG` on receive |
| `SOCK_MAXADDRLEN` | longest possible addresses |
| `SOI_S_ASYNC` | async i/o notify |
| `SOI_S_CANTRCVMORE` | can't receive more data from peer |
| `SOI_S_CANTSENDMORE` | can't send more data to peer |
| `SOI_S_COMP` | unaccepted, complete connection |
| `SOI_S_DRAINING` | close waiting for blocked system calls to drain |
| `SOI_S_INCOMP` | Unaccepted, incomplete connection |
| `SOI_S_ISCONNECTED` | socket connected to a peer |
| `SOI_S_ISCONNECTING` | in process of connecting to peer |
| `SOI_S_ISDISCONNECTED` | socket disconnected from peer |
| `SOI_S_ISDISCONNECTING` | in process of disconnecting |
| `SOI_S_NBIO` | non-blocking ops |
| `SOI_S_NOFDREF` | no file table ref any more |
| `SOI_S_PRIV` | privileged for broadcast, raw... |
| `SOI_S_RCVATMARK` | at mark on input |
| `SOL_LOCAL` | Level number of get/setsockopt for local domain sockets |
| `SONPX_SETOPTSHUT` | flag for allowing setsockopt after shutdown |
| `SPLICE_F_GIFT` | Flag for `splice`. |
| `SPLICE_F_MORE` | Flag for `splice`. |
| `SPLICE_F_MOVE` | Flag for `splice`. |
| `SPLICE_F_NONBLOCK` | Flag for `splice`. |
| `SRCHFS_START` | Searchfs |
| `SSIZE_MAX` | The largest `s64`, 9223372036854775807. |
| `ST_MANDLOCK` | Flag for `f_flag` in `struct statvfs`: mandatory locking permitted. |
| `ST_NOATIME` | Flag for `f_flag` in `struct statvfs`: access times not updated. |
| `ST_NODEV` | Flag for `f_flag` in `struct statvfs`: access to device files disallowed. |
| `ST_NODIRATIME` | Flag for `f_flag` in `struct statvfs`: directory access times not updated. |
| `ST_NOEXEC` | Flag for `f_flag` in `struct statvfs`: execution disallowed. |
| `ST_NOSUID` | Flag for `f_flag` in `struct statvfs`: setuid/setgid ignored. |
| `ST_NOSYMFOLLOW` | Flag for `f_flag` in `struct statvfs`: don't follow symlinks. |
| `ST_RDONLY` | Flag for `f_flag` in `struct statvfs`: mounted read-only. |
| `ST_RELATIME` | Flag for `f_flag` in `struct statvfs`: see `MS_RELATIME`. |
| `ST_SYNCHRONOUS` | Flag for `f_flag` in `struct statvfs`: writes synced immediately. |
| `STACKSHOT_KERN_RECORD` | START/END, internal stackshot |
| `STACKSHOT_RECORD` | START/END, syscall stackshot |
| `STACKSHOT_RECORD_SHORT` | ran out of space inside stackshot, growing buffer |
| `SWAP_FLAG_DISCARD` | `swapon` flag to discard pages. |
| `SWAP_FLAG_PREFER` | `swapon` flag to give this swap area a non-default priority. |
| `SWAP_FLAG_PRIO_MASK` | See `SWAP_FLAG_PREFER`. |
| `SWAP_FLAG_PRIO_SHIFT` | See `SWAP_FLAG_PREFER`. |
| `SYMTYPE` | Symbolic link type flag. |
| `SYNC_VOLUME_FULLSYNC` | Flush data and metadata to platter, not just to disk cache |
| `SYNC_VOLUME_WAIT` | Wait for sync to complete |
| `SYS___mac_execve` | 376 377 378 379 |
| `SYS_bsdthread_register` | 365 old `stack_snapshot` |
| `SYS_csops` | 168 old ustat |
| `SYS_fchflagsat` | 206 old ATsocket 207 old ATgetmsg 208 old ATputmsg 209 old ATsndreq 210 old ATsndrsp 211 old ATgetreq 212 old ATgetrsp 213 Reserved for AppleTalk |
| `SYS_funmount` | 162 old getdomainname 163 old setdomainname |
| `SYS_getattrlist` | 219 old fstatv |
| `SYS_getaudit_addr` | 355 old getaudit 356 old setaudit |
| `SYS_getdtablesize` | 87 old gethostname 88 old sethostname |
| `SYS_getfh` | 160 old `async_daemon` |
| `SYS_getfsstat` | 17 old break |
| `SYS_gethostuuid` | 141 old getpeername |
| `SYS_iopolicysys` | 321 old `__pthread_cond_wait` |
| `SYS_issetugid` | 326 |
| `SYS_kas_info` | 437 old `shared_region_slide_np` 438 old `shared_region_map_and_slide_np` |
| `SYS_kdebug_typefilter` | 174 old getdents 175 old `gc_control` 176 old `add_profil` |
| `SYS_mach_eventlink_signal` | 495 |
| `SYS_NMLN` | The maximum length of any field in `struct utsname`. |
| `SYS_open_extended` | 275 old `sem_init` 276 old `sem_destroy` |
| `SYS_proc_info` | 335 old utrace |
| `SYS_pselect` | 391 392 393 |
| `SYS_searchfs` | 224 old checkuseraccess or fsgetpath |
| `SYS_thread_selfid` | 370 old `__semwait_signal` 371 old `__semwait_signal` |
| `SYS_vm_pressure_monitor` | 295 old `shared_region_map_np` |
| `SYSDIAGNOSE_NOTIFY_USER` | Codes for sysdiagnose (`DBG_MACH_SYSDIAGNOSE`) |
| `TCP6_MSS` | Default maximum segment size for TCP6. |
| `TCP_CONNECTION_INFO` | State of TCP connection |
| `TCP_CONNECTIONTIMEOUT` | connection timeout |
| `TCP_COOKIE_IN_ALWAYS` | Discard SYN without cookie |
| `TCP_COOKIE_MAX` | 128-bits |
| `TCP_COOKIE_MIN` | 64-bits |
| `TCP_COOKIE_OUT_NEVER` | Prohibit outgoing cookies, supercedes everything. |
| `TCP_COOKIE_TRANSACTIONS` | TCP Cookie Transactions |
| `TCP_ENABLE_ECN` | Enable ECN on a connection |
| `TCP_KEEPALIVE` | idle time used when `SO_KEEPALIVE` is enabled |
| `TCP_MAX_SACK` | MAX # SACKs sent in any segment |
| `TCP_MAX_WINSHIFT` | maximum window shift |
| `TCP_MAXHLEN` | max length of header in bytes |
| `TCP_MAXWIN` | largest value for (unscaled) window |
| `TCP_MINMSS` | `TCP_MINMSS` is defined to be 216 which is fine for the smallest link MTU (256 bytes, SLIP interface) in the Internet. |
| `TCP_MSS` | Default maximum segment size for TCP. |
| `TCP_NOOPT` | don't use TCP options |
| `TCP_NOPUSH` | don't push last block of write |
| `TCP_RXT_CONNDROPTIME` | time after which tcp retransmissions will be stopped and the connection will be dropped |
| `TCP_RXT_FINDROP` | when this option is set, drop a connection after retransmitting the FIN 3 times. |
| `TCP_S_DATA_IN` | Was data received? |
| `TCP_S_DATA_OUT` | Was data sent? |
| `TCP_SENDMOREACKS` | always ack every other packet |
| `TCPCI_OPT_ECN` | ECN enabled |
| `TCPCI_OPT_SACK` | SACK enabled |
| `TCPCI_OPT_TIMESTAMPS` | Timestamps enabled |
| `TCPCI_OPT_WSCALE` | Window scaling enabled |
| `TCPOLEN_ACCECN_COUNTER` | Length of each AccECN counter |
| `TCPOLEN_ACCECN_EMPTY` | Empty option contains kind and length |
| `TCPOLEN_SACK` | len of sack block |
| `TCPOPT_ACCECN0` | AccECN Order 0 |
| `TCPOPT_ACCECN1` | AccECN Order 1 |
| `TCPOPT_CC` | CC options: RFC-1644 |
| `TCPOPT_SACK_PERMIT_HDR` | Option definitions |
| `TCPOPT_SIGNATURE` | Keyed MD5: RFC 2385 |
| `TFD_CLOEXEC` | The `timerfd_create` flag for a close-on-exec file descriptor. |
| `TFD_NONBLOCK` | The `timerfd_create` flag for a non-blocking file descriptor. |
| `TFD_TIMER_ABSTIME` | The `timerfd_settime` flag to use absolute rather than relative times. |
| `TFD_TIMER_CANCEL_ON_SET` | The `timerfd_settime` flag to cancel an absolute timer if the realtime clock changes. |
| `TGEXEC` | Executable by group mode field bit. |
| `TGREAD` | Readable by group mode field bit. |
| `TGWRITE` | Writable by group mode field bit. |
| `TH_AE` | maps into `th_x2` |
| `TH_FLAGS_IDLE` | thread is an idle thread |
| `TH_FLAGS_SWAPPED` | thread is swapped out |
| `TH_STATE_HALTED` | thread is halted at a clean point |
| `TH_STATE_RUNNING` | thread is running normally |
| `TH_STATE_STOPPED` | thread is stopped |
| `TH_STATE_UNINTERRUPTIBLE` | thread is in an uninterruptible wait |
| `TH_STATE_WAITING` | thread is waiting normally |
| `THREAD_ADDED_TO_TURNSTILE_WAITQ` | Codes for `TURNSTILE_HEAP_OPERATIONS` |
| `TMAGIC` | `.tar` file magic. |
| `TMAGLEN` | `.tar` file magic length in bytes. |
| `TOEXEC` | Executable by other mode field bit. |
| `TOREAD` | Readable by other mode field bit. |
| `TOWRITE` | Writable by other mode field bit. |
| `TRACE_DATA_NEWTHREAD` | The Kernel Debug events: |
| `TRY_AGAIN` | Non-Authoritative Host not found, or SERVERFAIL |
| `TSGID` | Set-GID mode field bit. |
| `TSI_S__CLOSE_WAIT` | rcvd fin, waiting for close |
| `TSI_S_CLOSED` | closed |
| `TSI_S_CLOSING` | closed xchd FIN; await FIN ACK |
| `TSI_S_ESTABLISHED` | established |
| `TSI_S_FIN_WAIT_1` | have closed, sent fin |
| `TSI_S_FIN_WAIT_2` | have closed, fin is acked |
| `TSI_S_LAST_ACK` | had fin and close; await FIN ACK |
| `TSI_S_LISTEN` | listening for connection |
| `TSI_S_RESERVED` | pseudo state: reserved |
| `TSI_S_SYN_RECEIVED` | have send and received syn |
| `TSI_S_SYN_SENT` | active, have sent syn |
| `TSI_S_TIME_WAIT` | in 2*msl quiet wait after close |
| `TSI_T_2MSL` | 2*msl quiet time timer |
| `TSI_T_KEEP` | keep alive |
| `TSI_T_PERSIST` | retransmit persistence |
| `TSI_T_REXMT` | retransmit |
| `TSUID` | Set-UID mode field bit. |
| `TSVTX` | Directory restricted deletion mode field bit. |
| `TTCP_CLIENT_SND_WND` | dflt send window for T/TCP client |
| `TTYDEF_IFLAG` | Defaults on "first" open. |
| `TUEXEC` | Executable by user mode field bit. |
| `TUREAD` | Readable by user mode field bit. |
| `TURNSTILE_HEAP_OPERATIONS` | Subclasses for Turnstiles (`DBG_TURNSTILE`) |
| `TURNSTILE_PREPARE` | Codes for `TURNSTILE_FREELIST_OPERATIONS` |
| `TURNSTILE_PRIORITY_CHANGE` | Codes for `TURNSTILE_PRIORITY_OPERATIONS` |
| `TUWRITE` | Writable by user mode field bit. |
| `TVERSION` | `.tar` file version. |
| `TVERSLEN` | `.tar` file version length in bytes. |
| `TZ_MAGIC` |  |
| `TZ_MAX_CHARS` | Maximum number of abbreviation characters |
| `TZ_MAX_LEAPS` | Maximum number of leap second corrections |
| `TZ_MAX_TYPES` | Limited by what (unsigned char)'s can hold |
| `UDP_NOCKSUM` | don't checksum outbound payloads |
| `UF_APPEND` | writes to file may only append |
| `UF_COMPRESSED` | file is compressed (some file-systems) |
| `UF_DATAVAULT` | entitlement required for reading and writing |
| `UF_HIDDEN` | hint that this item should not be displayed in a GUI |
| `UF_IMMUTABLE` | file may not be changed |
| `UF_NODUMP` | do not dump file |
| `UF_OPAQUE` | directory is opaque wrt. union |
| `UF_SETTABLE` | mask of owner changeable flags |
| `UF_TRACKED` | `UF_TRACKED` is used for dealing with document IDs. |
| `UINT_FAST8_MAX` | The largest `u8`, 255. |
| `UINT_LEAST16_MAX` | The largest `u16`, 65535. |
| `UINT_LEAST8_MAX` | The largest `u8`, 255. |
| `UMOUNT_NOFOLLOW` | The `umount2` flag to not dereference the mount point path if it's a symbolic link. |
| `USER_BC_BASE_MAX` | int: `BC_BASE_MAX` |
| `USER_BC_DIM_MAX` | int: `BC_DIM_MAX` |
| `USER_BC_SCALE_MAX` | int: `BC_SCALE_MAX` |
| `USER_BC_STRING_MAX` | int: `BC_STRING_MAX` |
| `USER_COLL_WEIGHTS_MAX` | int: `COLL_WEIGHTS_MAX` |
| `USER_CS_PATH` | string: `_CS_PATH` |
| `USER_EXPR_NEST_MAX` | int: `EXPR_NEST_MAX` |
| `USER_LINE_MAX` | int: `LINE_MAX` |
| `USER_MAXID` | number of valid user ids |
| `USER_POSIX2_C_BIND` | int: `POSIX2_C_BIND` |
| `USER_POSIX2_C_DEV` | int: `POSIX2_C_DEV` |
| `USER_POSIX2_CHAR_TERM` | int: `POSIX2_CHAR_TERM` |
| `USER_POSIX2_FORT_DEV` | int: `POSIX2_FORT_DEV` |
| `USER_POSIX2_FORT_RUN` | int: `POSIX2_FORT_RUN` |
| `USER_POSIX2_LOCALEDEF` | int: `POSIX2_LOCALEDEF` |
| `USER_POSIX2_SW_DEV` | int: `POSIX2_SW_DEV` |
| `USER_POSIX2_UPE` | int: `POSIX2_UPE` |
| `USER_POSIX2_VERSION` | int: `POSIX2_VERSION` |
| `USER_RE_DUP_MAX` | int: `RE_DUP_MAX` |
| `USER_STREAM_MAX` | int: `POSIX2_STREAM_MAX` |
| `USER_TZNAME_MAX` | int: `POSIX2_TZNAME_MAX` |
| `UTIME_NOW` | Used in the `tv_nsec` field of an argument to utimensat()/futimens() to set that time to the current time. |
| `UTIME_OMIT` | Used in the `tv_nsec` field of an argument to utimensat()/futimens() to _not_ set that time. |
| `UTMPX_CHANGE_NOTIFICATION` | notify(3) change notification name |
| `UTMPX_FILE` | Compatibility names for the strings of the canonical file names. |
| `VFS_CONF` | struct: vfsconf for filesystem given as next argument |
| `VFS_CTL_DISC` | server disconnected |
| `VFS_CTL_NEWADDR` | reconnect to new address |
| `VFS_CTL_NOLOCKS` | disable file locking |
| `VFS_CTL_NSTATUS` | netfs mount status |
| `VFS_CTL_OSTATFS` | old legacy statfs |
| `VFS_CTL_QUERY` | anything wrong? |
| `VFS_CTL_SADDR` | get server address |
| `VFS_CTL_SERVERINFO` | information about fs server |
| `VFS_CTL_STATFS` | statfs64 |
| `VFS_CTL_STATFS64` | statfs64 |
| `VFS_CTL_TIMEO` | set timeout for vfs notification |
| `VFS_CTL_UMOUNT` | unmount |
| `VFS_CTL_VERS1` | vfsidctl API version. |
| `VFS_GENERIC` | generic filesystem information |
| `VFS_LOOKUP` | VFS lookup events |
| `VFS_MAXTYPENUM` | int: highest defined filesystem type |
| `VFS_NUMMNTOPS` | int: total num of vfs mount/unmount operations |
| `VM_DISCONNECT_ALL_PAGE_MAPPINGS` | Codes for Working Set Measurement (`DBG_MACH_WORKINGSET`) |
| `VM_LOADAVG` | struct loadavg |
| `VM_MACHFACTOR` | struct loadavg with mach factor |
| `VM_MAXID` | number of valid vm ids |
| `VM_METER` | struct vmmeter |
| `VM_SWAPUSAGE` | total swap usage |
| `VNODE_BLOCKMAP_NO_TRACK` | APFS Fusion: Do not track this request |
| `VNODE_CLUSTER_VERIFY` | Verification will be performed in the cluster layer |
| `VNODE_READ` | flags for `VNOP_BLOCKMAP` |
| `VNOVAL` | Token indicating no attribute value yet assigned. some user source uses this |
| `VOL_CAP_FMT_PERSISTENTOBJECTIDS` | `VOL_CAP_FMT_PERSISTENTOBJECTIDS`: When set, the volume has object IDs that are persistent (retain their values even when the volume is unmounted and remounted), and a file or directory can be looked... |
| `VOL_CAP_INT_SEARCHFS` | `VOL_CAP_INT_SEARCHFS`: When set, the volume implements the `searchfs` system call (the `vnop_searchfs` vnode operation). |
| `VOUCHER_MACH_MSG_API_VERSION` | @group `voucher_mach_msg` Prototypes |
| `VOUCHER_MACH_MSG_STATE_UNCHANGED` | @const `VOUCHER_MACH_MSG_STATE_UNCHANGED` |
| `VQ_ASSIST` | filesystem needs assistance from external program |
| `VQ_DEAD` | filesystem is dead, needs force unmount |
| `VQ_DESIRED_DISK` | the desired disk space |
| `VQ_FLAG40000` | placeholder |
| `VQ_FREE_SPACE_CHANGE` | free disk space has significantly changed |
| `VQ_IDLE_PURGE_NOTIFY` | Above nearlowdisk and below desired disk space |
| `VQ_LOWDISK` | we're low on space |
| `VQ_MOUNT` | new filesystem arrived |
| `VQ_NEARLOWDISK` | Above lowdisk and below desired disk space |
| `VQ_NEEDAUTH` | server bad auth |
| `VQ_NOTRESP` | server down |
| `VQ_NOTRESPLOCK` | server lockd down |
| `VQ_PURGEABLE_SPACE_CHANGE` | purgeable disk space has significantly changed |
| `VQ_QUOTA` | a user quota has been hit |
| `VQ_SERVEREVENT` | server issued notification/warning |
| `VQ_SYNCEVENT` | a sync just happened (not set by kernel starting Mac OS X 10.9) |
| `VQ_UNMOUNT` | filesystem has left |
| `VQ_UPDATE` | filesystem information has changed |
| `VQ_VERYLOWDISK` | file system has *very* little disk space left |
| `WAIT_ANY` | Any process. |
| `WAIT_MYPGRP` | Any process in my process group. |
| `WORKGROUP_INTERVAL_CHANGE` | thread work interval change |
| `WORKGROUP_INTERVAL_CREATE` | work interval creation |
| `WORKGROUP_INTERVAL_DESTROY` | work interval destruction |
| `WORKGROUP_INTERVAL_FINISH` | work interval finish call |
| `WORKGROUP_INTERVAL_SET_WORKLOAD_ID` | work interval set workload id |
| `WORKGROUP_INTERVAL_SET_WORKLOAD_ID_NAME` | work interval set workload id (name) |
| `WORKGROUP_INTERVAL_START` | work interval start call |
| `WORKGROUP_INTERVAL_UPDATE` | work interval update call |
| `WQ_EXCEEDED_ACTIVE_CONSTRAINED_THREAD_LIMIT` | `WQ_EXCEEDED_ACTIVE_CONSTRAINED_THREAD_LIMIT` is set when wq has pending thread requests for the constrained thread pool; but, has failed the allowance check because of active thread limit. |
| `WQ_EXCEEDED_CONSTRAINED_THREAD_LIMIT` |  |
| `WQ_EXCEEDED_COOPERATIVE_THREAD_LIMIT` | `WQ_EXCEEDED_COOPERATIVE_THREAD_LIMIT` is set if wq has scheduled cooperative threads upto the cooperative thread pool limit and there is still more work pending in the cooperative pool that require... |
| `WRDE_APPEND` | `wordexp` flags Argument |
| `WRDE_BADCHAR` | `wordexp` Return Values |
| `XATTR_FINDERINFO_NAME` | See the `ATTR_CMN_FNDRINFO` section of getattrlist(2) for details on FinderInfo |
| `XATTR_NODEFAULT` | Set this to bypass the default extended attribute file (dot-underscore file) |
| `XATTR_NOFOLLOW` | Don't follow symbolic links |
| `XATTR_NOFOLLOW_ANY` | Don't follow any symbolic links in the path |
| `XATTR_NOSECURITY` | Set this to bypass authorization checking (eg. if doing auth-related work) |
| `XATTR_RESOLVE_BENEATH` | path must reside in the hierarchy beneath the starting directory |
| `XATTR_SHOWCOMPRESSION` | option for f/getxattr() and f/listxattr() to expose the HFS Compression extended attributes |
| `ZALLOC_ZCRAM` | Codes for Zone Allocator (`DBG_MACH_ZALLOC`) |

## Procedures

| Name | Summary |
| --- | --- |
| `__assert` | `__assert()` is called by `assert()` on failure. |
| `__assert2` | `__assert2()` is called by `assert()` on failure. |
| `__assert_fail` | This prints an "Assertion failed" message and aborts. |
| `__assert_perror_fail` | Likewise, but prints the error text for ERRNUM. |
| `__cospif` | `__sinpi(x)` returns the sine of pi times x; `__cospi(x)` and `__tanpi(x)` return the cosine and tangent, respectively. |
| `__ctype_b_loc` | These are defined in ctype-info.c. The declarations here must match those in localeinfo.h. |
| `__errno` | Returns the address of the calling thread's `errno` storage. |
| `__errno_location` | The error code set by various library functions. |
| `__exp10f` | `__exp10(x)` returns 10**x. |
| `__getdelim` | Read up to (and including) a DELIMITER from STREAM into *LINEPTR (and null-terminate it). *LINEPTR is a pointer returned from malloc (or NULL), pointing to *N characters of space. |
| `__getpgid` | Get the process group ID of process PID. |
| `__iconv_get_list` | non-portable interfaces for iconv |
| `__inff` | Deprecated functions; use the INFINITY and NAN macros instead. |
| `__libc_current_sigrtmax` | Return number of available real-time signal with lowest priority. |
| `__libc_current_sigrtmin` | Return number of available real-time signal with highest priority. |
| `__mbrlen` | Return number of bytes in multibyte character pointed to by S. |
| `__memcmpeq` | Compare N bytes of S1 and S2. |
| `__mempcpy` | Copy N bytes of SRC to DEST, return pointer to bytes after the last written byte. |
| `__monstartup` | Set up data structures and start profiling. |
| `__posix_basename` | [basename(3)](http://man7.org/linux/man-pages/man3/basename.3.html) returns the final component of the given path. |
| `__pthread_unwind_next` | Internal interface to initiate cleanup. |
| `__res_state_` | Things involving an internal (static) resolver context. |
| `__sigbits` | List definitions after function declarations, or Reiser cpp gets upset. |
| `__sigsetjmp` | Store the calling environment in ENV, also saving the signal mask if SAVEMASK is nonzero. |
| `__sincosf` | `__sincos(x,sinp,cosp)` computes the sine and cosine of x with a single function call, storing the sine in the memory pointed to by sinp, and the cosine in the memory pointed to by cosp. |
| `__sincospif` | `__sincospi(x,sinp,cosp)` computes the sine and cosine of pi times x with a single function call, storing the sine in the memory pointed to by sinp, and the cosine in the memory pointed to by cosp. |
| `__stpcpy` | Copy SRC to DEST, returning the address of the terminating '\0' in DEST. |
| `__stpncpy` | Copy no more than N characters of SRC to DEST, returning the address of the last character written into DEST. |
| `__strtok_r` | Divide S into tokens separated by characters in DELIM. |
| `__system_property_find` | Returns a `prop_info` corresponding system property `name`, or nullptr if it doesn't exist. |
| `__system_property_find_nth` | Deprecated. |
| `__system_property_foreach` | Passes a `prop_info` for each system property to the provided callback. |
| `__system_property_get` | Deprecated. |
| `__system_property_read` | Deprecated. |
| `__system_property_set` | Sets system property `name` to `value`, creating the system property if it doesn't already exist. |
| `__sysv_signal` | The X/Open definition of `signal` specifies the SVID semantic. |
| `__tolower_l` | Return the lowercase version of C in locale L. |
| `__toupper_l` | Return the uppercase version of C. |
| `__uflow` | Slow-path routines used by the optimized inline functions in bits/stdio.h. |
| `__xpg_basename` | Return final component of PATH. |
| `_dl_find_object` | If ADDRESS is found in an object, fill in *RESULT and return 0. |
| `_Exit` | Terminate the program with STATUS without calling any of the functions registered with `atexit` or `on_exit`. |
| `_exit` | Terminate program execution with the low-order 8 bits of STATUS. |
| `_Fork` | This is similar to fork, however it does not run the atfork handlers neither reinitialize any internal locks in multithread case. |
| `_longjmp` | Equivalent to `siglongjmp`. |
| `_mcleanup` | Clean up profiling and write out gmon.out. |
| `_obstack_newchunk` | Declare the external functions we use; they are in obstack.c. |
| `_remove` | Remove file FILENAME. |
| `_setjmp` | Equivalent to `sigsetjmp` with the second argument 0, so that the signal mask is not saved. |
| `_toupper` | These are the same as `toupper` and `tolower` except that they do not check the argument for being in the range of a `char`. |
| `a64l` | Read a number from a string S in base 64 as above. |
| `access` | Test for access to NAME using the real UID and real GID. |
| `acct_` | Turn accounting on if NAME is an existing file. |
| `acl_add_flag_np` | nonstandard - manipulate flags on ACLs and entries |
| `acl_add_perm` | 23.1.6.2 (2) Manipulate permissions within an ACL entry |
| `acl_copy_entry` | 23.1.6.2 (1) ACL Entry manipulation |
| `acl_copy_ext` | 23.1.6.4 ACL Format translation |
| `acl_delete_def_file` | 23.1.6.3 ACL manipulation on an Object |
| `acl_dup` | 23.1.6.1 ACL Storage Management |
| `acl_get_qualifier` | 23.1.6.2 (3) Manipulate ACL entry tag type and qualifier |
| `acl_maximal_permset_mask_np` | nonstandard - manipulate permissions within an ACL entry using bitmasks |
| `acosf` | Math Functions |
| `addmntent` | Write the mount table entry described by MNT to STREAM. |
| `addseverity` | Add or remove severity level. |
| `adjtime` | Adjust the current time of day by the amount in DELTA. |
| `aio_cancel` | Try to cancel asynchronous I/O requests outstanding against file descriptor FILDES. |
| `aio_error` | Retrieve error status associated with AIOCBP. |
| `aio_fsync` | Force all operations associated with file desriptor described by `aio_fildes` member of AIOCBP. |
| `aio_read` | Enqueue read request for given number of bytes and the given priority. |
| `aio_return` | Return status associated with AIOCBP. |
| `aio_suspend` | Suspend calling thread until at least one of the asynchronous I/O operations referenced by LIST has completed. |
| `aio_write` | Enqueue write request for given number of bytes and the given priority. |
| `alarm` | Schedule an alarm. |
| `aligned_alloc` | ISO C variant of aligned allocation. |
| `alphasort` | [alphasort](http://man7.org/linux/man-pages/man3/alphasort.3.html) is a comparator for use with `scandir` that uses `strcoll`. |
| `alphasort64` | [alphasort64](http://man7.org/linux/man-pages/man3/alphasort.3.html) is a comparator for use with `scandir64` that uses `strcmp`. |
| `arc4random` | Return a random integer between zero and 2**32-1 (inclusive). |
| `arc4random_buf` | Fill the buffer with random data. |
| `arc4random_uniform` | Return a random number between zero (inclusive) and the specified limit (exclusive). |
| `atexit` | Register a function to be called when `exit` is called. |
| `atof` | Convert a string to a floating-point number. |
| `atoi` | Convert a string to an integer. |
| `atol` | Convert a string to a long integer. |
| `atoll` | Convert a string to a long long integer. |
| `backtrace` | Store up to SIZE return address of the current program state in ARRAY and return the exact number of values stored. |
| `backtrace_symbols` | Return names of functions from the backtrace list in ARRAY in a newly `malloc()`ed memory block. |
| `backtrace_symbols_fd` | This function is similar to `backtrace_symbols` but it writes the result immediately to a file. |
| `bind_textdomain_codeset` | Specify the character encoding in which the messages from the DOMAINNAME message catalog will be returned. |
| `bindtextdomain` | Specify that the DOMAINNAME message catalog will be found in DIRNAME rather than in the system locale data base. |
| `brk` | Set the end of accessible data space (aka "the break") to ADDR. |
| `bsearch` | Do a binary search for KEY in BASE, which consists of NMEMB elements of SIZE bytes each, using COMPAR to perform the comparisons. |
| `btowc` | Determine whether C constitutes a valid (one-byte) multibyte character. |
| `c16rtomb` | [c16rtomb(3)](http://man7.org/linux/man-pages/man3/c16rtomb.3.html) converts a single UTF-16 character to UTF-8. |
| `c32rtomb` | [c32rtomb(3)](http://man7.org/linux/man-pages/man3/c32rtomb.3.html) converts a single UTF-32 character to UTF-8. |
| `c8rtomb` | Write multibyte representation of `char8_t` C8 to S. |
| `call_once` | Call function `__FUNC` exactly once, even if invoked from several threads. |
| `canonicalize_file_name` | Return a malloc'd string containing the canonical absolute name of the existing named file. |
| `capget` | [capget(2)](http://man7.org/linux/man-pages/man2/capget.2.html) gets the calling thread's capabilities. |
| `capset` | [capset(2)](http://man7.org/linux/man-pages/man2/capset.2.html) sets the calling thread's capabilities. |
| `cfgetispeed` | Return the input baud rate stored in *`TERMIOS_P`. |
| `cfgetospeed` | Return the output baud rate stored in *`TERMIOS_P`. |
| `cfmakeraw` | Set *`TERMIOS_P` to indicate raw mode. |
| `cfsetispeed` | Set the input baud rate stored in *`TERMIOS_P` to SPEED. |
| `cfsetospeed` | Set the output baud rate stored in *`TERMIOS_P` to SPEED. |
| `cfsetspeed` | Set both the input and output baud rates in *`TERMIOS_OP` to SPEED. |
| `chdir` | Change the process's working directory to PATH. |
| `chmod` | Set file access permissions for FILE to MODE. |
| `chown` | Change the owner and group of FILE. |
| `chroot` | Make PATH be the root directory (the starting point for absolute paths). |
| `clearenv` | The `clearenv` was planned to be added to POSIX.1 but probably never made it. |
| `clearerr` | Clear the error and EOF indicators for STREAM. |
| `clearerr_unlocked` | Faster versions when locking is not required. |
| `clock_get_res` | Prototypes for compatibility |
| `close` | Close the file descriptor FD. |
| `close_range` | Close all file descriptors in the range FD up to `MAX_FD`. |
| `closedir` | [closedir(3)](http://man7.org/linux/man-pages/man3/closedir.3.html) closes a directory stream. |
| `closefrom` | Close all open file descriptors greater than or equal to LOWFD. |
| `closelog` | [closelog(3)](http://man7.org/linux/man-pages/man3/closelog.3.html) does nothing on Android. |
| `cnd_broadcast` | Unblock all threads currently waiting on condition variable pointed by `__COND`. |
| `cnd_destroy` | Destroy condition variable pointed by `__cond` and free all of its resources. |
| `cnd_init` | Initialize new condition variable pointed by `__COND`. |
| `cnd_signal` | Unblock one thread that currently waits on condition variable pointed by `__COND`. |
| `cnd_wait` | Block current thread on the condition variable pointed by `__COND`. |
| `confstr` | Get the value of the string-valued system variable NAME. |
| `copy_file_range` | Copy LENGTH bytes from INFD to OUTFD. |
| `copyfile` | receives: from path to source file system object to path to destination file system object state opaque blob for future extensibility Must be NULL in current implementation flags (described below)... |
| `creat` | [creat(2)](http://man7.org/linux/man-pages/man2/creat.2.html) creates a file. |
| `creat64` | See `creat`. |
| `crypt` | One-way hash PHRASE, returning a string suitable for storage in the user database. |
| `ctermid` | Return the name of the controlling terminal. |
| `cuserid` | Return the name of the current user. |
| `daemon` | Put the program in the background, and dissociate from the controlling terminal. |
| `dcgettext` | Look up MSGID in the DOMAINNAME message catalog for the current CATEGORY locale. |
| `dcngettext` | Similar to `dcgettext` but select the plural form corresponding to the number N. |
| `dgettext` | Look up MSGID in the DOMAINNAME message catalog for the current `LC_MESSAGES` locale. |
| `dirfd` | [dirfd(3)](http://man7.org/linux/man-pages/man3/dirfd.3.html) returns the file descriptor backing the given directory stream. |
| `dirname` | [dirname(3)](http://man7.org/linux/man-pages/man3/dirname.3.html) returns all but the final component of the given path. |
| `div` | Return the `div_t`, `ldiv_t` or `lldiv_t` representation of the value of NUMER over DENOM. |
| `dl_iterate_phdr` | [dl_iterate_phdr(3)](http://man7.org/linux/man-pages/man3/dl_iterate_phdr.3.html) calls the given callback once for every loaded shared object. |
| `dladdr` | [dladdr(3)](http://man7.org/linux/man-pages/man3/dladdr.3.html) returns information about the symbol at the given address. |
| `dladdr1` | Same as `dladdr`, but additionally sets *`EXTRA_INFO` according to FLAGS. |
| `dlclose` | [dlclose(3)](http://man7.org/linux/man-pages/man3/dlclose.3.html) decrements the reference count for the given shared library (and any libraries brought in by that library's... |
| `dlerror` | [dlerror(3)](http://man7.org/linux/man-pages/man3/dlerror.3.html) returns a human-readable error message describing the most recent failure from one of the <dlfcn.h> functions on the calling thread. |
| `dlinfo` | Get information about the shared object HANDLE refers to. |
| `dlmopen` | Like `dlopen`, but request object to be allocated in a new namespace. |
| `dlopen` | [dlopen(3)](http://man7.org/linux/man-pages/man3/dlopen.3.html) loads the given shared library. |
| `dlopen_preflight` | Determines if a dynamic library or bundle can be loaded. |
| `dlsym` | [dlsym(3)](http://man7.org/linux/man-pages/man3/dlsym.3.html) returns a pointer to the symbol with the given name in the shared library represented by the given handle. |
| `dlvsym` | Find the run-time address in the shared object HANDLE refers to of the symbol called NAME with VERSION. |
| `dngettext` | Similar to `dgettext` but select the plural form corresponding to the number N. |
| `drand48` | Return non-negative, double-precision floating-point value in [0.0,1.0). |
| `drand48_r` | Return non-negative, double-precision floating-point value in [0.0,1.0). |
| `drem` | Legacy BSD API; use the C99 `remainder( )` function instead. |
| `dup` | Duplicate FD, returning a new file descriptor on the same file. |
| `dup2` | Duplicate FD to FD2, closing FD2 and making it open on the same file. |
| `dup3` | Duplicate FD to FD2, closing FD2 and making it open on the same file while setting flags according to FLAGS. |
| `duplocale` | Return a duplicate of the set of locale in DATASET. |
| `eaccess` | An alias for `euidaccess`, used by some other systems. |
| `ecvt` | Convert VALUE to a string with NDIGIT digits and return a pointer to this. |
| `ecvt_r` | Reentrant version of the functions above which provide their own buffers. |
| `endgrent` | Close the group-file stream. |
| `endmntent` | Close a stream opened with `setmntent`. |
| `endpwent` | Close the user database stream. |
| `endspent` | Close database. |
| `endutxent` | Does nothing. |
| `envz_add` | Adds an entry for NAME with value VALUE to ENVZ & `ENVZ_LEN`. |
| `envz_entry` | Returns a pointer to the entry in ENVZ for NAME, or 0 if there is none. |
| `envz_get` | Returns a pointer to the value portion of the entry in ENVZ for NAME, or 0 if there is none. |
| `envz_merge` | Adds each entry in ENVZ2 to ENVZ & `ENVZ_LEN`, as if with `envz_add`. |
| `envz_remove` | Remove the entry for NAME from ENVZ & `ENVZ_LEN`, if any. |
| `envz_strip` | Remove null entries. |
| `epoll_create` | [epoll_create(2)](http://man7.org/linux/man-pages/man2/epoll_create.2.html) creates a new [epoll](http://man7.org/linux/man-pages/man7/epoll.7.html) file descriptor. |
| `epoll_create1` | [epoll_create1(2)](http://man7.org/linux/man-pages/man2/epoll_create1.2.html) creates a new [epoll](http://man7.org/linux/man-pages/man7/epoll.7.html) file descriptor with the given flags. |
| `epoll_ctl` | [epoll_ctl(2)](http://man7.org/linux/man-pages/man2/epoll_ctl.2.html) adds/modifies/removes file descriptors from the given epoll file descriptor. |
| `epoll_pwait` | Like `epoll_wait` but atomically applying the given signal mask. |
| `epoll_wait` | [epoll_wait(2)](http://man7.org/linux/man-pages/man2/epoll_wait.2.html) waits for an event on the given epoll file descriptor. |
| `err` | [err(3)](http://man7.org/linux/man-pages/man3/err.3.html) outputs the program name, the `printf`-like formatted message, and the result of `strerror` if... |
| `errx` | [errx(3)](http://man7.org/linux/man-pages/man3/errx.3.html) outputs the program name, and the `printf`-like formatted message. |
| `euidaccess` | Test for access to NAME using the effective UID and GID (as normal file operations use). |
| `eventfd` | [eventfd(2)](http://man7.org/linux/man-pages/man2/eventfd.2.html) creates a file descriptor for event notification. |
| `eventfd_read` | [eventfd_read(3)](http://man7.org/linux/man-pages/man2/eventfd.2.html) is a convenience wrapper to read an `eventfd_t` from an eventfd file descriptor. |
| `eventfd_write` | [eventfd_write(3)](http://man7.org/linux/man-pages/man2/eventfd.2.html) is a convenience wrapper to write an `eventfd_t` to an eventfd file descriptor. |
| `execl` | Execute PATH with all arguments after PATH until a NULL pointer and environment from `environ`. |
| `execle` | Execute PATH with all arguments after PATH until a NULL pointer, and the argument after that for environment. |
| `execlp` | Execute FILE, searching in the `PATH` environment variable if it contains no slashes, with all arguments after FILE until a NULL pointer and environment from `environ`. |
| `execv` | Execute PATH with arguments ARGV and environment from `environ`. |
| `execve` | Replace the current process, executing PATH with arguments ARGV and environment ENVP. |
| `execveat` | Execute program relative to a directory file descriptor. |
| `execvp` | Execute FILE, searching in the `PATH` environment variable if it contains no slashes, with arguments ARGV and environment from `environ`. |
| `execvpe` | Execute FILE, searching in the `PATH` environment variable if it contains no slashes, with arguments ARGV and environment from `environ`. |
| `explicit_bzero` | Set N bytes of S to 0. |
| `faccessat` | Test for access to FILE relative to the directory FD is open on. |
| `fallocate` | [fallocate(2)](http://man7.org/linux/man-pages/man2/fallocate.2.html) is a Linux-specific extension of `posix_fallocate`. |
| `fallocate64` | See `fallocate`. |
| `fanotify_init` | Create and initialize fanotify group. |
| `fanotify_mark` | Add, remove, or modify an fanotify mark on a filesystem object. |
| `fchdir` | Change the process's working directory to the one FD is open on. |
| `fchmodat` | Set file access permissions of FILE relative to the directory FD is open on. |
| `fchown` | Change the owner and group of the file that FD is open on. |
| `fchownat` | Change the owner and group of FILE relative to the directory FD is open on. |
| `fclose` | Close STREAM. |
| `fcloseall` | Close all streams. |
| `fcvt` | Convert VALUE to a string rounded to NDIGIT decimal digits. |
| `fdatasync` | Synchronize at least the data part of a file with the underlying media. |
| `fdopen` | Create a new stream that refers to an existing system file descriptor. |
| `fdopendir` | [fopendir(3)](http://man7.org/linux/man-pages/man3/opendir.3.html) opens a directory stream for the directory at `__dir_fd`. |
| `feclearexcept` | [feclearexcept(3)](http://man7.org/linux/man-pages/man3/feclearexcept.3.html) clears the given `exceptions` in hardware. |
| `fedisableexcept` | [fedisableexcept(3)](http://man7.org/linux/man-pages/man3/fedisableexcept.3.html) sets the given `exceptions` to not trap, if the hardware supports it. |
| `feenableexcept` | [feenableexcept(3)](http://man7.org/linux/man-pages/man3/feenableexcept.3.html) sets the given `exceptions` to trap, if the hardware supports it. |
| `fegetenv` | [fegetenv(3)](http://man7.org/linux/man-pages/man3/fegetenv.3.html) gets the current floating-point environment. |
| `fegetexcept` | [fegetexcept(3)](http://man7.org/linux/man-pages/man3/fegetexcept.3.html) returns the exceptions that currently trap. |
| `fegetexceptflag` | [fegetexceptflag(3)](http://man7.org/linux/man-pages/man3/fegetexceptflag.3.html) copies the state of the given `exceptions` from hardware into `*flag_ptr`. |
| `fegetmode` | Store the current floating-point control modes in the object pointed to by MODEP. |
| `fegetround` | [fegetround(3)](http://man7.org/linux/man-pages/man3/fegetround.3.html) returns the current rounding mode. |
| `feholdexcept` | [feholdexcept(3)](http://man7.org/linux/man-pages/man3/feholdexcept.3.html) gets the current floating-point environment, clears the status flags, and ignores floating point exceptions. |
| `feof` | Return the EOF indicator for STREAM. |
| `feraiseexcept` | [feraiseexcept(3)](http://man7.org/linux/man-pages/man3/feraiseexcept.3.html) raises the given `exceptions` in hardware. |
| `ferror` | Return the error indicator for STREAM. |
| `fesetenv` | [fesetenv(3)](http://man7.org/linux/man-pages/man3/fesetenv.3.html) sets the current floating-point environment. |
| `fesetexcept` | Set the supported exception flags represented by EXCEPTS, without causing enabled traps to be taken. |
| `fesetexceptflag` | [fesetexceptflag(3)](http://man7.org/linux/man-pages/man3/fesetexceptflag.3.html) copies the state of the given `exceptions` from `*flag_ptr` into hardware. |
| `fesetmode` | Establish the floating-point control modes represented by the object pointed to by MODEP. |
| `fesetround` | [fesetround(3)](http://man7.org/linux/man-pages/man3/fesetround.3.html) sets the current rounding mode. |
| `fetestexcept` | [fetestexcept(3)](http://man7.org/linux/man-pages/man3/fetestexcept.3.html) tests whether the given `exceptions` are set in hardware. |
| `fetestexceptflag` | Determine which of subset of the exceptions specified by EXCEPTS are set in *FLAGP. |
| `feupdateenv` | [feupdateenv(3)](http://man7.org/linux/man-pages/man3/feupdateenv.3.html) sets the current floating-point environment to `*env` but with currently-raised exceptions still raised. |
| `fexecve` | Execute the file FD refers to, overlaying the running program image. |
| `fflush` | Flush STREAM, or all streams if STREAM is NULL. |
| `fflush_unlocked` | Faster versions when locking is not required. |
| `fgetc` | Read a character from STREAM. |
| `fgetc_unlocked` | Faster version when locking is not necessary. |
| `fgetgrent` | Read a group entry from STREAM. |
| `fgetgrent_r` | Read a group entry from STREAM. |
| `fgetpos` | Get STREAM's position. |
| `fgetpwent` | Read a user database entry from STREAM. |
| `fgetpwent_r` | Read a user database entry from STREAM. |
| `fgets` | Get a newline-terminated string of finite length from STREAM. |
| `fgets_unlocked` | This function does the same as `fgets` but does not lock the stream. |
| `fgetspent` | Read next shadow entry from STREAM. |
| `fgetwc` | Read a character from STREAM. |
| `fgetwc_unlocked` | This is the wide character version of a GNU extension. |
| `fgetws` | Get a newline-terminated wide character string of finite length from STREAM. |
| `fgetws_unlocked` | This function does the same as `fgetws` but does not lock the stream. |
| `fgetxattr` | [fgetxattr(2)](http://man7.org/linux/man-pages/man2/fgetxattr.2.html) gets an extended attribute on the file referred to by the given file descriptor. |
| `fileno` | Return the system file descriptor for STREAM. |
| `fileno_unlocked` | Faster version when locking is not required. |
| `finite` | Legacy BSD API; use the C99 `isfinite( )` macro instead. |
| `flistxattr` | [flistxattr(2)](http://man7.org/linux/man-pages/man2/flistxattr.2.html) lists the extended attributes on the file referred to by the given file descriptor. |
| `flock_` | [flock(2)](http://man7.org/linux/man-pages/man2/flock.2.html) performs advisory file lock operations. |
| `flockfile` | Acquire ownership of STREAM. |
| `fmemopen` | Create a new stream that refers to a memory buffer. |
| `fmtmsg` | Print message with given CLASSIFICATION, LABEL, SEVERITY, TEXT, ACTION and TAG to console or standard error. |
| `fnmatch` | [fnmatch(3)](http://man7.org/linux/man-pages/man3/fnmatch.3.html) matches `__string` against the shell wildcard `__pattern`. |
| `fopen` | Open a file and create a new stream for it. |
| `fopencookie` | Create a new stream that refers to the given magic cookie, and uses the given functions for input and output. |
| `fork` | [fork(2)](http://man7.org/linux/man-pages/man2/fork.2.html) creates a new process. |
| `forkpty` | Create child process and establish the slave pseudo terminal as the child's controlling terminal. |
| `fpathconf` | Get file-specific configuration about descriptor FD. |
| `fprintf` | Write formatted output to STREAM. |
| `fputc` | Write a character to STREAM. |
| `fputc_unlocked` | Faster version when locking is not necessary. |
| `fputs` | Write a string to STREAM. |
| `fputs_unlocked` | This function does the same as `fputs` but does not lock the stream. |
| `fputwc` | Write a character to STREAM. |
| `fputwc_unlocked` | Faster version when locking is not necessary. |
| `fputws` | Write a string to STREAM. |
| `fputws_unlocked` | This function does the same as `fputws` but does not lock the stream. |
| `fread` | Read chunks of generic data from STREAM. |
| `fread_unlocked` | Faster versions when locking is not necessary. |
| `freelocale` | Free the data associated with a locale dataset previously returned by a call to `setlocale_r`. |
| `fremovexattr` | [fremovexattr(2)](http://man7.org/linux/man-pages/man2/fremovexattr.2.html) removes an extended attribute on the file referred to by the given file descriptor. |
| `freopen` | Open a file, replacing an existing stream with it. |
| `fscanf` | Read formatted input from STREAM. |
| `fsconfig` | Set parameters and trigger CMD action on the FD context. |
| `fseek` | Seek to a certain position on STREAM. |
| `fseeko` | Seek to a certain position on STREAM. |
| `fsetpos` | Set STREAM's position. |
| `fsetxattr` | [fsetxattr(2)](http://man7.org/linux/man-pages/man2/fsetxattr.2.html) sets an extended attribute on the file referred to by the given file descriptor. |
| `fsmount` | Create a mount representation for the FD created by fsopen using FLAGS with `ATTR_FLAGS` describing how the mount is to be performed. |
| `fsopen` | Open the filesystem referenced by `FS_NAME` so it can be configured for mouting. |
| `fspick` | Equivalent of fopen for an existing mount point. |
| `fstat` | Fills `buf` with the status of the open file `fd`. |
| `fstatvfs` | [fstatvfs(3)](http://man7.org/linux/man-pages/man3/fstatvfs.3.html) queries filesystem statistics for the given file descriptor. |
| `fstatvfs64` | Equivalent to `fstatvfs`. |
| `fstatx64_np` | The following deprecated routines are simillar to stat and friends except provide struct stat64 instead of struct stat |
| `fsync` | Make all changes done to FD actually appear on disk. |
| `ftell` | Return the current position of STREAM. |
| `ftello` | Return the current position of STREAM. |
| `ftime` | Fill in TIMEBUF with information about the current time. |
| `ftrylockfile` | Try to acquire ownership of STREAM but do not block if it is not possible. |
| `funlockfile` | Relinquish the ownership granted for STREAM. |
| `futimens` | [futimens(2)](https://man7.org/linux/man-pages/man2/utimensat.2.html) sets the given file descriptor's timestamp. |
| `futimes` | Same as `utimes`, but takes an open file descriptor instead of a name. |
| `futimesat` | Change the access time of FILE relative to FD to TVP[0] and the modification time of FILE to TVP[1]. |
| `fwide` | Select orientation for stream. |
| `fwprintf` | Write formatted output to STREAM. |
| `fwrite` | Write chunks of generic data to STREAM. |
| `fwscanf` | Read formatted input from STREAM. |
| `gamma` | Legacy BSD API; use the C99 `tgamma( )` function instead. |
| `gcvt` | If possible convert VALUE to a string with NDIGIT significant digits. |
| `get_avphys_pages` | Return number of available physical pages of memory in the system. |
| `get_current_dir_name` | Return a malloc'd string containing the current directory name. |
| `get_nprocs` | Return number of available processors. |
| `get_nprocs_conf` | Return number of configured processors. |
| `get_phys_pages` | Return number of physical pages of memory in the system. |
| `getauxval` | [getauxval(3)](http://man7.org/linux/man-pages/man3/getauxval.3.html) returns values from the ELF auxiliary vector passed by the kernel. |
| `getc_unlocked` | These are defined in POSIX.1:1996. |
| `getchar` | Read a character from stdin. |
| `getcontext` | Get user context and store it in variable pointed to by UCP. |
| `getcwd` | Get the pathname of the current working directory, and put it in SIZE bytes of BUF. |
| `getdomainname` | Get and set the NIS (aka YP) domain name, if any. |
| `getdtablesize` | Return the maximum number of file descriptors the current process could possibly have. |
| `getegid` | Get the effective group ID of the calling process. |
| `getentropy` | Write LENGTH bytes of randomness starting at BUFFER. |
| `getenv` | Return the value of envariable NAME, or NULL if it doesn't exist. |
| `geteuid` | Get the effective user ID of the calling process. |
| `getgid` | Get the real group ID of the calling process. |
| `getgrent` | Read an entry from the group-file stream, opening it if necessary. |
| `getgrgid` | Search for an entry with a matching group ID. |
| `getgrgid_r` | Search for an entry with a matching group ID. |
| `getgrnam` | Search for an entry with a matching group name. |
| `getgrnam_r` | Search for an entry with a matching group name. |
| `getgrouplist` | Store at most *NGROUPS members of the group set for USER into GROUPS. |
| `getgroups` | If SIZE is zero, return the number of supplementary groups the calling process is in. |
| `gethostid` | Return identifier for the current host. |
| `gethostname` | Put the name of the current host in no more than LEN bytes of NAME. |
| `getitimer` | Set *VALUE to the current setting of timer WHICH. |
| `getline` | Like `getdelim`, but reads up to a newline. |
| `getloadavg` | Put the 1 minute, 5 minute and 15 minute load averages into the first NELEM elements of LOADAVG. |
| `getlogin` | Return the login name of the user. |
| `getlogin_r` | Return at most `NAME_LEN` characters of the login name of the user in NAME. |
| `getmntent` | Read one mount table entry from STREAM. |
| `getmntent_r` | Reentrant version of the above function. |
| `getopt_long` | [getopt_long(3)](http://man7.org/linux/man-pages/man3/getopt.3.html) parses command-line options. |
| `getopt_long_only` | [getopt_long_only(3)](http://man7.org/linux/man-pages/man3/getopt.3.html) parses command-line options. |
| `getpagesize` | [getpagesize(2)](https://man7.org/linux/man-pages/man2/getpagesize.2.html) returns the system's page size. |
| `getpass` | Prompt with PROMPT and read a string from the terminal without echoing. |
| `getpgrp` | Get the process group ID of the calling process. |
| `getpid` | [getpid(2)](http://man7.org/linux/man-pages/man2/getpid.2.html) returns the caller's process ID. |
| `getppid` | Get the process ID of the calling process's parent. |
| `getpriority` | Return the highest priority of any process specified by WHICH and WHO (see above); if WHO is zero, the current process, process group, or user (as specified by WHO) is used. |
| `getprogname` | BSD compatibility. |
| `getpt` | Open a master pseudo terminal and return its file descriptor. |
| `getpw` | Write a traditional /etc/passwd line, based on the user database entry for the given UID, to BUFFER; space for BUFFER must be allocated by the caller. |
| `getpwent` | Read an entry from the user database stream, opening it if necessary. |
| `getpwent_r` | This function is not part of POSIX and therefore no official cancellation point. |
| `getpwnam` | Retrieve the user database entry for the given username. |
| `getpwuid` | Retrieve the user database entry for the given user ID. |
| `getrandom` | Write LENGTH bytes of randomness starting at BUFFER. |
| `getresgid` | Fetch the real group ID, effective group ID, and saved-set group ID, of the calling process. |
| `getresuid` | Fetch the real user ID, effective user ID, and saved-set user ID, of the calling process. |
| `getrusage` | Return resource usage information on process indicated by WHO and put it in *USAGE. |
| `getsid` | Return the session ID of the given process. |
| `getspent` | Get next entry from database, perhaps after opening the file. |
| `getspent_r` | Reentrant versions of some of the functions above. |
| `getspnam` | Get shadow entry matching NAME. |
| `getsubopt` | Parse comma separated suboption from *OPTIONP and match against strings in TOKENS. |
| `gettext` | Look up MSGID in the current default message catalog for the current `LC_MESSAGES` locale. |
| `gettid` | [gettid(2)](http://man7.org/linux/man-pages/man2/gettid.2.html) returns the caller's thread ID. |
| `getuid` | Get the real user ID of the calling process. |
| `getumask` | Get the current `umask` value without changing it. |
| `getusershell` | Successive calls return the shells listed in `/etc/shells`. |
| `getutmp` | Copy the information in UTMPX to UTMP. |
| `getutmpx` | Copy the information in UTMP to UTMPX. |
| `getutxent` | Does nothing and returns null. |
| `getutxid` | Does nothing and returns null. |
| `getutxline` | Does nothing and returns null. |
| `getw` | Get a word (int) from STREAM. |
| `getwc_unlocked` | These are defined to be equivalent to the `char` functions defined in POSIX.1:1996. |
| `getwchar` | Read a character from stdin. |
| `getwd` | Put the absolute pathname of the current working directory in BUF. |
| `getxattr` | [getxattr(2)](http://man7.org/linux/man-pages/man2/getxattr.2.html) gets an extended attribute on the file referred to by the given path. |
| `glob_pattern_p` | Return nonzero if PATTERN contains any metacharacters. |
| `globfree` | Free storage allocated in PGLOB by a previous `glob` call. |
| `gnu_get_libc_release` | Return string describing release status of currently running GNU libc. |
| `gnu_get_libc_version` | Return string describing version of currently running GNU libc. |
| `grantpt` | Chown the slave to the calling user. |
| `group_member` | Return nonzero iff the calling process is in group GID. |
| `gtty` | Fill in *PARAMS with terminal parameters associated with FD. |
| `hasmntopt` | Search MNT->`mnt_opts` for an option matching OPT. |
| `hcreate` | Create a new hashing table which will at most contain NEL elements. |
| `hdestroy` | Destroy current internal hashing table. |
| `hsearch` | Search for entry matching ITEM.key in internal hash table. |
| `hsearch_r` | Reentrant versions which can handle multiple hashing tables at the same time. |
| `iconv` | Convert at most *INBYTESLEFT bytes from *INBUF according to the code conversion algorithm specified by CD and place up to OUTBYTESLEFT bytes in buffer at *OUTBUF. |
| `iconv_close` | Free resources allocated for descriptor CD for code conversion. |
| `iconv_open` | Allocate descriptor for code conversion from codeset FROMCODE to codeset TOCODE. |
| `initgroups` | Initialize the group set for the current user by reading the group database and using all groups of which USER is a member. |
| `initstate` | Initialize the random number generator to use state buffer STATEBUF, of length STATELEN, and seed it with SEED. |
| `inotify_add_watch` | Add watch of object NAME to inotify instance FD. |
| `inotify_init` | Create and initialize inotify instance. |
| `inotify_init1` | Create and initialize inotify instance. |
| `inotify_rm_watch` | Remove the watch specified by WD from the inotify instance FD. |
| `insque` | [insque(3)](http://man7.org/linux/man-pages/man3/insque.3.html) inserts an item in a queue (an intrusive doubly-linked list). |
| `isalnum` | The following names are all functions: int isCHARACTERISTIC(int c); which return nonzero iff C has CHARACTERISTIC. |
| `isalnum_l` | The following names are all functions: int isCHARACTERISTIC(int c, `locale_t` *locale); which return nonzero iff C has CHARACTERISTIC. |
| `isascii` | Return nonzero iff C is in the ASCII set (i.e., is no more than 7 bits wide). |
| `isatty` | Return 1 if FD is a valid descriptor associated with a terminal, zero if not. |
| `isctype` | Test C for a set of character classes according to MASK. |
| `iswalnum_l` | Test for any wide character for which `iswalpha` or `iswdigit` is true. |
| `iswalpha_l` | Test for any wide character for which `iswupper` or 'iswlower' is true, or any wide character that is one of a locale-specific set of wide-characters for which none of `iswcntrl`, `iswdigit`... |
| `iswblank_l` | Test for any wide character that corresponds to a standard blank wide character or a locale-specific set of wide characters for which `iswalnum` is false. |
| `iswcntrl_l` | Test for any control wide character. |
| `iswctype_l` | Determine whether the wide-character WC has the property described by DESC. |
| `iswdigit_l` | Test for any wide character that corresponds to a decimal-digit character. |
| `iswgraph_l` | Test for any wide character for which `iswprint` is true and `iswspace` is false. |
| `iswlower_l` | Test for any wide character that corresponds to a lowercase letter or is one of a locale-specific set of wide characters for which none of `iswcntrl`, `iswdigit`, `iswpunct`, or `iswspace` is true. |
| `iswprint_l` | Test for any printing wide character. |
| `iswpunct_l` | Test for any printing wide character that is one of a locale-specific et of wide characters for which neither `iswspace` nor `iswalnum` is true. |
| `iswspace_l` | Test for any wide character that corresponds to a locale-specific set of wide characters for which none of `iswalnum`, `iswgraph`, or `iswpunct` is true. |
| `iswupper_l` | Test for any wide character that corresponds to an uppercase letter or is one of a locale-specific set of wide character for which none of `iswcntrl`, `iswdigit`, `iswpunct`, or `iswspace` is true. |
| `iswxdigit_l` | Test for any wide character that corresponds to a hexadecimal-digit character equivalent to that performed be the functions described in the previous subclause. |
| `kevent64` | Registers the `nchanges` events of `changelist` and waits for up to `nevents` of them into `eventlist`, for at most `timeout`; returns how many were stored, or -1 and sets `errno`. |
| `killpg` | Send SIG to all processes in process group PGRP. |
| `klogctl` | [klogctl(2)](http://man7.org/linux/man-pages/man2/syslog.2.html) operates on the kernel log. |
| `l64a` | Convert N to base 64 using the digits "./0-9A-Za-z", least-significant digit first. |
| `lchmod` | Set file access permissions for FILE to MODE. |
| `lchown` | Change owner and group of FILE, if it is a symbolic link the ownership of the symbolic link is changed. |
| `lckpwdf` | Request exclusive access to /etc/passwd and /etc/shadow. |
| `lfind` | [lfind(3)](http://man7.org/linux/man-pages/man3/lfind.3.html) brute-force searches the unsorted array `__array` (of `__count` items each of size `__size`) for `__key`, using `__comparator`. |
| `lgammaf` | lgammaf, lgamma, and lgammal are not thread-safe. |
| `lgetxattr` | [lgetxattr(2)](http://man7.org/linux/man-pages/man2/lgetxattr.2.html) gets an extended attribute on the file referred to by the given path, which is the link itself rather than its target in the case... |
| `link` | Make a link to FROM named TO. |
| `linkat` | Like link but relative paths in TO and FROM are interpreted relative to FROMFD and TOFD respectively. |
| `lio_listio` | Initiate list of I/O requests. |
| `listxattr` | [listxattr(2)](http://man7.org/linux/man-pages/man2/listxattr.2.html) lists the extended attributes on the file referred to by the given path. |
| `llistxattr` | [llistxattr(2)](http://man7.org/linux/man-pages/man2/llistxattr.2.html) lists the extended attributes on the file referred to by the given path, which is the link itself rather than its target in the... |
| `localeconv` | Return the numeric/monetary information for the current locale. |
| `longjmp` | Equivalent to `siglongjmp`. |
| `lrand48` | Return non-negative, long integer in [0,2^31). |
| `lrand48_r` | Return non-negative, long integer in [0,2^31). |
| `lremovexattr` | [lremovexattr(2)](http://man7.org/linux/man-pages/man2/lremovexattr.2.html) removes an extended attribute on the file referred to by the given path, which is the link itself rather than its target in... |
| `lsearch` | [lsearch(3)](http://man7.org/linux/man-pages/man3/lsearch.3.html) brute-force searches the unsorted array `__array` (of `__count` items each of size `__size`) for `__key`, using `__comparator`. |
| `lsetxattr` | [lsetxattr(2)](http://man7.org/linux/man-pages/man2/lsetxattr.2.html) sets an extended attribute on the file referred to by the given path, which is the link itself rather than its target in the case... |
| `lstat` | Fills `buf` with the status of the file at `path`; when `path` is a symbolic link, describes the link itself. |
| `lutimes` | Same as `utimes`, but does not follow symbolic links. |
| `mach_continuous_approximate_time` | like `mach_approximate_time`, but advances during sleep |
| `mach_continuous_time` | like `mach_absolute_time`, but advances during sleep |
| `madvise` | [madvise(2)](http://man7.org/linux/man-pages/man2/madvise.2.html) gives the kernel advice about future usage patterns. |
| `makecontext` | Manipulate user context UCP to continue with calling functions FUNC and the ARGC-1 parameters following ARGC when the context is used the next time in `setcontext` or `swapcontext`. |
| `mallinfo2_` | Returns a copy of the updated current mallinfo. |
| `mallinfo_` | Returns a copy of the updated current mallinfo. |
| `malloc_default_zone` | ******* Creation and destruction *********** |
| `malloc_destroy_zone` | Creates a new zone with default behavior and registers it |
| `malloc_get_zone_name` | Sets the name of a zone |
| `malloc_good_size` | Returns size of given ptr, including any padding inserted by the allocator |
| `malloc_info` | Output information about state of allocator to stream FP. |
| `malloc_make_nonpurgeable` | Make an allocation from the purgeable zone purgeable if possible. |
| `malloc_make_purgeable` | Returns a pointer to the default `purgeable_zone`. |
| `malloc_size` | Returns the zone for a pointer, or NULL if not in any zone. |
| `malloc_stats` | Prints brief summary statistics on stderr. |
| `malloc_trim` | Release all but `__pad` bytes of freed top-most memory back to the system. |
| `malloc_usable_size` | Report the number of usable allocated bytes associated with allocated chunk `__ptr`. |
| `malloc_zone_batch_free` | Allocates num blocks of the same size; Returns the number truly allocated (may be 0) |
| `malloc_zone_check` | print to stdout if this pointer is in the malloc heap, free status, and size |
| `malloc_zone_disable_discharge_checking` | Increment the discharge checking enabled counter for a zone. |
| `malloc_zone_discharge` | Decrement the discharge checking enabled counter for a zone. |
| `malloc_zone_free` | Allocates a new pointer of size size; zone must be non-NULL; Pointer is guaranteed to be page-aligned and block is cleared |
| `malloc_zone_from_ptr` | Enlarges block if necessary; zone must be non-NULL |
| `malloc_zone_log` | Fills statistics for zone; if !zone, sums up all zones |
| `malloc_zone_malloc` | ******* Block creation and manipulation *********** |
| `malloc_zone_malloc_with_options` | Returns a pointer to the newly allocated block of memory, or NULL if the allocation failed. |
| `malloc_zone_memalign` | Returns number of bytes greater than or equal to size that can be allocated without padding |
| `malloc_zone_print` | Checks zone is well formed; if !zone, checks all zones |
| `malloc_zone_print_ptr_info` | ******* Debug helpers *********** |
| `malloc_zone_realloc` | Frees pointer in zone; zone must be non-NULL |
| `malloc_zone_unregister` | Registers a custom malloc zone; Should typically be called after a `malloc_zone_t` has been filled in with custom methods by a client. |
| `malloc_zone_valloc` | Allocates a new pointer of size `num_items` * size; block is cleared; zone must be non-NULL |
| `mallopt` | General SVID/XPG interface to tunable parameters. |
| `mblen` | Return the length of the multibyte character in S, which is no longer than N. |
| `mbrtoc16` | [mbrtoc16(3)](http://man7.org/linux/man-pages/man3/mbrtoc16.3.html) converts the next UTF-8 sequence to a UTF-16 code point. |
| `mbrtoc32` | [mbrtoc32(3)](http://man7.org/linux/man-pages/man3/mbrtoc32.3.html) converts the next UTF-8 sequence to a UTF-32 code point. |
| `mbrtoc8` | Write `char8_t` representation of multibyte character pointed to by S to PC8. |
| `mbrtowc` | Write wide character representation of multibyte character pointed to by S to PWC. |
| `mbsinit` | Determine whether PS points to an object representing the initial state. |
| `mbsnrtowcs` | Write wide character representation of at most NMC bytes of the multibyte character string SRC to DST. |
| `mbsrtowcs` | Write wide character representation of multibyte character string SRC to DST. |
| `mbstowcs` | Convert a multibyte string to a wide char string. |
| `mbtowc` | Return the length of the given multibyte character, putting its `wchar_t` representation in *PWC. |
| `memalign` | Allocate SIZE bytes allocated to ALIGNMENT bytes. |
| `memfrob` | Frobnicate N bytes of S. |
| `memmem` | Find the first occurrence of NEEDLE in HAYSTACK. |
| `mincore` | [mincore(2)](http://man7.org/linux/man-pages/man2/mincore.2.html) tests whether pages are resident in memory. |
| `mkdir` | Create a new directory named PATH, with permission bits MODE. |
| `mkdirat` | Like mkdir, create a new directory with permission bits MODE. |
| `mkdtemp` | Create a unique temporary directory from TEMPLATE. |
| `mkfifo` | Create a new FIFO named PATH, with permission bits MODE. |
| `mkfifoat` | Like mkfifo, create a new FIFO with permission bits MODE. |
| `mknodat` | Like mknod, create a new device file with permission bits MODE and device number DEV. |
| `mkstemp_dprotected_np` | Non-portable mkstemp that uses `open_dprotected_np` |
| `mktemp` | Generate a unique temporary file name from TEMPLATE. |
| `mlock` | [mlock(2)](http://man7.org/linux/man-pages/man2/mlock.2.html) locks pages (preventing swapping). |
| `mlockall` | [mlockall(2)](http://man7.org/linux/man-pages/man2/mlockall.2.html) locks pages (preventing swapping). |
| `mmap` | `[MC3]` |
| `mmap64` | `mmap64()` is a variant of `mmap` that takes a 64-bit offset even on LP32. |
| `mount` | [mount(2)](http://man7.org/linux/man-pages/man2/mount.2.html) mounts the filesystem `source` at the mount point `target`. |
| `mount_setattr` | Change the mount properties of the mount or an entire mount tree. |
| `move_mount` | Add the mounted `FROM_DFD` referenced by `FROM_PATHNAME` filesystem returned by fsmount in the hierarchy in the place `TO_DFD` reference by `TO_PATHNAME` using FLAGS. |
| `mprotect` | [mprotect(2)](http://man7.org/linux/man-pages/man2/mprotect.2.html) sets the protection on a memory region. |
| `mrand48` | Return signed, long integers in [-2^31,2^31). |
| `mrand48_r` | Return signed, long integers in [-2^31,2^31). |
| `mremap` | [mremap(2)](http://man7.org/linux/man-pages/man2/mremap.2.html) expands or shrinks an existing memory mapping. |
| `msgget` | Get messages queue. |
| `msgrcv` | Receive message from message queue. |
| `msgsnd` | Send message to message queue. |
| `msync` | [msync(2)](http://man7.org/linux/man-pages/man2/msync.2.html) flushes changes to a memory-mapped file to disk. |
| `mtx_destroy` | Destroy the mutex object pointed by `__MUTEX`. |
| `mtx_init` | Creates a new mutex object with type `__TYPE`. |
| `mtx_lock` | Block the current thread until the mutex pointed to by `__MUTEX` is unlocked. |
| `mtx_trylock` | Try to lock the mutex pointed by `__MUTEX` without blocking. |
| `mtx_unlock` | Unlock the mutex pointed by `__MUTEX`. |
| `munlock` | [munlock(2)](http://man7.org/linux/man-pages/man2/munlock.2.html) unlocks pages (allowing swapping). |
| `munlockall` | [munlockall(2)](http://man7.org/linux/man-pages/man2/munlockall.2.html) unlocks pages (allowing swapping). |
| `munmap` | [munmap(2)](http://man7.org/linux/man-pages/man2/munmap.2.html) deletes a memory mapping for the given range. |
| `newlocale` | Return a reference to a data structure representing a set of locale datasets. |
| `ngettext` | Similar to `gettext` but select the plural form corresponding to the number N. |
| `nice` | Add INC to priority of the current process. |
| `nl_langinfo` | Return the current locale's value for ITEM. |
| `nl_langinfo_l` | Just like `nl_langinfo` but get the information from the locale object L. |
| `obstack_printf` | Write formatted output to an obstack. |
| `on_exit` | Register a function to be called with the status given to `exit` and the given argument. |
| `open` | [open(2)](http://man7.org/linux/man-pages/man2/open.2.html) opens (and possibly creates) a file. |
| `open64` | See `open`. |
| `open_memstream` | Open a stream that writes into a malloc'd buffer that is expanded as necessary. *BUFLOC and *SIZELOC are updated with the buffer's location and the number of characters written on fflush or fclose. |
| `open_tree` | Open the mount point FILENAME in directory DFD using FLAGS. |
| `open_wmemstream` | Like `OPEN_MEMSTREAM`, but the stream is wide oriented and produces a wide character string. |
| `openat` | [openat(2)](http://man7.org/linux/man-pages/man2/openat.2.html) opens (and possibly creates) a file. |
| `openat64` | See `openat`. |
| `opendir` | [opendir(3)](http://man7.org/linux/man-pages/man3/opendir.3.html) opens a directory stream for the directory at `__path`. |
| `openlog` | [openlog(3)](http://man7.org/linux/man-pages/man3/openlog.3.html) sets the log tag to `__prefix`, which can be NULL to return to the default of `getprogname`. |
| `openpty` | Create pseudo tty master slave pair with NAME and set terminal attributes according to TERMP and WINP and return handles for both ends in AMASTER and ASLAVE. |
| `os_unfair_lock_assert_not_owner` | Asserts that the calling thread is not the current owner of the specified unfair lock. |
| `os_unfair_lock_assert_owner` | Asserts that the calling thread is the current owner of the specified unfair lock. |
| `os_unfair_lock_lock` | Locks an `os_unfair_lock`. |
| `os_unfair_lock_lock_with_flags` | Locks an `os_unfair_lock`. |
| `os_unfair_lock_trylock` | Locks an `os_unfair_lock` if it is not already locked. |
| `os_unfair_lock_unlock` | Unlocks an `os_unfair_lock`. |
| `OSAtomicAdd32` | Atomically adds two 32-bit values. |
| `OSAtomicAdd32Barrier` | Atomically adds two 32-bit values. |
| `OSAtomicAdd64` | Atomically adds two 64-bit values. |
| `OSAtomicAdd64Barrier` | Atomically adds two 64-bit values with a barrier. |
| `OSAtomicAnd32` | Atomic bitwise AND of two 32-bit values. |
| `OSAtomicAnd32Barrier` | Atomic bitwise AND of two 32-bit values with barrier. |
| `OSAtomicAnd32Orig` | Atomic bitwise AND of two 32-bit values returning original. |
| `OSAtomicAnd32OrigBarrier` | Atomic bitwise AND of two 32-bit values returning original with barrier. |
| `OSAtomicCompareAndSwap32` | Compare and swap for 32-bit values. |
| `OSAtomicCompareAndSwap32Barrier` | Compare and swap for 32-bit values with barrier. |
| `OSAtomicCompareAndSwap64` | Compare and swap for ``uint64_t`` values. |
| `OSAtomicCompareAndSwap64Barrier` | Compare and swap for ``uint64_t`` values. |
| `OSAtomicCompareAndSwapInt` | Compare and swap for `int` values. |
| `OSAtomicCompareAndSwapIntBarrier` | Compare and swap for `int` values. |
| `OSAtomicCompareAndSwapLong` | Compare and swap for `long` values. |
| `OSAtomicCompareAndSwapLongBarrier` | Compare and swap for `long` values. |
| `OSAtomicCompareAndSwapPtr` | Compare and swap pointers. |
| `OSAtomicCompareAndSwapPtrBarrier` | Compare and swap pointers with barrier. |
| `OSAtomicDecrement32` | Atomically decrements a 32-bit value. |
| `OSAtomicDecrement32Barrier` | Atomically decrements a 32-bit value with a barrier. |
| `OSAtomicDecrement64` | Atomically decrements a 64-bit value. |
| `OSAtomicDecrement64Barrier` | Atomically decrements a 64-bit value with a barrier. |
| `OSAtomicDequeue` | Dequeue an element from a list. |
| `OSAtomicEnqueue` | Enqueue an element onto a list. |
| `OSAtomicFifoDequeue` | Dequeue an element from a list. |
| `OSAtomicFifoEnqueue` | Enqueue an element onto a list. |
| `OSAtomicIncrement32` | Atomically increments a 32-bit value. |
| `OSAtomicIncrement32Barrier` | Atomically increments a 32-bit value with a barrier. |
| `OSAtomicIncrement64` | Atomically increments a 64-bit value. |
| `OSAtomicIncrement64Barrier` | Atomically increments a 64-bit value with a barrier. |
| `OSAtomicOr32` | Atomic bitwise OR of two 32-bit values. |
| `OSAtomicOr32Barrier` | Atomic bitwise OR of two 32-bit values with barrier. |
| `OSAtomicOr32Orig` | Atomic bitwise OR of two 32-bit values returning original. |
| `OSAtomicOr32OrigBarrier` | Atomic bitwise OR of two 32-bit values returning original with barrier. |
| `OSAtomicTestAndClear` | Atomic test and clear |
| `OSAtomicTestAndClearBarrier` | Atomic test and clear |
| `OSAtomicTestAndSet` | Test and set. |
| `OSAtomicTestAndSetBarrier` | Atomic test and set with barrier |
| `OSAtomicXor32` | Atomic bitwise XOR of two 32-bit values. |
| `OSAtomicXor32Barrier` | Atomic bitwise XOR of two 32-bit values with barrier. |
| `OSAtomicXor32Orig` | Atomic bitwise XOR of two 32-bit values returning original. |
| `OSAtomicXor32OrigBarrier` | Atomic bitwise XOR of two 32-bit values returning original with barrier. |
| `OSMemoryBarrier` | Memory barrier. |
| `OSSpinLockLock` | Locks a spinlock |
| `OSSpinLockTry` | Locks a spinlock if it would not block |
| `OSSpinLockUnlock` | Unlocks a spinlock |
| `panic_init` | Standard prototypes |
| `panic_with_data` | Used to panic the kernel from user space and add additional data to the paniclog. |
| `parse_printf_format` | Parse FMT, and fill in N elements of ARGTYPES with the types needed for the conversions FMT specifies. |
| `pathconf` | Get file-specific configuration information about PATH. |
| `pclose` | Close a stream opened by popen and return the status of its child. |
| `perror` | Print a message describing the meaning of the value of errno. |
| `personality` | [personality(2)](http://man7.org/linux/man-pages/man2/personality.2.html) sets the calling process' personality. |
| `pidfd_getfd` | Duplicates an existing file descriptor TARGETFD in the process referred by the PIDFD file descriptor PIDFD. |
| `pidfd_open` | Returns a file descriptor that refers to the process PID. |
| `pidfd_send_signal` | Sends the signal SIG to the target process referred by the PIDFD. |
| `pipe` | Creates a pipe: `fds[0]` is its read end and `fds[1]` its write end. |
| `pipe2` | Same as pipe but apply flags passed in FLAGS to the new file descriptors. |
| `poll` | [poll(3)](http://man7.org/linux/man-pages/man3/poll.3.html) waits on a set of file descriptors. |
| `popen` | Create a new stream connected to a pipe running the given command. |
| `posix_fadvise` | [posix_fadvise(2)](http://man7.org/linux/man-pages/man2/posix_fadvise.2.html) declares an expected access pattern for file data. |
| `posix_fadvise64` | See `posix_fadvise`. |
| `posix_fallocate` | [posix_fallocate(2)](http://man7.org/linux/man-pages/man2/posix_fallocate.2.html) allocates file space. |
| `posix_fallocate64` | See `posix_fallocate`. |
| `posix_madvise` | This is the POSIX name for this function. |
| `posix_memalign` | Allocate memory of SIZE bytes with an alignment of ALIGNMENT. |
| `posix_openpt` | Return a master pseudo-terminal handle. |
| `posix_spawn` | Spawn a new process executing PATH with the attributes describes in *ATTRP. |
| `posix_spawn_file_actions_addchdir_np` | Add an action changing the directory to PATH during spawn. |
| `posix_spawn_file_actions_addclose` | Add an action to FILE-ACTIONS which tells the implementation to call `close` for the given file descriptor during the `spawn` call. |
| `posix_spawn_file_actions_addclosefrom_np` | Add an action to close all file descriptor greater than or equal to FROM during spawn. |
| `posix_spawn_file_actions_adddup2` | Add an action to FILE-ACTIONS which tells the implementation to call `dup2` for the given file descriptors during the `spawn` call. |
| `posix_spawn_file_actions_addfchdir_np` | Add an action changing the directory to FD during spawn. |
| `posix_spawn_file_actions_addopen` | Add an action to FILE-ACTIONS which tells the implementation to call `open` for the given file during the `spawn` call. |
| `posix_spawn_file_actions_addtcsetpgrp_np` | Add an action to set the process group of the forground process group associated with the terminal TCFD. |
| `posix_spawn_file_actions_destroy` | Free resources associated with FILE-ACTIONS. |
| `posix_spawn_file_actions_init` | Initialize data structure for file attribute for `spawn` call. |
| `posix_spawnattr_destroy` | Free resources associated with ATTR. |
| `posix_spawnattr_getflags` | Get flag word from the attribute structure. |
| `posix_spawnattr_getpgroup` | Get process group ID from the attribute structure. |
| `posix_spawnattr_getschedparam` | Get scheduling parameters from the attribute structure. |
| `posix_spawnattr_getschedpolicy` | Get scheduling policy from the attribute structure. |
| `posix_spawnattr_getsigdefault` | Store signal mask for signals with default handling from ATTR in SIGDEFAULT. |
| `posix_spawnattr_getsigmask` | Store signal mask for the new process from ATTR in SIGMASK. |
| `posix_spawnattr_init` | Initialize data structure with attributes for `spawn` to default values. |
| `posix_spawnattr_set_csm_np` | Set CPU Security Mitigation on the spawned process This attribute affects all threads and is inherited on fork and exec |
| `posix_spawnattr_setflags` | Store flags in the attribute structure. |
| `posix_spawnattr_setpgroup` | Store process group ID in the attribute structure. |
| `posix_spawnattr_setschedparam` | Store scheduling parameters in the attribute structure. |
| `posix_spawnattr_setschedpolicy` | Store scheduling policy in the attribute structure. |
| `posix_spawnattr_setsigdefault` | Set signal mask for signals with default handling in ATTR to SIGDEFAULT. |
| `posix_spawnattr_setsigmask` | Set signal mask for the new process in ATTR to SIGMASK. |
| `posix_spawnp` | Similar to `posix_spawn` but search for FILE in the PATH. |
| `ppoll` | [ppoll(3)](http://man7.org/linux/man-pages/man3/ppoll.3.html) waits on a set of file descriptors or a signal. |
| `prctl` | [prctl(2)](http://man7.org/linux/man-pages/man2/prctl.2.html) performs a variety of operations based on the `PR_` constant passed as the first argument. |
| `pread` | Read NBYTES into BUF from FD at the given position OFFSET without changing the file pointer. |
| `pread64` | Read NBYTES into BUF from FD at the given position OFFSET without changing the file pointer. |
| `preadv` | Read data from file descriptor FD at the given position OFFSET without change the file pointer, and put the result in the buffers described by IOVEC, which is a vector of COUNT 'struct iovec's. |
| `preadv2` | Same as preadv but with an additional flag argumenti defined at uio.h. |
| `preadv64` | Read data from file descriptor FD at the given position OFFSET without change the file pointer, and put the result in the buffers described by IOVEC, which is a vector of COUNT 'struct iovec's. |
| `preadv64v2` | Same as preadv but with an additional flag argumenti defined at uio.h. |
| `printf` | Write formatted output to stdout. |
| `printf_size` | Print floating point value using using abbreviations for the orders of magnitude used for numbers ('k' for kilo, 'm' for mega etc). |
| `printf_size_info` | This is the appropriate argument information function for `printf_size`. |
| `proc_listpidspath` | A function which will search through the current processes looking for open file references which match a specified path or volume. |
| `proc_pid_rusage` | Return resource usage information for the given pid, which can be a live process or a zombie. |
| `proc_set_csm` | CPU Security Mitigation APIs |
| `proc_set_no_smt` | `NO_SMT` means that on an SMT CPU, this thread must be scheduled alone, with the paired CPU idle. |
| `proc_setthread_csm` | Set CPU security mitigation on the current thread |
| `proc_setthread_no_smt` | Set `NO_SMT` on the current thread |
| `profil` | Enable statistical profiling, writing samples of the PC into at most SIZE bytes of `SAMPLE_BUFFER`; every processor clock tick while profiling is enabled, the system examines the user PC and... |
| `psiginfo` | Print a message describing the meaning of the given signal information. |
| `psignal` | Print a message describing the meaning of the given signal number. |
| `pthread_atfork` | Install handlers to be called when a new process is created with FORK. |
| `pthread_attr_destroy` | Destroy thread attribute *ATTR. |
| `pthread_attr_getaffinity_np` | Get bit set in CPUSET representing the processors threads created with ATTR can run on. |
| `pthread_attr_getdetachstate` | Get detach state attribute. |
| `pthread_attr_getguardsize` | Get the size of the guard area created for stack overflow protection. |
| `pthread_attr_getinheritsched` | Return in *INHERIT the scheduling inheritance mode of *ATTR. |
| `pthread_attr_getschedparam` | Return in *PARAM the scheduling parameters of *ATTR. |
| `pthread_attr_getschedpolicy` | Return in *POLICY the scheduling policy of *ATTR. |
| `pthread_attr_getscope` | Return in *SCOPE the scheduling contention scope of *ATTR. |
| `pthread_attr_getsigmask_np` | Store the signal mask of *ATTR in *SIGMASK. |
| `pthread_attr_getstack` | Return the previously set address for the stack. |
| `pthread_attr_getstackaddr` | Return the previously set address for the stack. |
| `pthread_attr_getstacksize` | Return the currently used minimal stack size. |
| `pthread_attr_init` | Initialize thread attribute *ATTR with default attributes (detachstate is `PTHREAD_JOINABLE`, scheduling policy is `SCHED_OTHER`, no user-provided stack). |
| `pthread_attr_setaffinity_np` | Thread created with attribute ATTR will be limited to run only on the processors represented in CPUSET. |
| `pthread_attr_setdetachstate` | Set detach state attribute. |
| `pthread_attr_setguardsize` | Set the size of the guard area created for stack overflow protection. |
| `pthread_attr_setinheritsched` | Set scheduling inheritance mode in *ATTR according to INHERIT. |
| `pthread_attr_setschedparam` | Set scheduling parameters (priority, etc) in *ATTR according to PARAM. |
| `pthread_attr_setschedpolicy` | Set scheduling policy in *ATTR according to POLICY. |
| `pthread_attr_setscope` | Set scheduling contention scope in *ATTR according to SCOPE. |
| `pthread_attr_setsigmask_np` | Store *SIGMASK as the signal mask for the new thread in *ATTR. |
| `pthread_attr_setstack` | The following two interfaces are intended to replace the last two. |
| `pthread_attr_setstackaddr` | Set the starting address of the stack of the thread to be created. |
| `pthread_attr_setstacksize` | Add information about the minimum stack size needed for the thread to be started. |
| `pthread_barrier_destroy` | Destroy a previously dynamically initialized barrier BARRIER. |
| `pthread_barrier_init` | Initialize BARRIER with the attributes in ATTR. |
| `pthread_barrier_wait` | Wait on barrier BARRIER. |
| `pthread_barrierattr_destroy` | Destroy previously dynamically initialized barrier attribute ATTR. |
| `pthread_barrierattr_getpshared` | Get the process-shared flag of the barrier attribute ATTR. |
| `pthread_barrierattr_init` | Initialize barrier attribute ATTR. |
| `pthread_barrierattr_setpshared` | Set the process-shared flag of the barrier attribute ATTR. |
| `pthread_cancel` | Cancel THREAD immediately or at the next possibility. |
| `pthread_clockjoin_np` | Make calling thread wait for termination of the thread TH, but only until TIMEOUT measured against the clock specified by CLOCKID. |
| `pthread_cond_broadcast` | Wake up all threads waiting for condition variables COND. |
| `pthread_cond_destroy` | Destroy condition variable COND. |
| `pthread_cond_init` | Initialize condition variable COND using attributes ATTR, or use the default values if later is NULL. |
| `pthread_cond_signal` | Wake up one thread waiting for condition variable COND. |
| `pthread_cond_signal_thread_np` | Like `pthread_cond_signal`, but only wake up the specified pthread |
| `pthread_cond_timedwait_relative_np` | Like `pthread_cond_timedwait`, but use a relative timeout |
| `pthread_cond_wait` | Wait for condition variable COND to be signaled or broadcast. |
| `pthread_condattr_destroy` | Destroy condition variable attribute ATTR. |
| `pthread_condattr_getclock` | Get the clock selected for the condition variable attribute ATTR. |
| `pthread_condattr_getpshared` | Get the process-shared flag of the condition variable attribute ATTR. |
| `pthread_condattr_init` | Initialize condition variable attribute ATTR. |
| `pthread_condattr_setclock` | Set the clock selected for the condition variable attribute ATTR. |
| `pthread_condattr_setpshared` | Set the process-shared flag of the condition variable attribute ATTR. |
| `pthread_cpu_number_np` | Returns This function returns 0 or the value of errno if an error occurred. |
| `pthread_create` | Create a new thread, starting with execution of START-ROUTINE getting passed ARG. |
| `pthread_detach` | Indicate that the thread TH is never to be joined with `PTHREAD_JOIN`. |
| `pthread_equal` | Compare two thread identifiers. |
| `pthread_exit` | Terminate calling thread. |
| `pthread_getaffinity_np` | Get bit set in CPUSET representing the processors TH can run on. |
| `pthread_getattr_default_np` | Get the default attributes used by `pthread_create` in this process. |
| `pthread_getattr_np` | Initialize thread attribute *ATTR with attributes corresponding to the already running thread TH. |
| `pthread_getconcurrency` | Determine level of concurrency. |
| `pthread_getcpuclockid` | Get ID of CPU-time clock for thread `THREAD_ID`. |
| `pthread_getname_np` | Get thread name visible in the kernel and its interfaces. |
| `pthread_getschedparam` | [pthread_getschedparam(3)](https://man7.org/linux/man-pages/man3/pthread_getschedparam.3.html) gets the scheduler policy and parameters of the given thread. |
| `pthread_getspecific` | Return current value of the thread-specific data slot identified by KEY. |
| `pthread_is_threaded_np` | returns non-zero if `pthread_create` or `cthread_fork` have been called |
| `pthread_jit_write_freeze_callbacks_np` | Freezes the set of allowed pthread JIT write callbacks, preventing any callbacks in subsequently dlopen'd libraries from being allowed as arguments to... |
| `pthread_jit_write_with_callback_np` | Toggles per-thread write-protection of the `MAP_JIT` region to writeable, invokes an allowed callback function to write to it, and toggles protection back to executable. |
| `pthread_join` | Make calling thread wait for termination of the thread TH. |
| `pthread_key_create` | [pthread_key_create(3)](https://man7.org/linux/man-pages/man3/pthread_key_create.3p.html) creates a key for thread-specific data. |
| `pthread_key_delete` | [pthread_key_delete(3)](https://man7.org/linux/man-pages/man3/pthread_key_delete.3p.html) deletes a key for thread-specific data. |
| `pthread_mach_thread_np` | return the mach thread bound to the pthread |
| `pthread_main_np` | returns non-zero if the current thread is the main thread |
| `pthread_mutex_consistent` | Declare the state protected by MUTEX as consistent. |
| `pthread_mutex_destroy` | Destroy a mutex. |
| `pthread_mutex_getprioceiling` | Get the priority ceiling of MUTEX. |
| `pthread_mutex_init` | Initialize a mutex. |
| `pthread_mutex_lock` | Lock a mutex. |
| `pthread_mutex_setprioceiling` | Set the priority ceiling of MUTEX to PRIOCEILING, return old priority ceiling value in *`OLD_CEILING`. |
| `pthread_mutex_trylock` | Try locking a mutex. |
| `pthread_mutex_unlock` | Unlock a mutex. |
| `pthread_mutexattr_destroy` | Destroy mutex attribute object ATTR. |
| `pthread_mutexattr_getprioceiling` | Return in *PRIOCEILING the mutex prioceiling attribute in *ATTR. |
| `pthread_mutexattr_getprotocol` | Return in *PROTOCOL the mutex protocol attribute in *ATTR. |
| `pthread_mutexattr_getpshared` | Get the process-shared flag of the mutex attribute ATTR. |
| `pthread_mutexattr_getrobust` | Get the robustness flag of the mutex attribute ATTR. |
| `pthread_mutexattr_gettype` | Return in *KIND the mutex kind attribute in *ATTR. |
| `pthread_mutexattr_init` | Initialize mutex attribute object ATTR with default attributes (kind is `PTHREAD_MUTEX_TIMED_NP`). |
| `pthread_mutexattr_setprioceiling` | Set the mutex prioceiling attribute in *ATTR to PRIOCEILING. |
| `pthread_mutexattr_setprotocol` | Set the mutex protocol attribute in *ATTR to PROTOCOL (either `PTHREAD_PRIO_NONE`, `PTHREAD_PRIO_INHERIT`, or `PTHREAD_PRIO_PROTECT`). |
| `pthread_mutexattr_setpshared` | Set the process-shared flag of the mutex attribute ATTR. |
| `pthread_mutexattr_setrobust` | Set the robustness flag of the mutex attribute ATTR. |
| `pthread_mutexattr_settype` | Set the mutex kind attribute in *ATTR to KIND (either `PTHREAD_MUTEX_NORMAL`, `PTHREAD_MUTEX_RECURSIVE`, `PTHREAD_MUTEX_ERRORCHECK`, or `PTHREAD_MUTEX_DEFAULT`). |
| `pthread_once` | Guarantee that the initialization function `INIT_ROUTINE` will be called only once, even if `pthread_once` is executed several times with the same `ONCE_CONTROL` argument. |
| `pthread_rwlock_destroy` | Destroy read-write lock RWLOCK. |
| `pthread_rwlock_init` | Initialize read-write lock RWLOCK using attributes ATTR, or use the default values if later is NULL. |
| `pthread_rwlock_rdlock` | Acquire read lock for RWLOCK. |
| `pthread_rwlock_tryrdlock` | Try to acquire read lock for RWLOCK. |
| `pthread_rwlock_trywrlock` | Try to acquire write lock for RWLOCK. |
| `pthread_rwlock_unlock` | Unlock RWLOCK. |
| `pthread_rwlock_wrlock` | Acquire write lock for RWLOCK. |
| `pthread_rwlockattr_destroy` | Destroy attribute object ATTR. |
| `pthread_rwlockattr_getkind_np` | Return current setting of reader/writer preference. |
| `pthread_rwlockattr_getpshared` | Return current setting of process-shared attribute of ATTR in PSHARED. |
| `pthread_rwlockattr_init` | Initialize attribute object ATTR with default values. |
| `pthread_rwlockattr_setkind_np` | Set reader/write preference. |
| `pthread_rwlockattr_setpshared` | Set process-shared attribute of ATTR to PSHARED. |
| `pthread_self` | Obtain the identifier of the current thread. |
| `pthread_setaffinity_np` | Limit specified thread TH to run only on the processors represented in CPUSET. |
| `pthread_setattr_default_np` | Set the default attributes to be used by `pthread_create` in this process. |
| `pthread_setcancelstate` | Set cancelability state of current thread to STATE, returning old state in *OLDSTATE if OLDSTATE is not NULL. |
| `pthread_setcanceltype` | Set cancellation state of current thread to TYPE, returning the old type in *OLDTYPE if OLDTYPE is not NULL. |
| `pthread_setconcurrency` | Set new concurrency level to LEVEL. |
| `pthread_setname_np` | TODO: this should be `__USE_GNU` too. |
| `pthread_setschedparam` | [pthread_setschedparam(3)](https://man7.org/linux/man-pages/man3/pthread_setschedparam.3.html) sets the scheduler policy and parameters of the given thread. |
| `pthread_setschedprio` | Set the scheduling priority for `TARGET_THREAD`. |
| `pthread_setspecific` | Store POINTER in the thread-specific data slot identified by KEY. |
| `pthread_spin_destroy` | Destroy the spinlock LOCK. |
| `pthread_spin_init` | Initialize the spinlock LOCK. |
| `pthread_spin_lock` | Wait until spinlock LOCK is retrieved. |
| `pthread_spin_trylock` | Try to lock spinlock LOCK. |
| `pthread_spin_unlock` | Release spinlock LOCK. |
| `pthread_testcancel` | Test for pending cancellation for the current thread and terminate the thread as per `pthread_exit(PTHREAD_CANCELED)` if it has been cancelled. |
| `pthread_timedjoin_np` | Make calling thread wait for termination of the thread TH, but only until TIMEOUT. |
| `pthread_tryjoin_np` | Check whether thread TH has terminated. |
| `ptsname` | Return the pathname of the pseudo terminal slave associated with the master FD is open on, or NULL on errors. |
| `ptsname_r` | Store at most BUFLEN characters of the pathname of the slave pseudo terminal associated with the master FD is open on in BUF. |
| `putc_unlocked` | These are defined in POSIX.1:1996. |
| `putchar` | Write a character to stdout. |
| `putenv` | The SVID says this is in <stdio.h>, but this seems a better place. |
| `putgrent` | Write the given entry onto the given stream. |
| `putpwent` | Write a given user database entry onto the given stream. |
| `puts` | Write a string, followed by a newline, to stdout. |
| `putspent` | Write line containing shadow entry to stream. |
| `pututxline` | Does nothing and returns null. |
| `putw` | Write a word (int) to STREAM. |
| `putwc_unlocked` | These are defined to be equivalent to the `char` functions defined in POSIX.1:1996. |
| `putwchar` | Write a character to stdout. |
| `pvalloc` | Equivalent to valloc(minimum-page-that-holds(n)), that is, round up `__size` to nearest pagesize. |
| `pwrite` | Write N bytes of BUF to FD at the given position OFFSET without changing the file pointer. |
| `pwrite64` | Write N bytes of BUF to FD at the given position OFFSET without changing the file pointer. |
| `pwritev` | Write data pointed by the buffers described by IOVEC, which is a vector of COUNT 'struct iovec's, to file descriptor FD at the given position OFFSET without change the file pointer. |
| `pwritev2` | Same as preadv but with an additional flag argument defined at uio.h. |
| `pwritev64` | Write data pointed by the buffers described by IOVEC, which is a vector of COUNT 'struct iovec's, to file descriptor FD at the given position OFFSET without change the file pointer. |
| `pwritev64v2` | Same as preadv but with an additional flag argument defined at uio.h. |
| `qecvt` | Long double versions of above functions. |
| `qsort` | Sort NMEMB elements of BASE, of SIZE bytes each, using COMPAR to perform the comparisons. |
| `quick_exit` | Call all functions registered with `at_quick_exit` in the reverse of the order in which they were registered and terminate program execution with STATUS. |
| `raise` | Raise signal SIG, i.e., send SIG to yourself. |
| `rand` | Return a random integer between 0 and `RAND_MAX` inclusive. |
| `rand_r` | Reentrant interface according to POSIX.1. |
| `random` | These are the functions that actually do things. |
| `re_compile_fastmap` | Compile a fastmap for the compiled pattern in BUFFER; used to accelerate searches. |
| `re_compile_pattern` | Compile the regular expression PATTERN, with length LENGTH and syntax given by the global '`re_syntax_options`', into the buffer BUFFER. |
| `re_match` | Like '`re_search`', but return how many characters in STRING the regexp in BUFFER matched, starting at position START. |
| `re_match_2` | Relates to '`re_match`' as '`re_search_2`' relates to '`re_search`'. |
| `re_search` | Search in the string STRING (with length LENGTH) for the pattern compiled into BUFFER. |
| `re_search_2` | Like '`re_search`', but search in the concatenation of STRING1 and STRING2. |
| `re_set_registers` | Set REGS to hold `NUM_REGS` registers, storing them in STARTS and ENDS. |
| `re_set_syntax` | Sets the current default syntax to SYNTAX, and return the old syntax. |
| `read` | [read(2)](https://man7.org/linux/man-pages/man2/read.2.html) reads up to `__count` bytes from file descriptor `__fd` into `__buf`. |
| `readdir` | [readdir(3)](http://man7.org/linux/man-pages/man3/readdir.3.html) returns the next directory entry in the given directory. |
| `readdir64` | [readdir64(3)](http://man7.org/linux/man-pages/man3/readdir.3.html) returns the next directory entry in the given directory. |
| `readlink` | Read the contents of the symbolic link PATH into no more than LEN bytes of BUF. |
| `readlinkat` | Like readlink but a relative PATH is interpreted relative to FD. |
| `readv` | [readv(2)](http://man7.org/linux/man-pages/man2/readv.2.html) reads from an fd into the `__count` buffers described by `__iov`. |
| `reallocarray` | Re-allocate the previously allocated block in PTR, making the new block large enough for NMEMB elements of SIZE bytes each. |
| `realpath` | Return the canonical absolute name of file NAME. |
| `reboot` | [reboot(2)](http://man7.org/linux/man-pages/man2/reboot.2.html) reboots the device. |
| `reboot_np` | Used with `RB_PANIC` to panic the kernel from userspace with a message. |
| `regcomp` | POSIX compatibility. |
| `register_printf_function` | Obsolete interface similar to `register_printf_specifier`. |
| `register_printf_modifier` | Register a new modifier character sequence. |
| `register_printf_specifier` | Register FUNC to be called to format SPEC specifiers; ARGINFO must be specified to determine how many arguments a SPEC conversion requires and what their types are. |
| `register_printf_type` | Register variable argument handler for user type. |
| `remap_file_pages` | Remap arbitrary pages of a shared backing store within an existing VMA. |
| `removexattr` | [removexattr(2)](http://man7.org/linux/man-pages/man2/removexattr.2.html) removes an extended attribute on the file referred to by the given path. |
| `remque` | [remque(3)](http://man7.org/linux/man-pages/man3/remque.3.html) removes an item from a queue (an intrusive doubly-linked list). |
| `rename` | Rename file OLD to NEW. |
| `renameat` | Rename file OLD relative to OLDFD to NEW relative to NEWFD. |
| `renameat2` | Rename file OLD relative to OLDFD to NEW relative to NEWFD, with additional flags. |
| `revoke` | Revoke the access of all descriptors currently open on FILE. |
| `rewind` | Rewind to the beginning of STREAM. |
| `rewinddir` | [rewinddir(3)](http://man7.org/linux/man-pages/man3/rewinddir.3.html) rewinds a directory stream to the first entry. |
| `rinttol` | Legacy BSD API; use the C99 `lrint( )` function instead. |
| `rmdir` | Remove the directory PATH. |
| `roundtol` | Legacy BSD API; use the C99 `lround( )` function instead. |
| `rpmatch` | Determine whether the string value of RESPONSE matches the affirmation or negative response expression as specified by the `LC_MESSAGES` category in the program's current... |
| `sbrk` | Increase or decrease the end of accessible data space by DELTA bytes. |
| `scandir` | [scandir(3)](http://man7.org/linux/man-pages/man3/scandir.3.html) scans all the directory `__path`, filtering entries with `__filter` and sorting them with `qsort` using the given... |
| `scandir64` | [scandir64(3)](http://man7.org/linux/man-pages/man3/scandir.3.html) scans all the directory `__path`, filtering entries with `__filter` and sorting them with `qsort` using the... |
| `scandirat64` | This function is like `scandir` but it uses the 64bit dirent structure. |
| `scanf` | Read formatted input from stdin. |
| `secure_getenv` | This function is similar to the above but returns NULL if the programs is running with SUID or SGID enabled. |
| `seekdir` | Seek to position POS on DIRP. |
| `sem_close` | Close descriptor for named semaphore SEM. |
| `sem_destroy` | Free resources associated with semaphore object SEM. |
| `sem_getvalue` | Get current value of SEM and store it in *SVAL. |
| `sem_init` | Initialize semaphore object SEM to VALUE. |
| `sem_open` | These aren't actually implemented. |
| `sem_post` | Post SEM. |
| `sem_trywait` | Test whether SEM is posted. |
| `sem_unlink` | Remove named semaphore NAME. |
| `sem_wait` | Wait for SEM being posted. |
| `semget` | Get semaphore. |
| `semop` | Operate on semaphore. |
| `sendfile` | [sendfile(2)](http://man7.org/linux/man-pages/man2/sendfile.2.html) copies data directly between two file descriptors. |
| `sendfile64` | Like `sendfile` but allows using a 64-bit offset even from a 32-bit process without `_FILE_OFFSET_BITS=64`. |
| `setbuf` | If BUF is NULL, make STREAM unbuffered. |
| `setbuffer` | If BUF is NULL, make STREAM unbuffered. |
| `setcontext` | Set user context from information of variable pointed to by UCP. |
| `setegid` | [setegid(2)](http://man7.org/linux/man-pages/man2/setegid.2.html) sets the effective group ID. |
| `setenv` | Set NAME to VALUE in the environment. |
| `seteuid` | [seteuid(2)](http://man7.org/linux/man-pages/man2/seteuid.2.html) sets the effective user ID. |
| `setfsgid` | [setfsgid(2)](http://man7.org/linux/man-pages/man2/setfsgid.2.html) sets the GID used for filesystem checks. |
| `setfsuid` | [setfsuid(2)](http://man7.org/linux/man-pages/man2/setfsuid.2.html) sets the UID used for filesystem checks. |
| `setgid` | [setgid(2)](http://man7.org/linux/man-pages/man2/setgid.2.html) sets the group ID. |
| `setgrent` | Rewind the group-file stream. |
| `setgroups` | Set the group set for the current user to GROUPS (N of them). |
| `sethostid` | Set the current machine's Internet number to ID. |
| `sethostname` | Set the name of the current host to NAME, which is LEN bytes long. |
| `setitimer` | Set the timer WHICH to *NEW. |
| `setjmp` | Equivalent to `sigsetjmp` with the second argument 1, so that the signal mask is saved. |
| `setlinebuf` | Make STREAM line-buffered. |
| `setlocale` | Set and/or return the current locale. |
| `setlogin` | Set the login name returned by `getlogin`. |
| `setlogmask` | [setlogmask(3)](http://man7.org/linux/man-pages/man3/setlogmask.3.html) sets which log priorities will actually be logged. |
| `setmntent` | Prepare to begin reading and/or writing mount table entries from the beginning of FILE. |
| `setpgid` | Set the process group ID of the process matching PID to PGID. |
| `setpgrp` | Set the process group ID of the calling process to its own PID. |
| `setpriority` | Set the priority of all processes specified by WHICH and WHO (see above) to PRIO. |
| `setpwent` | Rewind the user database stream. |
| `setregid` | [setregid(2)](http://man7.org/linux/man-pages/man2/setregid.2.html) sets the real and effective group IDs (use -1 to leave an ID unchanged). |
| `setresgid` | [setresgid(2)](http://man7.org/linux/man-pages/man2/setresgid.2.html) sets the real, effective, and saved group IDs (use -1 to leave an ID unchanged). |
| `setresuid` | [setresuid(2)](http://man7.org/linux/man-pages/man2/setresuid.2.html) sets the real, effective, and saved user IDs (use -1 to leave an ID unchanged). |
| `setreuid` | [setreuid(2)](http://man7.org/linux/man-pages/man2/setreuid.2.html) sets the real and effective group IDs (use -1 to leave an ID unchanged). |
| `setsid` | Create a new session with the calling process as its leader. |
| `setspent` | Open database for reading. |
| `setstate` | Switch the random number generator to state buffer STATEBUF, which should have been previously initialized by `initstate`. |
| `settimeofday` | Set the current time of day and timezone information. |
| `setuid` | [setuid(2)](http://man7.org/linux/man-pages/man2/setuid.2.html) sets the user ID. |
| `setutxent` | Does nothing. |
| `setvbuf` | Make STREAM use buffering mode MODE. |
| `setxattr` | [setxattr(2)](http://man7.org/linux/man-pages/man2/setxattr.2.html) sets an extended attribute on the file referred to by the given path. |
| `sgetspent` | Read shadow entry from STRING. |
| `shm_open` | Open shared memory segment. |
| `shm_unlink` | Remove shared memory segment. |
| `shmat` | Attach shared memory segment. |
| `shmdt` | Detach shared memory segment. |
| `shmget` | Get shared memory segment. |
| `sigabbrev_np` | Return an abbreviation string for the signal number SIG. |
| `sigaction` | Get and/or set the action for signal SIG. |
| `sigaddset` | Add SIGNO to SET. |
| `sigandset` | Build new signal set by combining the two inputs set using logical AND. |
| `sigblock` | Block signals in MASK, returning the old mask. |
| `sigdelset` | Remove SIGNO from SET. |
| `sigdescr_np` | Return a string describing the meaning of the signal number in SIG, the result is not translated. |
| `sigemptyset` | Clear all signals from SET. |
| `sigfillset` | Set all signals in SET. |
| `siggetmask` | Return currently selected signal mask. |
| `sighold` | Add SIG to the calling process' signal mask. |
| `sigignore` | Set the disposition of SIG to `SIG_IGN`. |
| `siginterrupt` | If INTERRUPT is nonzero, make signal SIG interrupt system calls (causing them to fail with EINTR); if INTERRUPT is zero, make system calls be restarted after signal SIG. |
| `sigisemptyset` | Return non-empty value is SET is not empty. |
| `sigismember` | Return 1 if SIGNO is in SET, 0 if not. |
| `siglongjmp` | [siglongjmp(3)](http://man7.org/linux/man-pages/man3/siglongjmp.3.html) transfers control back to the site of the `sigsetjmp` call that initialized the given jump buffer... |
| `signalfd` | [signalfd(2)](http://man7.org/linux/man-pages/man2/signalfd.2.html) creates/manipulates a file descriptor for reading signal events. |
| `significand` | Legacy BSD API; use `2*frexp( )` or `scalbn(x, -ilogb(x))` instead. |
| `sigorset` | Build new signal set by combining the two inputs set using logical OR. |
| `sigpending` | Put in SET all signals that are blocked and waiting to be delivered. |
| `sigprocmask` | Get and/or change the set of blocked signals. |
| `sigqueue` | Send signal SIG to the process PID. |
| `sigrelse` | Remove SIG from the calling process' signal mask. |
| `sigreturn` | Restore the state saved in SCP. |
| `sigset` | Set the disposition of SIG. |
| `sigsetjmp` | [sigsetjmp(3)](http://man7.org/linux/man-pages/man3/sigsetjmp.3.html) sets the target of a future `siglongjmp` call, saving or not saving the current signal mask based on the... |
| `sigsetmask` | Set the mask of blocked signals to MASK, returning the old mask. |
| `sigstack_` | Run signals handlers on the stack specified by SS (if not NULL). |
| `sigsuspend` | Change the set of blocked signals to SET, wait until a signal arrives, and restore the set of blocked signals. |
| `sigwait` | Select any of pending signals from SET or wait for any to arrive. |
| `sigwaitinfo` | Select any of pending signals from SET and place information in INFO. |
| `sleep` | Make the process sleep for SECONDS seconds, or until a signal arrives and is not ignored. |
| `snprintf` | Maximum chars of output to write in MAXLEN. |
| `splice` | [splice(2)](http://man7.org/linux/man-pages/man2/splice.2.html) splices data to/from a pipe. |
| `sprintf` | Write formatted output to S. |
| `srand` | Seed the random number generator with the given number. |
| `srand48` | Seed random number generator. |
| `srand48_r` | Seed random number generator. |
| `srandom` | Seed the random number generator with the given number. |
| `sscanf` | Read formatted input from S. |
| `ssignal` | SVID names for the same things. |
| `stat` | Fills `buf` with the status of the file at `path`, following symbolic links. |
| `statvfs64_` | Equivalent to `statvfs` . |
| `statvfs_` | [statvfs(3)](http://man7.org/linux/man-pages/man3/statvfs.3.html) queries filesystem statistics for the given path. |
| `strcat` | Append SRC onto DEST. |
| `strcmp` | Compare S1 and S2. |
| `strcoll` | Compare the collated forms of S1 and S2. |
| `strcoll_l` | Compare the collated forms of S1 and S2, using sorting rules from L. |
| `strcpy` | Copy SRC to DEST. |
| `strcspn` | Return the length of the initial segment of S which consists entirely of characters not in REJECT. |
| `strdup` | Duplicate S, returning an identical malloc'd string. |
| `strerror` | Return a string describing the meaning of the `errno` code in ERRNUM. |
| `strerror_l` | Translate error number to string according to the locale L. |
| `strerror_r` | If a temporary buffer is required, at most BUFLEN bytes of BUF will be used. |
| `strerrordesc_np` | Return a string describing the meaning of tthe error in ERR. |
| `strerrorname_np` | Return a string with the error name in ERR. |
| `strfmon` | Formatting a monetary value according to the current locale. |
| `strfmon_l` | Formatting a monetary value according to the given locale. |
| `strfry` | Sautee STRING briskly. |
| `strlen` | Return the length of S. |
| `strncat` | Append no more than N characters from SRC onto DEST. |
| `strncmp` | Compare N characters of S1 and S2. |
| `strncpy` | Copy no more than N characters of SRC to DEST. |
| `strnlen` | Find the length of STRING, but scan at most MAXLEN characters. |
| `strsep` | Return the next DELIM-delimited token from *STRINGP, terminating it with a '\0', and update *STRINGP to point past it. |
| `strsignal` | Return a string describing the meaning of the signal number in SIG. |
| `strspn` | Return the length of the initial segment of S which consists entirely of characters in ACCEPT. |
| `strtod` | Convert a string to a floating-point number. |
| `strtof` | Likewise for `float` and `long double` sizes of floating-point numbers. |
| `strtok` | Divide S into tokens separated by characters in DELIM. |
| `strtol` | Convert a string to a long integer. |
| `strtoll` | Convert a string to a quadword integer. |
| `strtoq` | Convert a string to a quadword integer. |
| `strtoul` | Convert a string to an unsigned long integer. |
| `strtoull` | Convert a string to an unsigned quadword integer. |
| `strtouq` | Convert a string to an unsigned quadword integer. |
| `strverscmp` | Compare S1 and S2 as strings holding name & indices/version numbers. |
| `strxfrm` | Put a transformation of SRC into no more than N bytes of DEST. |
| `strxfrm_l` | Put a transformation of SRC into no more than N bytes of DEST, using sorting rules from L. |
| `stty` | Set the terminal parameters associated with FD to *PARAMS. |
| `swab` | Swab pairs bytes in the first N bytes of the area pointed to by FROM and copy the result to TO. |
| `swapcontext` | Save current context in context variable pointed to by OUCP and set context from variable pointed to by UCP. |
| `swapoff` | [swapoff(2)](http://man7.org/linux/man-pages/man2/swapoff.2.html) disables swapping. |
| `swapon` | [swapon(2)](http://man7.org/linux/man-pages/man2/swapon.2.html) enables swapping. |
| `swprintf` | Write formatted output of at most N characters to S. |
| `swscanf` | Read formatted input from S. |
| `symlink` | Make a symbolic link to FROM named TO. |
| `symlinkat` | Like symlink but a relative path in TO is interpreted relative to TOFD. |
| `sync` | Make all changes done to all files actually appear on disk. |
| `syncfs` | Make all changes done to all files on the file system associated with FD actually appear on disk. |
| `syscall` | Invoke `system call` number SYSNO, passing it the remaining arguments. |
| `sysconf` | Get the value of the system variable NAME. |
| `sysinfo_` | [sysinfo(2)](http://man7.org/linux/man-pages/man2/sysinfo.2.html) queries system information. |
| `syslog` | [syslog(3)](http://man7.org/linux/man-pages/man3/syslog.3.html) formats the `printf`-like message and logs it with the given priority, unless suppressed by... |
| `system` | [system(3)](http://man7.org/linux/man-pages/man3/system.3.html) executes the given command in a new shell process. |
| `tcdrain` | Wait for pending output to be written on FD. |
| `tcflow` | Suspend or restart transmission on FD. |
| `tcflush` | Flush pending data on FD. |
| `tcgetattr` | Put the state of FD into *`TERMIOS_P`. |
| `tcgetpgrp` | Return the foreground process group ID of FD. |
| `tcgetsid` | Get process group ID for session leader for controlling terminal FD. |
| `tcsendbreak` | Send zero bits on FD. |
| `tcsetattr` | Set the state of FD to *`TERMIOS_P`. |
| `tcsetpgrp` | Set the foreground process group ID of FD set `PGRP_ID`. |
| `tdelete` | [tdelete(3)](http://man7.org/linux/man-pages/man3/tdelete.3.html) searches for and removes an element in the tree `*__root_ptr`. |
| `tdestroy` | [tdestroy(3)](http://man7.org/linux/man-pages/man3/tdestroy.3.html) destroys the hash table `__root` using `__free_fn` on each node. |
| `tee` | [tee(2)](http://man7.org/linux/man-pages/man2/tee.2.html) duplicates data from one pipe to another. |
| `telldir` | Return the current position of DIRP. |
| `tempnam` | Generate a unique temporary filename using up to five characters of PFX if it is not NULL. |
| `textdomain` | Set the current default message catalog to DOMAINNAME. |
| `tfind` | [tfind(3)](http://man7.org/linux/man-pages/man3/tfind.3.html) searches for an element in the tree `*__root_ptr`. |
| `thrd_create` | Create a new thread executing the function `__FUNC`. |
| `thrd_current` | Return current thread identifier. |
| `thrd_detach` | Detach the thread identified by `__THR` from the current environment (it does not allow join or wait for it). |
| `thrd_equal` | Check if `__LHS` and `__RHS` point to the same thread. |
| `thrd_exit` | Terminate current thread execution, cleaning up any thread local storage and freeing resources. |
| `thrd_join` | Block current thread until execution of `__THR` is complete. |
| `thrd_yield` | Stop current thread execution and call the scheduler to decide which thread should execute next. |
| `timerfd_create` | [timerfd_create(2)](http://man7.org/linux/man-pages/man2/timerfd_create.2.html) creates a timer file descriptor. |
| `timerfd_gettime` | [timerfd_gettime(2)](http://man7.org/linux/man-pages/man2/timerfd_gettime.2.html) queries the current timer settings. |
| `timerfd_settime` | [timerfd_settime(2)](http://man7.org/linux/man-pages/man2/timerfd_settime.2.html) starts or stops a timer. |
| `times` | [times(2)](http://man7.org/linux/man-pages/man2/times.2.html) fills a buffer with the calling process' CPU usage. |
| `tmpnam` | Generate a temporary filename. |
| `tmpnam_r` | This is the reentrant variant of `tmpnam`. |
| `toascii` | Return the part of C that is in the ASCII set (i.e., the low-order 7 bits of C). |
| `tolower` | Return the lowercase version of C. |
| `toupper` | Return the uppercase version of C. |
| `towctrans` | Map the wide character WC using the mapping described by DESC. |
| `towctrans_l` | Map the wide character WC using the mapping described by DESC. |
| `towlower_l` | Converts an uppercase letter to the corresponding lowercase letter. |
| `towupper_l` | Converts an lowercase letter to the corresponding uppercase letter. |
| `tsearch` | [tsearch(3)](http://man7.org/linux/man-pages/man3/tsearch.3.html) searches for an element in the tree `*__root_ptr`. |
| `tss_create` | Create new thread-specific storage key and stores it in the object pointed by `__TSS_ID`. |
| `tss_delete` | Destroys the thread-specific storage identified by `__TSS_ID`. |
| `tss_get` | Return the value held in thread-specific storage for the current thread identified by `__TSS_ID`. |
| `tss_set` | Sets the value of the thread-specific storage identified by `__TSS_ID` for the current thread to `__VAL`. |
| `ttyname` | Return the pathname of the terminal FD is open on, or NULL on errors. |
| `ttyname_r` | Store at most BUFLEN characters of the pathname of the terminal FD is open on in BUF. |
| `ttyslot` | Return the index into the active-logins file (utmp) for the controlling terminal. |
| `twalk` | [twalk(3)](http://man7.org/linux/man-pages/man3/twalk.3.html) calls `__visitor` on every node in the tree. |
| `twalk_r` | Like twalk, but pass down a closure parameter instead of the level. |
| `ualarm` | Set an alarm to go off (generating a SIGALRM signal) in VALUE microseconds. |
| `ulckpwdf` | Release exclusive access to /etc/passwd and /etc/shadow. |
| `ulimit` | Control process limits according to CMD. |
| `umask` | Set the file creation mask of the current process to MASK, and return the old creation mask. |
| `umount` | [umount(2)](http://man7.org/linux/man-pages/man2/umount.2.html) unmounts the filesystem at the given mount point. |
| `umount2` | [umount2(2)](http://man7.org/linux/man-pages/man2/umount2.2.html) unmounts the filesystem at the given mount point, according to the supplied flags. |
| `uname` | [uname(2)](http://man7.org/linux/man-pages/man2/uname.2.html) returns information about the kernel. |
| `ungetc` | Push a character back onto the input buffer of STREAM. |
| `ungetwc` | Push a character back onto the input buffer of STREAM. |
| `unlink` | Remove the link NAME. |
| `unlinkat` | Remove the link NAME relative to FD. |
| `unlockpt` | Release an internal lock so the slave can be opened. |
| `unsetenv` | Remove the variable NAME from the environment. |
| `updwtmpx` | Append entry UTMP to the wtmpx-like file `WTMPX_FILE`. |
| `uselocale` | Switch the current thread's locale to DATASET. |
| `usleep` | Sleep USECONDS microseconds, or until a signal arrives that is not blocked or ignored. |
| `usrctl` | userspace reboot control |
| `utime` | [utime(2)](http://man7.org/linux/man-pages/man2/utime.2.html) changes the access and modification time of `__filename`. |
| `utimensat` | [utimensat(2)](https://man7.org/linux/man-pages/man2/utimensat.2.html) sets file timestamps. |
| `utimes` | Change the access time of FILE to TVP[0] and the modification time of FILE to TVP[1]. |
| `utmpxname` | Change name of the utmpx file to be examined. |
| `valloc` | Allocate SIZE bytes on a page boundary. |
| `vfork` | [vfork(2)](http://man7.org/linux/man-pages/man2/vfork.2.html) creates a new process. |
| `vhangup` | Revoke access permissions to all processes currently communicating with the control terminal, and then send a SIGHUP signal to the process group of the control terminal. |
| `vmsplice` | [vmsplice(2)](http://man7.org/linux/man-pages/man2/vmsplice.2.html) splices data to/from a pipe. |
| `voucher_mach_msg_adopt` | Adopt the voucher contained in the specified message on the current thread and return the previous thread voucher state. |
| `voucher_mach_msg_clear` | Removes changes made to specified message header by `voucher_mach_msg_set` and any `mach_msg` send operations (successful or not). |
| `voucher_mach_msg_revert` | Restore thread voucher state previously modified by `voucher_mach_msg_adopt`. |
| `voucher_mach_msg_set` | Change specified message header to contain current mach voucher with a `COPY_SEND` disposition. |
| `wait` | Wait for a child to die. |
| `wait4` | PID is like waitpid. |
| `waitid` | Wait for a childing matching IDTYPE and ID to change the status and place appropriate information in *INFOP. |
| `waitpid` | Wait for a child matching PID to die. |
| `warn` | [warn(3)](http://man7.org/linux/man-pages/man3/warn.3.html) outputs the program name, the `printf`-like formatted message, and the result of `strerror` if... |
| `warnx` | [warnx(3)](http://man7.org/linux/man-pages/man3/warnx.3.html) outputs the program name, and the `printf`-like formatted message. |
| `wcpcpy` | Copy SRC to DEST, returning the address of the terminating L'\0' in DEST. |
| `wcpncpy` | Copy no more than N characters of SRC to DEST, returning the address of the last character written into DEST. |
| `wcrtomb` | Write multibyte representation of wide character WC to S. |
| `wcscasecmp` | Compare S1 and S2, ignoring case. |
| `wcscasecmp_l` | Similar to the two functions above but take the information from the provided locale and not the global locale. |
| `wcscat` | Append SRC onto DEST. |
| `wcschrnul` | This function is similar to `wcschr`. |
| `wcscmp` | Compare S1 and S2. |
| `wcscoll` | Compare S1 and S2, both interpreted as appropriate to the `LC_COLLATE` category of the current locale. |
| `wcscoll_l` | Compare S1 and S2, both interpreted as appropriate to the `LC_COLLATE` category of the given locale. |
| `wcscpy` | Copy SRC to DEST. |
| `wcscspn` | Return the length of the initial segmet of WCS which consists entirely of wide characters not in REJECT. |
| `wcsdup` | Duplicate S, returning an identical malloc'd string. |
| `wcsftime` | Format TP into S according to FORMAT. |
| `wcsftime_l` | Similar to `wcsftime` but takes the information from the provided locale and not the global locale. |
| `wcslen` | Return the number of wide characters in S. |
| `wcsncasecmp` | Compare no more than N chars of S1 and S2, ignoring case. |
| `wcsncat` | Append no more than N wide-characters of SRC onto DEST. |
| `wcsncmp` | Compare N wide-characters of S1 and S2. |
| `wcsncpy` | Copy no more than N wide-characters of SRC to DEST. |
| `wcsnlen` | Return the number of wide characters in S, but at most MAXLEN. |
| `wcsnrtombs` | Write multibyte character representation of at most NWC characters from the wide character string SRC to DST. |
| `wcsrtombs` | Write multibyte character representation of wide character string SRC to DST. |
| `wcsspn` | Return the length of the initial segmet of WCS which consists entirely of wide characters in ACCEPT. |
| `wcstod` | Convert initial portion of the wide string NPTR to `double` representation. |
| `wcstof` | Likewise for `float` and `long double` sizes of floating-point numbers. |
| `wcstok` | Divide WCS into tokens separated by characters in DELIM. |
| `wcstol` | Convert initial portion of wide string NPTR to `long int` representation. |
| `wcstol_l` | Parallel versions of the functions above which take the locale to use as an additional parameter. |
| `wcstoll` | Convert initial portion of wide string NPTR to `long long int` representation. |
| `wcstombs` | Convert a wide char string to multibyte string. |
| `wcstoq` | Convert initial portion of wide string NPTR to `long long int` representation. |
| `wcstoul` | Convert initial portion of wide string NPTR to `unsigned long int` representation. |
| `wcstoull` | Convert initial portion of wide string NPTR to `unsigned long long int` representation. |
| `wcstouq` | Convert initial portion of wide string NPTR to `unsigned long long int` representation. |
| `wcswidth` | Determine number of column positions required for first N wide characters (or fewer if S ends before this) in S. |
| `wcsxfrm` | Transform S2 into array pointed to by S1 such that if wcscmp is applied to two transformed strings the result is the as applying `wcscoll` to the original strings. |
| `wcsxfrm_l` | Transform S2 into array pointed to by S1 such that if wcscmp is applied to two transformed strings the result is the as applying `wcscoll` to the original strings. |
| `wctob` | Determine whether C corresponds to a member of the extended character set whose multibyte representation is a single byte. |
| `wctomb` | Put the multibyte character represented by WCHAR in S, returning its length. |
| `wctrans` | Construct value that describes a mapping between wide characters identified by the string argument PROPERTY. |
| `wctrans_l` | Construct value that describes a mapping between wide characters identified by the string argument PROPERTY. |
| `wctype_l` | Construct value that describes a class of wide characters identified by the string argument PROPERTY. |
| `wcwidth` | Determine number of column positions required for C. |
| `wmemcmp` | Compare N wide characters of S1 and S2. |
| `wmemcpy` | Copy N wide characters of SRC to DEST. |
| `wmemmove` | Copy N wide characters of SRC to DEST, guaranteeing correct behavior for overlapping strings. |
| `wmempcpy` | Copy N wide characters of SRC to DEST and return pointer to following wide character. |
| `wmemset` | Set N wide characters of S to C. |
| `wordexp` | Do word expansion of WORDS into PWORDEXP. |
| `wordfree` | Free the storage allocated by a `wordexp` call. |
| `wprintf` | Write formatted output to stdout. |
| `write` | [write(2)](https://man7.org/linux/man-pages/man2/write.2.html) writes up to `__count` bytes to file descriptor `__fd` from `__buf`. |
| `writev` | [writev(2)](http://man7.org/linux/man-pages/man2/writev.2.html) writes to an fd from the `__count` buffers described by `__iov`. |
| `wscanf` | Read formatted input from stdin. |

The docs site also lists 20205 declarations that have no description.

---

Generated from [`stdlib/POSIX/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/POSIX/module.jai) and its doc comments.
