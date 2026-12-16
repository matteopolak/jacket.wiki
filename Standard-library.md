# Standard library

API documentation for the Jai standard library that ships with Jacket. Every module has a page here with its summary and its public declarations; the [docs site](https://jacket.matteopolak.com) has the full reference with signatures and examples.

## Standard library: Core

- [Basic](Stdlib-Basic): The everyday toolbox: printing, strings and string builders, dynamic arrays, allocation and temporary storage, `assert`, logging, time, and a few reflection helpers.
- [Deep_Copy](Stdlib-Deep_Copy): Deep copies of values and the data they point to, with `Deep_Copy`.
- [prelude](Stdlib-prelude): What every program has without importing anything: allocators, source locations, logging, type information and the compiler's intrinsics.
- [Reflection](Stdlib-Reflection): Helpers for working with type information at run time: integer ranges, struct members, enum names and values, and setting a value from text.
- [Relative_Pointers](Stdlib-Relative_Pointers): Pointers stored as a small offset from their own address, so a block of memory that holds them can be written to a file or moved and still make sense.
- [Remap_Context](Stdlib-Remap_Context): Turns a context built by another program into this program's `#Context`: `remap_context` returns it, `Remap_Context()` installs it for the rest of the scope.
- [Runtime_Support](Stdlib-Runtime_Support): What every program links: the context, the entry point that sets it up, the handlers that bounds, null and overflow checks call, and unbuffered output for code that can't import Basic.
- [Runtime_Support_Crash_Handler](Stdlib-Runtime_Support_Crash_Handler): The signal handler and exception filter that print the signal or exception, the faulting address and a native stack trace to standard error when the program crashes, then let the crash end the...
- [Soa](Stdlib-Soa): Fixed-size arrays of structs stored as one array per member: `Soa(T, N)`.

## Standard library: Math and numbers

- [Bit_Operations](Stdlib-Bit_Operations): Byte swapping, bit scans and population count for integers of any size.
- [Color_Interpolation](Stdlib-Color_Interpolation): Converts colors between red, green, blue and hue, saturation, value.
- [Float16](Stdlib-Float16): Conversion to the built-in `float16`.
- [Math](Stdlib-Math): Vectors, quaternions, matrices, planes and the scalar math functions they build on.
- [PCG](Stdlib-PCG): A small 32-bit-output permuted congruential generator (XSH-RR) over a 64-bit state.
- [Random](Stdlib-Random): A fast 128-bit multiplicative generator for non-cryptographic random numbers.
- [Sloppy_Math](Stdlib-Sloppy_Math): Approximate float comparison and the numeric limits of a type.
- [Srgb](Stdlib-Srgb): Conversion between sRGB-encoded and linear-light color values.

## Standard library: Memory and allocators

- [Default_Allocator](Stdlib-Default_Allocator): The general-purpose heap allocator behind `context.allocator`.
- [Flat_Pool](Stdlib-Flat_Pool): A bump allocator over one contiguous range of reserved address space.
- [Memory](Stdlib-Memory): Byte-copying helpers.
- [Overwriting_Allocator](Stdlib-Overwriting_Allocator): A debugging allocator that fills memory with a recognizable byte on allocation and on free.
- [Pool](Stdlib-Pool): A bump allocator over blocks of memory that are reused or freed all together.
- [rpmalloc](Stdlib-rpmalloc): A general-purpose allocator for programs that allocate from many threads, with per-thread caches and separate heaps.
- [Unmapping_Allocator](Stdlib-Unmapping_Allocator): A debugging allocator that turns use-after-free and buffer overruns into immediate crashes by giving each allocation its own pages.

## Standard library: Data structures and sorting

- [Bit_Array](Stdlib-Bit_Array): A fixed-length sequence of bits packed into words.
- [Bucket_Array](Stdlib-Bucket_Array): A collection with stable element addresses, grown a fixed-size bucket at a time.
- [Hash_Table](Stdlib-Hash_Table): `Table(Key, Value)` maps keys to values.
- [IntroSort](Stdlib-IntroSort): The comparator sorts that Sort is built from, for callers that want a specific algorithm: `intro_sort` for general use, `insertion_sort` for short or nearly sorted arrays.
- [RadixSort](Stdlib-RadixSort): Ranks `u32`, `u64` and `float` data by radix sorting, without moving it: `sort` fills a `RadixSort` and `rank` says which input element comes next.
- [Sort](Stdlib-Sort): In-place sorting of arrays by a comparator or a key, and ready-made comparators.
- [Xar](Stdlib-Xar): A growable array whose elements never move, so pointers to them stay valid while you add more.

## Standard library: Text and formats

- [Base64](Stdlib-Base64): Base64 encoding and decoding, in the standard alphabet and the URL-safe one.
- [Print_Color](Stdlib-Print_Color): Colored text on the console.
- [String](Stdlib-String): Searching, comparing, splitting, trimming and scanning strings, and working with file paths.
- [Subtitles](Stdlib-Subtitles): Dialogue scripts for games: sections of timed speech, stage directions and events.
- [Text_File_Handler](Stdlib-Text_File_Handler): A line reader for simple text and configuration files.
- [Unicode](Stdlib-Unicode): Decoding and encoding UTF-8 text, one character at a time.

## Standard library: Files and OS

- [Clipboard](Stdlib-Clipboard): Reads and writes the system clipboard: text with [os_clipboard_get_text](jaidoc:Clipboard/os_clipboard_get_text) and [os_clipboard_set_text](jaidoc:Clipboard/os_clipboard_set_text), images with...
- [Command_Line](Stdlib-Command_Line): Reads the program's command line into a struct: [parse_arguments](jaidoc:Command_Line/parse_arguments) makes each field an option and returns the filled struct, which options were given and the...
- [File](Stdlib-File): Opening, reading, writing and managing files and directories by path.
- [File_Utilities](Stdlib-File_Utilities): Asking about files, walking and copying folders, and taking paths apart.
- [File_Watcher](Stdlib-File_Watcher): Being told when files in a folder are created, changed, moved or removed.
- [Process](Stdlib-Process): Starting programs, feeding them input and collecting their output and exit status.
- [Simple_Package](Stdlib-Simple_Package): Packs named blobs into one file and reads them back: a simple archive for game assets.
- [System](Stdlib-System): Asks the operating system about the machine, the user and the running program.

## Standard library: Threads and concurrency

- [Atomics](Stdlib-Atomics): Lock-free reads and updates of a shared integer, pointer or bool.
- [Shared_Memory_Channel](Stdlib-Shared_Memory_Channel): A one-way message queue between two programs (or two parts of one) over shared memory.
- [Thread](Stdlib-Thread): Threads and what they need to cooperate: `Thread` to run a procedure on its own thread, `Mutex`, `Condition_Variable` and `Semaphore` to coordinate, and `Thread_Group` for a pool of workers.

## Standard library: Networking

- [Curl](Stdlib-Curl): Bindings for the system libcurl, the C library for URL transfers (HTTP, SMTP, FTP and many more).
- [Mail](Stdlib-Mail): Sending email through an SMTP server.
- [Socket](Stdlib-Socket): Network sockets for TCP, UDP and Unix-domain use: Berkeley sockets on Unix, Winsock on Windows.

## Standard library: Graphics and windows

- [Gamepad](Stdlib-Gamepad): The state of the first connected game controller, read through SDL.
- [Gamepad/SDL_Input_Map](Stdlib-Gamepad-SDL_Input_Map): Parses SDL game controller mapping strings, the `guid,name,a:b0,leftx:a0,...` lines of the SDL controller database.
- [GetRect](Stdlib-GetRect): An immediate-mode UI: widgets are procedure calls made every frame, each given the rectangle it draws in.
- [GetRect_LeftHanded](Stdlib-GetRect_LeftHanded): GetRect with y growing downwards: an immediate-mode UI whose widgets are procedure calls made every frame, each given the rectangle it draws in, in pixels from the top-left corner.
- [GL](Stdlib-GL): OpenGL bindings with a loader.
- [Ico_File](Stdlib-Ico_File): Makes Windows ICO files from pictures: `create_ico_file` from pixels, or `create_ico_file_from_bitmap_filename` from an image file.
- [Icon](Stdlib-Icon): A build plugin that sets the icon of a Windows executable after the compiler writes it.
- [ImGui](Stdlib-ImGui): Bindings to Dear ImGui, an immediate-mode UI library with a C++ interface.
- [Input](Stdlib-Input): Keyboard, mouse, touch and window events for windows made with `Window_Creation`.
- [Keymap](Stdlib-Keymap): Keyboard and mouse bindings that call procedures or pass command strings to a handler.
- [SDL](Stdlib-SDL): Bindings to SDL2, a library for windows, input events, audio and OpenGL contexts.
- [Simp](Stdlib-Simp): A small 2D renderer on OpenGL: coloured shapes, textures, text and render targets, drawn through immediate-mode calls.
- [Window_Creation](Stdlib-Window_Creation): Opens native windows (Cocoa, Win32 or X11) with an OpenGL surface.
- [Window_Type](Stdlib-Window_Type): The type of a native window handle, so code can pass windows around without importing the system's window module: an X11 `Window` on Linux, an `HWND` on Windows, an `NSWindow` pointer on macOS and an...

## Standard library: Audio and video

- [Adpcm](Stdlib-Adpcm): Decodes IMA (DVI) ADPCM audio to 16-bit PCM.
- [Sound_Player](Stdlib-Sound_Player): Plays sounds: it mixes streams of WAV (PCM or ADPCM) and Ogg Vorbis audio and sends the result to the system's audio output.
- [stb_vorbis](Stdlib-stb_vorbis): Bindings to stb_vorbis, an Ogg Vorbis decoder.
- [Wav_File](Stdlib-Wav_File): Reads the format and sample data of a WAV file held in memory: [get_wav_header](jaidoc:Wav_File/get_wav_header) accepts PCM and IMA ADPCM and returns `success = false` for anything else.

## Standard library: Compression and hashing

- [Crc](Stdlib-Crc): A 64-bit CRC checksum: `crc64` for detecting corrupted data.
- [Hash](Stdlib-Hash): Hash functions for strings, bytes and scalars: `get_hash` for general use, `fnv1a_hash` and `sdbm_hash` for bytes, `djb2_hash` for strings.
- [lz4](Stdlib-lz4): Bindings to LZ4, a fast block compressor.
- [md5](Stdlib-md5): MD5 digests as hex strings: `md5` for checksums and legacy formats.
- [meow_hash](Stdlib-meow_hash): Meow hash, a fast 128-bit non-cryptographic hash built on AES instructions.
- [xxHash](Stdlib-xxHash): Bindings to the xxHash library: fast non-cryptographic 64-bit hash of a buffer (`native_XXH64`), or of data fed in pieces (`XXH64_reset`, `XXH64_update`, `XXH64_digest`).

## Standard library: Debugging, profiling and testing

- [Debug](Stdlib-Debug): Crash and assert reporting, stack traces and debugger control.
- [Debug_Info](Stdlib-Debug_Info): The records and constants of the debug formats that executables carry: the DWARF line, frame and type tables, and the CodeView data of a PDB (the MSF container, type streams, symbols and line...
- [Iprof](Stdlib-Iprof): A frame profiler with a text report and an optional overlay.
- [Print_Vars](Stdlib-Print_Vars): Prints expressions with their source text, value and type: `print_vars(x, y + 1)`.
- [Protocol_For_Memory_Visualization](Stdlib-Protocol_For_Memory_Visualization): Wire records that Basic's memory debugger sends to a separate memory viewer.
- [Treemap](Stdlib-Treemap): Treemaps: lays out a tree of weighted nodes as nested rectangles whose areas follow the weights, as disk-usage views do.

## Standard library: Compiler and metaprogramming

- [Autorun](Stdlib-Autorun): A build plugin that runs the executable a workspace produced once its build succeeds.
- [Bindings_Generator](Stdlib-Bindings_Generator): Generates Jai declarations for C and C++ headers, parsed with libclang.
- [BuildCpp](Stdlib-BuildCpp): Compiles C and C++ sources into object files, libraries and executables while the program compiles, using the host's native toolchain.
- [Check](Stdlib-Check): A build plugin that catches mistakes common in code ported from C: fixed arrays used as pointers, and small integers added without a cast.
- [Code_Visit](Stdlib-Code_Visit): Walks the nodes of a `Compiler.Code_Node` tree.
- [Codex](Stdlib-Codex): Records facts about a build in a `.codex` file: the modules and files it loaded, and per-procedure code metrics such as call counts and loop depth.
- [Compiler](Stdlib-Compiler): The metaprogramming API: create and drive builds ("workspaces") from compile-time code, read and edit the program as syntax trees, and listen to what the compiler does.
- [Default_Metaprogram](Stdlib-Default_Metaprogram): The metaprogram that compiles a program from command-line options and plugins.
- [executable_formats](Stdlib-executable_formats): The binary layouts and constants of the executable formats Mach-O, PE/COFF and ELF: header and record structs whose fields follow the on-disk bytes, and the enums and constants that name their values.
- [Jai_Lexer](Stdlib-Jai_Lexer): A lexer for Jai source text: the tokens a metaprogram can read, one at a time, with a few tokens of lookahead.
- [linux_build](Stdlib-linux_build): A build plugin that links Linux x86-64 executables from a Windows host.
- [Machine_X64](Stdlib-Machine_X64): Queries and controls x86-64 CPU features, and wraps the processor's timing, random-number, prefetch and fence instructions.
- [MacOS_Bundler](Stdlib-MacOS_Bundler): Builds macOS `.app` bundles.
- [Metaprogram_Plugins](Stdlib-Metaprogram_Plugins): Reads `+Plugin` command-line arguments and starts the plugins they name.
- [Program_Print](Stdlib-Program_Print): Turns compiler code nodes back into Jai source text.
- [Project_Generator](Stdlib-Project_Generator): Writes a Visual Studio solution for a program, so its sources can be browsed and its build started from the IDE.

## Standard library: Platform bindings

- [Android](Stdlib-Android): Bindings to the Android NDK: the native activity and its event loop, assets, input, native windows and the system log, plus the media and camera APIs when `INCLUDE_MEDIA_BINDINGS` or...
- [Android/AAudio](Stdlib-Android-AAudio): Bindings to AAudio, the Android NDK's native audio API.
- [Android/EGL](Stdlib-Android-EGL): Bindings to EGL on Android, with helpers that set up an OpenGL ES 2 context on a native window.
- [Android/Toolchain](Stdlib-Android-Toolchain): Builds and signs Android apps and installs them on a device.
- [d3d11](Stdlib-d3d11): Bindings to Direct3D 11.
- [d3d11_shader](Stdlib-d3d11_shader): Bindings to `d3d11shader.h`, the shader reflection types that `d3d11` and `d3d_compiler` share.
- [d3d12](Stdlib-d3d12): Bindings to Direct3D 12.
- [d3d12_shader](Stdlib-d3d12_shader): Bindings to `d3d12shader.h`, the shader reflection types that `d3d12` and `d3d_compiler` share.
- [d3d_common](Stdlib-d3d_common): Bindings to `d3dcommon.h`, the Direct3D types that `d3d11`, `d3d12` and `d3d_compiler` share.
- [d3d_compiler](Stdlib-d3d_compiler): Bindings to the Direct3D HLSL compiler.
- [dxc_compiler](Stdlib-dxc_compiler): Bindings to the DirectX Shader Compiler.
- [dxgi](Stdlib-dxgi): Bindings to DXGI, the Windows graphics infrastructure for adapters, outputs and swap chains.
- [freetype](Stdlib-freetype): Bindings to FreeType, a font rasterizer.
- [iOS](Stdlib-iOS): Bindings to CoreFoundation on iOS.
- [Linux](Stdlib-Linux): Linux-only types and constants that the shared `POSIX` module lacks: the `input_event` and `EV_`, `KEY_` and `BTN_` declarations of `linux/input.h`, the io_uring records such as `io_uring_sqe` and...
- [macOS](Stdlib-macOS): Bindings to CoreFoundation and the CoreServices file-system events API on macOS.
- [meshoptimizer](Stdlib-meshoptimizer): Bindings to meshoptimizer, a library that prepares triangle meshes for rendering.
- [Metal](Stdlib-Metal): Bindings to Metal, Apple's GPU API.
- [MojoShader](Stdlib-MojoShader): Bindings to MojoShader, a library that translates Direct3D shaders for other graphics APIs.
- [nvidia_aftermath](Stdlib-nvidia_aftermath): Bindings to NVIDIA Nsight Aftermath, which collects GPU crash dumps from Direct3D 11, Direct3D 12 and Vulkan programs.
- [Objective_C](Stdlib-Objective_C): Bindings to the Objective-C runtime and Foundation types such as `NSString`, `NSRect` and `NSAutoreleasePool`, with helpers for describing Jai procedures to it.
- [Objective_C/AppKit](Stdlib-Objective_C-AppKit): AppKit windows, panels and cursors on macOS, as classes to call through `Objective_C`.
- [POSIX](Stdlib-POSIX): Bindings to the POSIX C library: file and directory operations, processes, threads, signals and dynamic loading, using each platform's own declarations.
- [stb_image](Stdlib-stb_image): Bindings to stb_image, a decoder for common image formats.
- [stb_image_resize](Stdlib-stb_image_resize): Bindings to stb_image_resize, which scales images.
- [stb_image_write](Stdlib-stb_image_write): Bindings to stb_image_write, an encoder that writes images to files or through a callback.
- [Toolchains/Android](Stdlib-Toolchains-Android): The target triple and NDK folders a build for Android hands to clang: the procedures of [Android/Toolchain] that public code imports under this name.
- [Toolchains/iOS](Stdlib-Toolchains-iOS): The target triple and SDK a build for iOS, or its simulator, hands to clang.
- [Toolchains/macOS](Stdlib-Toolchains-macOS): The target triple and SDK a build for macOS hands to clang.
- [Vulkan](Stdlib-Vulkan): Bindings to the Vulkan graphics API: the core types, constants and procedures from the system's Vulkan library.
- [Wasi_Numeric_Runtime](Stdlib-Wasi_Numeric_Runtime): C numeric conversion support for the compiler's WASI command runtime.
- [Windows](Stdlib-Windows): Bindings to the Win32 API: kernel32, user32, gdi32 and other system libraries, with their types and constants.
- [Windows_Registry](Stdlib-Windows_Registry): The Windows registry functions and their constants are part of the `Windows` module, generated from `winreg.h`: `RegOpenKeyExW`, `RegGetValueA`, `KEY_READ`, `RRF_RT_REG_SZ`, `HKEY_CURRENT_USER` and...
- [Windows_Resources](Stdlib-Windows_Resources): Windows executable resources and toolchain discovery: set an icon, embed an application manifest, build a GUI program without a console, and find the Windows SDK and the Visual C++ tools.
- [Windows_Utf8](Stdlib-Windows_Utf8): Converts between UTF-8 strings and the UTF-16 strings Windows APIs take.
- [X11](Stdlib-X11): Bindings to Xlib, the X Window System client library, with helpers for windows, clipboard data, drag and drop, and message boxes.

## Extensions: Core

- [Extensions/Variant](Stdlib-Extensions-Variant): A tagged union.

## Extensions: Math and numbers

- [Extensions/Color](Stdlib-Extensions-Color): Colors for games and graphics: typed color spaces, exact sRGB conversion, perceptual mixing and alpha compositing.
- [Extensions/Ease](Stdlib-Extensions-Ease): Easing curves, tweens, smoothing and springs for animation, UI and game feel.
- [Extensions/Geometry](Stdlib-Extensions-Geometry): Shapes and the questions games ask about them: does this ray hit that box, do these two things touch, what is the nearest point, is it inside the camera's view.
- [Extensions/Linear](Stdlib-Extensions-Linear): Vectors, matrices, quaternions and affine transforms for games and graphics: positions, directions, colors, cameras and object placement.
- [Extensions/Noise](Stdlib-Extensions-Noise): Seeded, deterministic noise for procedural content: terrain, clouds, marble, stone cells, random offsets.
- [Extensions/Pack](Stdlib-Extensions-Pack): Compact encodings for vertex data, textures and network messages: half floats, normalized integers, packed color formats, unit vectors in 16 to 32 bits, rotations in 32 bits, and a bit packer for...
- [Extensions/SIMD](Stdlib-Extensions-SIMD): Portable fixed-width vectors.
- [Extensions/Spatial](Stdlib-Extensions-Spatial): Finding the things near a point, inside a box or camera view, or along a ray, without testing every one.

## Extensions: Memory and allocators

- [Extensions/Frame_Arena](Stdlib-Extensions-Frame_Arena): Arenas for per-frame data: a fixed block of memory that allocation walks through and `reset` rewinds.
- [Extensions/Mimalloc](Stdlib-Extensions-Mimalloc): mimalloc as a `context.allocator`.
- [Extensions/Stack_Allocator](Stdlib-Extensions-Stack_Allocator): A last-in, first-out allocator over a fixed block of memory.
- [Extensions/Tlsf](Stdlib-Extensions-Tlsf): A two-level segregated fit allocator: allocation and free take constant time, whatever the pool holds.

## Extensions: Data structures and sorting

- [Extensions/Hash_Map](Stdlib-Extensions-Hash_Map): An opt-in hash map that probes sixteen slots at a time.

## Extensions: Text and formats

- [Extensions/Byte_Search](Stdlib-Extensions-Byte_Search): Fast searches for bytes and substrings, with vector instructions.
- [Extensions/Csv](Stdlib-Extensions-Csv): Reads and writes CSV with explicit limits.
- [Extensions/Jai_Format](Stdlib-Extensions-Jai_Format): A source formatter for Jai: indentation, spacing, brace placement and blank lines.
- [Extensions/Json](Stdlib-Extensions-Json): JSON to and from your own types.
- [Extensions/Protobuf](Stdlib-Extensions-Protobuf): Protobuf messages generated by Extensions/Protobuf/Schema, in binary and proto3 JSON.
- [Extensions/Protobuf/Schema](Stdlib-Extensions-Protobuf-Schema): Compile-time protobuf schema graphs, or call protobuf_generate to obtain Jai source.
- [Extensions/Regex](Stdlib-Extensions-Regex): Regular expressions with full Unicode support, whose patterns can be compiled while your program compiles.
- [Extensions/String_Literal](Stdlib-Extensions-String_Literal): Where a byte of a string literal's value sits in the source.
- [Extensions/Text_Buffer](Stdlib-Extensions-Text_Buffer): An editable UTF-8 text buffer with undo, for editors.
- [Extensions/Time](Stdlib-Extensions-Time): Exact instants, civil values, explicit zones and calendar-aware spans.
- [Extensions/Toml](Stdlib-Extensions-Toml): General TOML 1.1 values, parsing and semantic writing.
- [Extensions/Unicode_Text](Stdlib-Extensions-Unicode_Text): Unicode normalization and text boundaries (UCD 17.0.0).
- [Extensions/Utf8](Stdlib-Extensions-Utf8): Strict UTF-8 decoding, encoding and validation that never allocate.
- [Extensions/Uuid](Stdlib-Extensions-Uuid): UUIDs as defined by RFC 9562: parsing, formatting, comparing and generating versions 3, 4, 5 and 7.
- [Extensions/Vt](Stdlib-Extensions-Vt): A sans-IO parser for terminal output: the DEC ANSI state machine behind escape sequences.
- [Extensions/Web](Stdlib-Extensions-Web): Compile-time HTML components and a concurrent static-site writer.

## Extensions: Files and OS

- [Extensions/Args](Stdlib-Extensions-Args): Command-line parsing from a struct: each field is an option, notes like `@short=c` refine it.
- [Extensions/Assets](Stdlib-Extensions-Assets): Load a file a program ships with (a texture, a sound, a level) by a relative path, from disk natively and over fetch() in the browser playground.
- [Extensions/Directory_List](Stdlib-Extensions-Directory_List): Listing a folder as sorted, relative paths, with a way to stop early and a reason when it fails.
- [Extensions/Environment](Stdlib-Extensions-Environment): Reading the variables the program was started with.
- [Extensions/File_Map](Stdlib-Extensions-File_Map): Releasing a file that `File`'s `map_entire_file_start` returned.
- [Extensions/File_Ops](Stdlib-Extensions-File_Ops): File operations that `File` leaves out: cutting a file to a length, forcing its bytes to the device, and replacing a file by renaming another over it.
- [Extensions/Pty](Stdlib-Extensions-Pty): Nonblocking pseudoterminal sessions for macOS and Linux.
- [Extensions/Simple_Package](Stdlib-Extensions-Simple_Package): Releasing a package that `Simple_Package` read.

## Extensions: Threads and concurrency

- [Extensions/Io](Stdlib-Extensions-Io): Fibers and non-blocking IO.
- [Extensions/Io_Uring](Stdlib-Extensions-Io_Uring): Linux's io_uring interface, as thin as the kernel makes it.

## Extensions: Networking

- [Extensions/Grpc](Stdlib-Extensions-Grpc): gRPC identity/gzip message framing, metadata and canonical status codecs, plus native TLS HTTP/2 client/server calls with typed Protobuf message helpers.
- [Extensions/Http](Stdlib-Extensions-Http): HTTP for fibers: a server, a client, in-memory test tools, and the message codecs under them.
- [Extensions/Postgres](Stdlib-Extensions-Postgres): A PostgreSQL client over Io fibers.
- [Extensions/Tls](Stdlib-Extensions-Tls): TLS 1.2 and 1.3 over Io readers and writers, on a bundled mbedTLS.
- [Extensions/WebSocket](Stdlib-Extensions-WebSocket): WebSocket (RFC 6455) framing and messages with bounded permessage-deflate (RFC 7692), plus a connection type for servers (`ws_upgrade`) and clients (`ws_connect`).

## Extensions: Graphics and windows

- [Extensions/Android_App](Stdlib-Extensions-Android_App): What an Android app written as one native activity needs from the system: the entry point the system calls, waiting for the app's window, reading the files it shipped as assets, and writing to the...
- [Extensions/Desktop](Stdlib-Extensions-Desktop): Native menus, file dialogs and opt-in text services for desktop windows.
- [Extensions/Gltf](Stdlib-Extensions-Gltf): Loads, validates and writes glTF 2.0 assets (JSON text or binary GLB) within explicit limits.
- [Extensions/Image](Stdlib-Extensions-Image): Decodes, encodes and transforms raster images (PNG, JPEG, QOI, BMP and PNM) in plain Jai, on every target including wasm.
- [Extensions/Raylib](Stdlib-Extensions-Raylib): Bindings to raylib 6.2, a small library for windows, 2D and 3D drawing, input and audio, on macOS, Linux and Windows (x64 and arm64).
- [Extensions/SDL3](Stdlib-Extensions-SDL3): Bindings to SDL3 3.4.18 for windows, input, audio and the GPU API, on macOS, Linux and Windows (x64 and arm64).
- [Extensions/UI](Stdlib-Extensions-UI): A native user interface library for jaic programs.
- [Extensions/WebGPU](Stdlib-Extensions-WebGPU): WebGPU through the standard C API (`webgpu.h`).

## Extensions: Audio and video

- [Extensions/Audio_Device](Stdlib-Extensions-Audio_Device): Plays an [Audio_Output](jaidoc:Extensions/Audio_Output/Audio_Output) on the system's default audio device, through SDL3's audio streams.
- [Extensions/Audio_Output](Stdlib-Extensions-Audio_Output): Audio output with a producer callback or a ring buffer, and pause and seek that take effect at once.
- [Extensions/Audio_Stream](Stdlib-Extensions-Audio_Stream): Bounded, seekable decoding of WAV PCM/IMA ADPCM and Ogg Vorbis files.

## Extensions: Compression and hashing

- [Extensions/Archive](Stdlib-Extensions-Archive): Reads and writes ZIP and TAR archives within explicit size limits.
- [Extensions/Deflate](Stdlib-Extensions-Deflate): DEFLATE compression (RFC 1951) with its zlib (RFC 1950) and gzip (RFC 1952) wrappers.
- [Extensions/Md5](Stdlib-Extensions-Md5): MD5 (RFC 1321) with a raw 16-byte digest and an incremental interface.
- [Extensions/Meow_Portable](Stdlib-Extensions-Meow_Portable): Portable byte-oriented Meow hash for targets without AES-NI.

## Extensions: Debugging, profiling and testing

- [Extensions/Fuzz](Stdlib-Extensions-Fuzz): Builds random arguments from a type's layout and runs fuzz cases over them.
- [Extensions/Iprof_Trace](Stdlib-Extensions-Iprof_Trace): Optional, single-threaded Iprof timeline recording and a portable binary trace format.
- [Extensions/Iprof_Trace/observer](Stdlib-Extensions-Iprof_Trace-observer): Internal bridge between Iprof and its optional timeline recorder.
- [Extensions/Testing](Stdlib-Extensions-Testing): A test framework.
- [Extensions/Testing/Discovery](Stdlib-Extensions-Testing-Discovery): The metaprogram plugin behind `jacket test`: `jaic tests.jai +Extensions/Testing/Discovery`.

## Extensions: Compiler and metaprogramming

- [Extensions/Build_Profile](Stdlib-Extensions-Build_Profile): The build's settings (the profile `jacket build --release` chose, or jaic's own flags) and the procedures a build program needs...
- [Extensions/Build_Settings](Stdlib-Extensions-Build_Settings): The build's settings (the profile `jacket build --release` chose, or jaic's own flags) and the procedures that put them into `Build_Options`.
- [Extensions/Member_Overlays](Stdlib-Extensions-Member_Overlays): Extra members for the records that Bindings_Generator writes.
- [Extensions/Service](Stdlib-Extensions-Service): Compile-time services.

## Extensions: Platform bindings

- [Extensions/Wasi_Runtime](Stdlib-Extensions-Wasi_Runtime): What a wasm program needs to run as a WASI command (node, wasmtime and the like). jaic adds it to `jaic -os wasm` programs and to workspaces whose LLVM triple names WASI; a program that brings its...

## Extensions: Embedded and bare metal

- [Extensions/Embedded](Stdlib-Extensions-Embedded): Freestanding programs: no operating system, no libc, no heap unless a board provides one (`OS == .NONE`).
- [Extensions/Embedded/Boards/Arduino_Uno](Stdlib-Extensions-Embedded-Boards-Arduino_Uno): The Arduino Uno: an ATmega328P (8-bit AVR, 2-byte pointers) as QEMU models it (`qemu-system-avr -M uno`): 32 KiB of flash that holds code and the initial values of data, and 2 KiB of RAM at data...
- [Extensions/Embedded/Boards/Mps2_An386](Stdlib-Extensions-Embedded-Boards-Mps2_An386): Arm's MPS2 FPGA board with the AN386 image (a Cortex-M4F), as QEMU models it (`qemu-system-arm -M mps2-an386`): 4 MiB of code memory at 0x0000_0000, which the core boots from, and 4 MiB of RAM at...
- [Extensions/Embedded/Boards/Mps2_An505](Stdlib-Extensions-Embedded-Boards-Mps2_An505): Arm's MPS2 FPGA board with the AN505 image (a Cortex-M33 with TrustZone), as QEMU models it (`qemu-system-arm -M mps2-an505`).
- [Extensions/Embedded/Boards/Qemu_Virt_Aarch64](Stdlib-Extensions-Embedded-Boards-Qemu_Virt_Aarch64): QEMU's `virt` machine with an AArch64 core (`qemu-system-aarch64 -M virt`): 64 MiB of RAM at 0x4000_0000, and ARM semihosting for the console and the exit code, so it needs no device drivers and a...
