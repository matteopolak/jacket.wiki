# The playground

The playground at https://jacket.matteopolak.com/playground compiles and runs Jai in your browser. The compiler, the interpreter, the formatter and the language server run in WebAssembly on your machine, with the whole standard library included, so `#import "Basic"` works and nothing is sent to a server.

The documentation site uses the same engine: every example in a doc comment and in the [book](Learn) has a Run button, and the playground's example list opens complete programs.

## What a program can do

- It runs under the interpreter with the target set to WebAssembly (`OS == .WASM`).
- It reads files from its own workspace and from the standard library. Writes go to memory and last for one run.
- There is no real clock: time advances by one microsecond per call, and sleeps return at once.
- Threads take turns on one host thread, so a busy wait must poll (an atomic read, `pause` or `sched_yield`).
- Programs that load assets use [`load_asset`](https://github.com/matteopolak/jacket/blob/main/docs/extensions/assets.md), which fetches them over the network.
- [WebGPU](https://github.com/matteopolak/jacket/blob/main/docs/extensions/webgpu.md) programs draw on the page's canvas.
- A foreign procedure the page does not provide fails with ``foreign procedure `x` is not available here``.
- Processes, sockets, native windows and native libraries are not available.
- A step budget stops a program that runs too long instead of freezing the page.

## Formatting and editing

The Format button runs [`jaifmt`](Tools-jaifmt), and the editor gets diagnostics, hover, completion and the rest of the [language server](Tools-Language-server).

## Hosting the engine yourself

The bundle, its JavaScript API and its release packaging are described in [the browser bundle](https://github.com/matteopolak/jacket/blob/main/docs/maintainers/browser-bundle.md).

---

Generated from [`docs/tools/playground.md`](https://github.com/matteopolak/jacket/blob/main/docs/tools/playground.md).
