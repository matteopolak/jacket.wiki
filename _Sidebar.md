[Home](Home)

### [Learn](Learn)

- [Installation and a first program](Learn-Installation-and-a-first-program)
- [Basics](Learn-Basics)
- [Procedures and multiple results](Learn-Procedures-and-multiple-results)
- [Switches, loops and defer](Learn-Switches-loops-and-defer)
- [Structs, enums and unions](Learn-Structs-enums-and-unions)
- [Arrays and strings](Learn-Arrays-and-strings)
- [The context and allocators](Learn-The-context-and-allocators)
- [Polymorphism](Learn-Polymorphism)
- [Files and modules](Learn-Files-and-modules)
- [Running code while compiling](Learn-Running-code-while-compiling)
- [Macros and custom iteration](Learn-Macros-and-custom-iteration)
- [Type info and generated code](Learn-Type-info-and-generated-code)
- [Metaprograms](Learn-Metaprograms)
- [Build programs](Learn-Build-programs)
- [Projects](Learn-Projects)
- [Dependencies](Learn-Dependencies)
- [Testing](Learn-Testing)
- [Benchmarking](Learn-Benchmarking)
- [Documenting a library](Learn-Documenting-a-library)
- [Memory safety and the linter](Learn-Memory-safety-and-the-linter)
- [Build profiles and the output folder](Learn-Build-profiles)
- [Build recipes](Learn-Build-recipes)
- [Other targets](Learn-Other-targets)

### [Specification](Specification)

<details>
<summary>Indexes</summary>

- [Keyword index](Specification-Keyword-index)
- [Directive index](Specification-Directive-index)
- [Operator index](Specification-Operator-index)
- [Symbol index](Specification-Symbol-index)

</details>

<details>
<summary>Basic concepts</summary>

- [Lexical structure](Specification-Lexical-structure)
- [Variable declarations](Specification-Variable-declarations)
- [Constants](Specification-Constants)
- [Initialization](Specification-Initialization)
- [Scopes and identifiers](Specification-Scopes-and-identifiers)
- [Scope export and visibility](Specification-Scope-export-and-visibility)
- [using](Specification-using)
- [Errors and diagnostics](Specification-Errors-and-diagnostics)

</details>

<details>
<summary>Types</summary>

- [Types](Specification-Types)
- [Pointers](Specification-Pointers)
- [Arrays and slices](Specification-Arrays-and-slices)
- [Strings](Specification-Strings)
- [Enums](Specification-Enums)
- [Unions and tagged unions](Specification-Unions-and-tagged-unions)
- [Casts and conversions](Specification-Casts-and-conversions)
- [Type inference](Specification-Type-inference)
- [Type information and reflection](Specification-Type-information-and-reflection)

</details>

<details>
<summary>Structs</summary>

- [Structs](Specification-Structs)
- [Struct members and access](Specification-Struct-members-and-access)
- [Struct literals and initialization](Specification-Struct-literals-and-initialization)
- [Struct layout and data layout](Specification-Struct-layout-and-data-layout)
- [Constructors and destructors](Specification-Constructors-and-destructors)

</details>

<details>
<summary>Expressions and operators</summary>

- [Operators and expressions](Specification-Operators-and-expressions)
- [Operator precedence](Specification-Operator-precedence)
- [Comparison and assignment](Specification-Comparison-and-assignment)
- [Bitwise operators and shifts](Specification-Bitwise-operators-and-shifts)
- [Operator overloading](Specification-Operator-overloading)
- [or_else and or_return](Specification-or_else-and-or_return)

</details>

<details>
<summary>Statements and control flow</summary>

- [Control flow](Specification-Control-flow)
- [for loops and for_expansion](Specification-for-loops-and-for_expansion)
- [for_expansion and iterator macros](Specification-for_expansion-and-iterator-macros)
- [defer](Specification-defer)

</details>

<details>
<summary>Procedures</summary>

- [Procedures](Specification-Procedures)
- [Procedure declarations and bodies](Specification-Procedure-declarations-and-bodies)
- [Procedure calls](Specification-Procedure-calls)
- [Procedure types and values](Specification-Procedure-types-and-values)
- [Parameters and arguments](Specification-Parameters-and-arguments)
- [Default, named and optional arguments](Specification-Default-named-and-optional-arguments)
- [Variadic arguments](Specification-Variadic-arguments)
- [Return values](Specification-Return-values)
- [Lambdas and nested procedures](Specification-Lambdas-and-nested-procedures)
- [Inlining](Specification-Inlining)
- [Procedure overloading](Specification-Procedure-overloading)
- [The program entry point](Specification-The-program-entry-point)

</details>

<details>
<summary>Context and memory</summary>

- [The context](Specification-The-context)
- [Allocators and temporary storage](Specification-Allocators-and-temporary-storage)

</details>

<details>
<summary>Polymorphism</summary>

- [Polymorphic procedures](Specification-Polymorphic-procedures)
- [Polymorphic types and variables](Specification-Polymorphic-types-and-variables)
- [Polymorphic parameters](Specification-Polymorphic-parameters)
- [Polymorphic functions](Specification-Polymorphic-functions)
- [Polymorphic structs](Specification-Polymorphic-structs)
- [How polymorphic calls are matched](Specification-How-polymorphic-calls-are-matched)
- [#modify](Specification-modify)
- [Baking arguments](Specification-Baking-arguments)

</details>

<details>
<summary>Macros and code</summary>

- [Macros](Specification-Macros)
- [Macro declarations, parameters and calls](Specification-Macro-declarations-parameters-and-calls)
- [Macro expansion and scope](Specification-Macro-expansion-and-scope)
- [Scope values and #scope_* directives](Specification-Scope-values-and-scope_-directives)
- [Backticks](Specification-Backticks)
- [Code values and #code](Specification-Code-values-and-code)
- [Syntax trees and code nodes](Specification-Syntax-trees-and-code-nodes)

</details>

<details>
<summary>Compile-time execution and metaprogramming</summary>

- [Compile-time execution](Specification-Compile-time-execution)
- [Compile-time procedures](Specification-Compile-time-procedures)
- [Directives and notes](Specification-Directives-and-notes)
- [#run](Specification-run)
- [#insert and body text](Specification-insert-and-body-text)
- [Static if](Specification-Static-if)
- [The metaprogram](Specification-The-metaprogram)
- [Compilation model and the default metaprogram](Specification-Compilation-model-and-the-default-metaprogram)
- [The Compiler module interface](Specification-The-Compiler-module-interface)
- [Plugins and test runners](Specification-Plugins-and-test-runners)
- [The compiler message loop](Specification-The-compiler-message-loop)
- [Workspaces](Specification-Workspaces)

</details>

<details>
<summary>Modules and building</summary>

- [Imports, loads and file scopes](Specification-Imports-loads-and-file-scopes)
- [The build system](Specification-The-build-system)
- [Targets and platforms](Specification-Targets-and-platforms)
- [Linking and libraries](Specification-Linking-and-libraries)

</details>

<details>
<summary>Foreign code and low-level</summary>

- [Foreign procedures and C calls](Specification-Foreign-procedures-and-C-calls)
- [Intrinsics, atomics and assembly](Specification-Intrinsics-atomics-and-assembly)

</details>

### [Tools](Tools)

**The toolchain**

- [Features](Tools-Features)
- [Install](Tools-Install)
- [Prerequisites](Tools-Prerequisites)
- [jacket](Tools-jacket)
- [jaic command line](Tools-jaic-command-line)
- [Diagnostics](Tools-Diagnostics)
- [jacket test](Tools-jacket-test)
- [jacket bench](Tools-jacket-bench)
- [jacket doc](Tools-jacket-doc)
- [jacket migrate](Tools-jacket-migrate)
- [Dependencies](Tools-Dependencies)
- [Build profiles](Tools-Build-profiles)
- [Build profiles in a metaprogram](Tools-Build-profiles-in-a-metaprogram)
- [Output folder](Tools-Output-folder)
- [Update notice](Tools-Update-notice)
- [Playground](Tools-Playground)

**Targets**

- [Targets](Tools-Targets)
- [Windows](Tools-Windows)
- [Android](Tools-Android)
- [Steam Deck](Tools-Steam-Deck)
- [WebAssembly](Tools-WebAssembly)
- [Embedded](Tools-Embedded)
- [Toolchain discovery](Tools-Toolchain-discovery)
- [Sanitizers](Tools-Sanitizers)
- [Debug information](Tools-Debug-information)
- [Debugger visualizers](Tools-Debugger-visualizers)

**Formatting and linting**

- [jaifmt](Tools-jaifmt)
- [Format rules](Tools-Format-rules)
- [jailint](Tools-jailint)
- [Lint rules](Tools-Lint-rules)

**Editors**

- [Language server](Tools-Language-server)
- [VS Code](Tools-VS-Code)
- [Neovim](Tools-Neovim)
- [Emacs](Tools-Emacs)
- [Zed](Tools-Zed)
- [Workspace trust](Tools-Workspace-trust)
- [jacket.toml in the editor](Tools-jacket.toml-in-the-editor)

**Reference**

- [Command-line reference](Tools-Command-line-reference)
- [Environment variables](Tools-Environment-variables)
- [Community chat](Tools-Community-chat)

### [Standard library](Standard-library)

**Standard library**

<details>
<summary>Core (9)</summary>

- [Basic](Stdlib-Basic)
- [Deep_Copy](Stdlib-Deep_Copy)
- [prelude](Stdlib-prelude)
- [Reflection](Stdlib-Reflection)
- [Relative_Pointers](Stdlib-Relative_Pointers)
- [Remap_Context](Stdlib-Remap_Context)
- [Runtime_Support](Stdlib-Runtime_Support)
- [Runtime_Support_Crash_Handler](Stdlib-Runtime_Support_Crash_Handler)
- [Soa](Stdlib-Soa)

</details>

<details>
<summary>Math and numbers (8)</summary>

- [Bit_Operations](Stdlib-Bit_Operations)
- [Color_Interpolation](Stdlib-Color_Interpolation)
- [Float16](Stdlib-Float16)
- [Math](Stdlib-Math)
- [PCG](Stdlib-PCG)
- [Random](Stdlib-Random)
- [Sloppy_Math](Stdlib-Sloppy_Math)
- [Srgb](Stdlib-Srgb)

</details>

<details>
<summary>Memory and allocators (7)</summary>

- [Default_Allocator](Stdlib-Default_Allocator)
- [Flat_Pool](Stdlib-Flat_Pool)
- [Memory](Stdlib-Memory)
- [Overwriting_Allocator](Stdlib-Overwriting_Allocator)
- [Pool](Stdlib-Pool)
- [rpmalloc](Stdlib-rpmalloc)
- [Unmapping_Allocator](Stdlib-Unmapping_Allocator)

</details>

<details>
<summary>Data structures and sorting (6)</summary>

- [Bit_Array](Stdlib-Bit_Array)
- [Bucket_Array](Stdlib-Bucket_Array)
- [Hash_Table](Stdlib-Hash_Table)
- [IntroSort](Stdlib-IntroSort)
- [Sort](Stdlib-Sort)
- [Xar](Stdlib-Xar)

</details>

<details>
<summary>Text and formats (6)</summary>

- [Base64](Stdlib-Base64)
- [Print_Color](Stdlib-Print_Color)
- [String](Stdlib-String)
- [Subtitles](Stdlib-Subtitles)
- [Text_File_Handler](Stdlib-Text_File_Handler)
- [Unicode](Stdlib-Unicode)

</details>

<details>
<summary>Files and OS (8)</summary>

- [Clipboard](Stdlib-Clipboard)
- [Command_Line](Stdlib-Command_Line)
- [File](Stdlib-File)
- [File_Utilities](Stdlib-File_Utilities)
- [File_Watcher](Stdlib-File_Watcher)
- [Process](Stdlib-Process)
- [Simple_Package](Stdlib-Simple_Package)
- [System](Stdlib-System)

</details>

<details>
<summary>Threads and concurrency (3)</summary>

- [Atomics](Stdlib-Atomics)
- [Shared_Memory_Channel](Stdlib-Shared_Memory_Channel)
- [Thread](Stdlib-Thread)

</details>

<details>
<summary>Networking (3)</summary>

- [Curl](Stdlib-Curl)
- [Mail](Stdlib-Mail)
- [Socket](Stdlib-Socket)

</details>

<details>
<summary>Graphics and windows (14)</summary>

- [Gamepad](Stdlib-Gamepad)
- [Gamepad/SDL_Input_Map](Stdlib-Gamepad-SDL_Input_Map)
- [GetRect](Stdlib-GetRect)
- [GetRect_LeftHanded](Stdlib-GetRect_LeftHanded)
- [GL](Stdlib-GL)
- [Ico_File](Stdlib-Ico_File)
- [Icon](Stdlib-Icon)
- [ImGui](Stdlib-ImGui)
- [Input](Stdlib-Input)
- [Keymap](Stdlib-Keymap)
- [SDL](Stdlib-SDL)
- [Simp](Stdlib-Simp)
- [Window_Creation](Stdlib-Window_Creation)
- [Window_Type](Stdlib-Window_Type)

</details>

<details>
<summary>Audio and video (5)</summary>

- [Adpcm](Stdlib-Adpcm)
- [pl_mpeg](Stdlib-pl_mpeg)
- [Sound_Player](Stdlib-Sound_Player)
- [stb_vorbis](Stdlib-stb_vorbis)
- [Wav_File](Stdlib-Wav_File)

</details>

<details>
<summary>Compression and hashing (5)</summary>

- [Hash](Stdlib-Hash)
- [lz4](Stdlib-lz4)
- [md5](Stdlib-md5)
- [meow_hash](Stdlib-meow_hash)
- [xxHash](Stdlib-xxHash)

</details>

<details>
<summary>Debugging, profiling and testing (6)</summary>

- [Debug](Stdlib-Debug)
- [Debug_Info](Stdlib-Debug_Info)
- [Iprof](Stdlib-Iprof)
- [Print_Vars](Stdlib-Print_Vars)
- [Protocol_For_Memory_Visualization](Stdlib-Protocol_For_Memory_Visualization)
- [Treemap](Stdlib-Treemap)

</details>

<details>
<summary>Compiler and metaprogramming (16)</summary>

- [Autorun](Stdlib-Autorun)
- [Bindings_Generator](Stdlib-Bindings_Generator)
- [BuildCpp](Stdlib-BuildCpp)
- [Check](Stdlib-Check)
- [Code_Visit](Stdlib-Code_Visit)
- [Codex](Stdlib-Codex)
- [Compiler](Stdlib-Compiler)
- [Default_Metaprogram](Stdlib-Default_Metaprogram)
- [executable_formats](Stdlib-executable_formats)
- [Jai_Lexer](Stdlib-Jai_Lexer)
- [linux_build](Stdlib-linux_build)
- [Machine_X64](Stdlib-Machine_X64)
- [MacOS_Bundler](Stdlib-MacOS_Bundler)
- [Metaprogram_Plugins](Stdlib-Metaprogram_Plugins)
- [Program_Print](Stdlib-Program_Print)
- [Project_Generator](Stdlib-Project_Generator)

</details>

<details>
<summary>Platform bindings (37)</summary>

- [Android](Stdlib-Android)
- [Android/AAudio](Stdlib-Android-AAudio)
- [Android/EGL](Stdlib-Android-EGL)
- [Android/GLES](Stdlib-Android-GLES)
- [Android/Toolchain](Stdlib-Android-Toolchain)
- [d3d11](Stdlib-d3d11)
- [d3d11_shader](Stdlib-d3d11_shader)
- [d3d12](Stdlib-d3d12)
- [d3d12_shader](Stdlib-d3d12_shader)
- [d3d_common](Stdlib-d3d_common)
- [d3d_compiler](Stdlib-d3d_compiler)
- [dxc_compiler](Stdlib-dxc_compiler)
- [dxgi](Stdlib-dxgi)
- [freetype](Stdlib-freetype)
- [harfbuzz](Stdlib-harfbuzz)
- [iOS](Stdlib-iOS)
- [Linux](Stdlib-Linux)
- [macOS](Stdlib-macOS)
- [meshoptimizer](Stdlib-meshoptimizer)
- [Metal](Stdlib-Metal)
- [MojoShader](Stdlib-MojoShader)
- [nvidia_aftermath](Stdlib-nvidia_aftermath)
- [Objective_C](Stdlib-Objective_C)
- [Objective_C/AppKit](Stdlib-Objective_C-AppKit)
- [POSIX](Stdlib-POSIX)
- [stb_image](Stdlib-stb_image)
- [stb_image_resize](Stdlib-stb_image_resize)
- [stb_image_write](Stdlib-stb_image_write)
- [Toolchains/Android](Stdlib-Toolchains-Android)
- [Toolchains/iOS](Stdlib-Toolchains-iOS)
- [Toolchains/macOS](Stdlib-Toolchains-macOS)
- [Vulkan](Stdlib-Vulkan)
- [Windows](Stdlib-Windows)
- [Windows_Registry](Stdlib-Windows_Registry)
- [Windows_Resources](Stdlib-Windows_Resources)
- [Windows_Utf8](Stdlib-Windows_Utf8)
- [X11](Stdlib-X11)

</details>

**Extensions**

<details>
<summary>Core (1)</summary>

- [Extensions/Variant](Stdlib-Extensions-Variant)

</details>

<details>
<summary>Math and numbers (8)</summary>

- [Extensions/Color](Stdlib-Extensions-Color)
- [Extensions/Ease](Stdlib-Extensions-Ease)
- [Extensions/Geometry](Stdlib-Extensions-Geometry)
- [Extensions/Linear](Stdlib-Extensions-Linear)
- [Extensions/Noise](Stdlib-Extensions-Noise)
- [Extensions/Pack](Stdlib-Extensions-Pack)
- [Extensions/SIMD](Stdlib-Extensions-SIMD)
- [Extensions/Spatial](Stdlib-Extensions-Spatial)

</details>

<details>
<summary>Memory and allocators (1)</summary>

- [Extensions/Allocators](Stdlib-Extensions-Allocators)

</details>

<details>
<summary>Data structures and sorting (2)</summary>

- [Extensions/Hash_Map](Stdlib-Extensions-Hash_Map)
- [Extensions/Radix_Sort](Stdlib-Extensions-Radix_Sort)

</details>

<details>
<summary>Text and formats (16)</summary>

- [Extensions/Csv](Stdlib-Extensions-Csv)
- [Extensions/Font](Stdlib-Extensions-Font)
- [Extensions/Jai_Format](Stdlib-Extensions-Jai_Format)
- [Extensions/Json](Stdlib-Extensions-Json)
- [Extensions/Protobuf](Stdlib-Extensions-Protobuf)
- [Extensions/Protobuf/Schema](Stdlib-Extensions-Protobuf-Schema)
- [Extensions/Regex](Stdlib-Extensions-Regex)
- [Extensions/String_Literal](Stdlib-Extensions-String_Literal)
- [Extensions/Text](Stdlib-Extensions-Text)
- [Extensions/Text_Buffer](Stdlib-Extensions-Text_Buffer)
- [Extensions/Time](Stdlib-Extensions-Time)
- [Extensions/Toml](Stdlib-Extensions-Toml)
- [Extensions/Unicode](Stdlib-Extensions-Unicode)
- [Extensions/Uuid](Stdlib-Extensions-Uuid)
- [Extensions/Vt](Stdlib-Extensions-Vt)
- [Extensions/Web](Stdlib-Extensions-Web)

</details>

<details>
<summary>Files and OS (5)</summary>

- [Extensions/Args](Stdlib-Extensions-Args)
- [Extensions/Assets](Stdlib-Extensions-Assets)
- [Extensions/File](Stdlib-Extensions-File)
- [Extensions/System](Stdlib-Extensions-System)
- [Extensions/Terminal](Stdlib-Extensions-Terminal)

</details>

<details>
<summary>Threads and concurrency (2)</summary>

- [Extensions/Io](Stdlib-Extensions-Io)
- [Extensions/Io_Uring](Stdlib-Extensions-Io_Uring)

</details>

<details>
<summary>Networking (6)</summary>

- [Extensions/Grpc](Stdlib-Extensions-Grpc)
- [Extensions/Http](Stdlib-Extensions-Http)
- [Extensions/Postgres](Stdlib-Extensions-Postgres)
- [Extensions/Tls](Stdlib-Extensions-Tls)
- [Extensions/Udp](Stdlib-Extensions-Udp)
- [Extensions/WebSocket](Stdlib-Extensions-WebSocket)

</details>

<details>
<summary>Graphics and windows (9)</summary>

- [Extensions/Android_App](Stdlib-Extensions-Android_App)
- [Extensions/Desktop](Stdlib-Extensions-Desktop)
- [Extensions/Gltf](Stdlib-Extensions-Gltf)
- [Extensions/Image](Stdlib-Extensions-Image)
- [Extensions/iOS_App](Stdlib-Extensions-iOS_App)
- [Extensions/Raylib](Stdlib-Extensions-Raylib)
- [Extensions/SDL3](Stdlib-Extensions-SDL3)
- [Extensions/UI](Stdlib-Extensions-UI)
- [Extensions/WebGPU](Stdlib-Extensions-WebGPU)

</details>

<details>
<summary>Audio and video (1)</summary>

- [Extensions/Audio](Stdlib-Extensions-Audio)

</details>

<details>
<summary>Compression and hashing (3)</summary>

- [Extensions/Archive](Stdlib-Extensions-Archive)
- [Extensions/Deflate](Stdlib-Extensions-Deflate)
- [Extensions/Digest](Stdlib-Extensions-Digest)

</details>

<details>
<summary>Debugging, profiling and testing (5)</summary>

- [Extensions/Fuzz](Stdlib-Extensions-Fuzz)
- [Extensions/Iprof_Trace](Stdlib-Extensions-Iprof_Trace)
- [Extensions/Iprof_Trace/observer](Stdlib-Extensions-Iprof_Trace-observer)
- [Extensions/Testing](Stdlib-Extensions-Testing)
- [Extensions/Testing/Discovery](Stdlib-Extensions-Testing-Discovery)

</details>

<details>
<summary>Compiler and metaprogramming (2)</summary>

- [Extensions/Build_Profile](Stdlib-Extensions-Build_Profile)
- [Extensions/Service](Stdlib-Extensions-Service)

</details>

<details>
<summary>Embedded and bare metal (5)</summary>

- [Extensions/Embedded](Stdlib-Extensions-Embedded)
- [Extensions/Embedded/Boards/Arduino_Uno](Stdlib-Extensions-Embedded-Boards-Arduino_Uno)
- [Extensions/Embedded/Boards/Mps2_An386](Stdlib-Extensions-Embedded-Boards-Mps2_An386)
- [Extensions/Embedded/Boards/Mps2_An505](Stdlib-Extensions-Embedded-Boards-Mps2_An505)
- [Extensions/Embedded/Boards/Qemu_Virt_Aarch64](Stdlib-Extensions-Embedded-Boards-Qemu_Virt_Aarch64)

</details>

### Reports

- [Benchmarks](Benchmarks)
- [Scheduled checks](Scheduled-checks)
