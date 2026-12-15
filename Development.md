## Layout

| crate | contents |
|---|---|
| `crates/qpsh` | the shell: parser, expansion, executor, builtins, Win32 layer, line editor, make host, installer |
| `crates/qcore` | the applet API shared by all crates (`Ctx`, `Host`), path helpers, glob, DEFLATE and CRC-32 |
| `crates/qmake` | GNU-compatible make |
| `crates/qutils` | coreutils applets, gzip |
| `crates/qtext` | grep and sed |
| `crates/qregex` | POSIX BRE/ERE engine (lazy DFA + Pike VM, SIMD prefilters) |
| `crates/qawk` | awk |
| `crates/organic` | organic: prefixes, pkg-config, conda-forge client (HTTP, zstd, bzip2, solver), vcpkg/pixi backends |

Everything is written against `std` and the Win32 API directly. There are
no third-party crates. HTTP goes through WinHTTP and hashing through CNG,
so TLS and proxies follow the system configuration. DEFLATE, zstd and
bzip2 are implemented in-tree.

## Design notes

* **Applets** have the signature `fn(&[String], &mut qcore::Ctx) -> i32`.
  `Ctx` carries stdin/stdout/stderr, the virtual working directory and
  environment, and a `Host` for running commands. Applets never touch
  process-global state, so they can run on any thread.
* **The shell** keeps file descriptors in a per-interpreter table. An fd
  is an OS handle, an in-memory buffer (for `$(…)`) or data (here-docs).
  A subshell clones that table, its copy-on-write variables and its
  working directory.
* **Pipelines** run each stage on its own thread; stages that are external
  programs get real pipes. In-process background jobs carry a cancel flag
  that `kill` sets.
* **make** expands recipes on the main thread and runs them on worker
  threads through the `MakeHost` trait. qpsh implements that trait by
  running recipe lines in a fresh interpreter, or by spawning
  `cmd`/`pwsh` when `SHELL` asks for it.

## Tests

```powershell
cargo test --workspace                    # unit tests of every crate
cargo test -p qpsh --test make            # 75 make cases recorded from GNU make 4.4.1
cargo test -p qpsh --test organic         # pkg-config vs pkgconf, prefix activation
```

* The make cases live in `crates/qmake/tests/cases.txt`. Re-record them
  from GNU make (MSYS2) with
  `QMAKE_BLESS=C:/msys64/usr/bin/bash.exe cargo test -p qpsh --test make`.
* The pkg-config cases live in `crates/organic/tests/`. Re-record them
  with `ORGANIC_BLESS=C:/msys64/usr/bin/bash.exe cargo test -p qpsh --test organic`.

Build with `CARGO_TARGET_DIR` set to a fresh folder if another qpsh is
running from `target/`, since Windows cannot overwrite a running
executable.

## Profiling

The `profiling` cargo profile is the release build with full symbols, for
Intel VTune and Advisor:

```powershell
cargo build --profile profiling -p qpsh
```
