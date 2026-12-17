# Tools

`jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests, benchmarks and documentation. Each page lists a command's flags from its own `--help`.

## The toolchain

- [Features](Tools-Features): What jaic, its standard library and its tools support, and what is still missing.
- [Prerequisites](Tools-Prerequisites): The programs and folders that `jacket`, `jaic`, `jaifmt`, `jailint` and `jailsp` need on your machine, and the message each command prints when one is missing.
- [jacket](Tools-jacket): `jacket` is the front door to the toolchain.
- [jaic command line](Tools-jaic-command-line): `jaic` is the compiler.
- [jacket test](Tools-jacket-test): `jacket test` is the test runner for Jai projects.
- [jacket bench](Tools-jacket-bench): `jacket bench` runs the procedures that have a `@bench` note.
- [jacket doc](Tools-jacket-doc): `jacket doc` writes the API reference for a Jai library as a static website.
- [jacket migrate](Tools-jacket-migrate): `jacket migrate` rewrites code written for an older Jai so it compiles with the current language.
- [Dependencies](Tools-Dependencies): `jacket dep` manages the modules your project uses as git submodules under `modules/`.
- [Build profiles](Tools-Build-profiles): A build profile is a named set of compiler settings.
- [Build profiles in a metaprogram](Tools-Build-profiles-in-a-metaprogram): `#import "Extensions/Build_Profile"` holds the build's settings (the profile that `jacket build --release` chose, or jaic's own flags) and the procedures build programs need: applying the settings...
- [Output folder](Tools-Output-folder): Every jacket command that writes files for a project writes them into one folder.
- [Update notice](Tools-Update-notice): `jacket` and `jailsp` tell you when a newer release exists.

## Formatting and linting

- [jaifmt](Tools-jaifmt): `jaifmt` formats Jai source.
- [Format rules](Tools-Format-rules): Every change `jaifmt` (and `jacket fmt`) makes, with the code before and after.
- [jailint](Tools-jailint): `jailint` reports mistakes and unidiomatic code in Jai programs and fixes the ones it safely can.
- [Lint rules](Tools-Lint-rules): The 112 rules `jailint` and `jaic` check, by category.
- [argdef](Tools-argdef): `argdef` declares a tool's command-line options as one struct.

## Editors

- [VS Code](Tools-VS-Code): The Visual Studio Code extension (ID `matteopolak.jacket`) gives VS Code Jai support.
- [Neovim](Tools-Neovim): `editors/nvim/` is the Neovim 0.11+ plugin for Jai.
- [Emacs](Tools-Emacs): `editors/emacs/` is the Emacs 29+ package for Jai.
- [Zed](Tools-Zed): [jacket-zed](https://github.com/matteopolak/jacket-zed) is the Zed extension for Jai.
- [Workspace trust](Tools-Workspace-trust): `jailsp` has an untrusted mode, so opening a folder you don't trust never runs its code.
- [jacket.toml in the editor](Tools-jacket.toml-in-the-editor): `jailsp` checks an open `jacket.toml`, completes its keys and paths, describes them on hover and shows where each dependency is pinned.

## Reference

- [Command-line reference](Tools-Command-line-reference): `jacket` is the one command for the toolchain: it fronts the compiler (`jaic`), the linter (`jailint`), the formatter (`jaifmt`) and the language server (`jailsp`), and adds projects, tests...
- [Environment variables](Tools-Environment-variables): Every environment variable the Rust tools read is declared once, in `jacket_config::env` (`crates/jacket-config/src/env.rs`).
- [Community chat](Tools-Community-chat): The project chat is a Zulip organization at https://jacket.zulipchat.com.
