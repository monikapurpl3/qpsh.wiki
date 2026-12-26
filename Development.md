## Layout

| crate | contents |
|---|---|
| `crates/qpsh` | the shell: parser, expansion, executor, builtins, Win32 layer, line editor, make host, installer |
| `crates/qcore` | the applet API shared by all crates (`Ctx`, `Host`), path helpers, glob, DEFLATE, CRC-32, SHA-256 |
| `crates/qmake` | GNU-compatible make |
| `crates/qutils` | coreutils applets, gzip, everyday tools (`less`, `file`, `tree`, `iconv`…) |
| `crates/qtext` | grep and sed |
| `crates/qregex` | POSIX BRE/ERE engine (lazy DFA + Pike VM, SIMD prefilters) |
| `crates/qawk` | awk |
| `crates/qarchive` | tar, xz/lzma, zstd, bzip2 |
| `crates/qdev` | patch, m4 |
| `crates/organic` | organic: prefixes, pkg-config, conda-forge client (HTTP, solver), vcpkg/pixi backends, the search for other libraries (`sources.rs`) and their builds (`source.rs`) |

Everything is written against `std` and the Win32 API directly. There are
no third-party crates. HTTP goes through WinHTTP and hashing through CNG,
so TLS and proxies follow the system configuration. DEFLATE and bzip2 are
implemented in-tree; xz and zstd are the reference libraries' own C
sources, in `crates/qarchive/vendor`.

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
  programs get real pipes. The threads are kept for the next pipeline
  (`qcore::pool`, which make's recipes use too). A first stage that only writes, such as
  `echo "$x"`, runs at once, into memory. In-process background jobs carry a cancel
  flag that `kill` sets.
* **Memory** for blocks of up to 1 KiB comes from `qcore::alloc`, the program's
  global allocator: free lists by size, one set for each thread, and shared ones for
  what a thread has too much of. A shell makes and drops short strings all the time, and Windows'
  heap took two thirds of a loop.
* **make** expands recipes on the main thread and runs them on worker
  threads through the `MakeHost` trait. qpsh implements that trait by
  running recipe lines in a fresh interpreter, or by spawning
  `cmd`/`pwsh` when `SHELL` asks for it.
* **Crashes** are contained where they can be: every pipeline stage, job,
  recipe and interactive command catches internal errors, and the parser,
  the interpreter and make check the stack that is left before going
  deeper. `crates/qpsh/tests/isolation.rs` causes such crashes on purpose.
* **doas** starts qpsh again through Windows' consent prompt, with
  everything it needs on the command line: the caller's process number,
  the numbers of its handles, the directory and the command. That qpsh
  joins the caller's console and copies the handles from the calling
  process. It never takes a command from anywhere else. The only thing
  sent later is the number of a signal that should end it, through a pipe
  without a name.

## Tests

```powershell
cargo test --workspace                    # unit tests of every crate
cargo test -p qpsh --test make            # 93 make cases recorded from GNU make 4.4.1
cargo test -p qpsh --test organic         # pkg-config vs pkgconf, prefix activation
```

* The make cases live in `crates/qmake/tests/cases.txt`. Re-record them
  from GNU make (MSYS2) with
  `QMAKE_BLESS=C:/msys64/usr/bin/bash.exe cargo test -p qpsh --test make`.
* The pkg-config cases live in `crates/organic/tests/`. Re-record them
  with `ORGANIC_BLESS=C:/msys64/usr/bin/bash.exe cargo test -p qpsh --test organic`.

Two more need a network or another PC and aren't part of `cargo test`:

* `qpsh tests/projects/build.sh gcc|clang|cl [PROJECT...]` builds 15 projects from
  their release archives ([[Native toolchains]] has the table).
* `python -I bench/fuzz.py shell --ref ssh:USER@HOST` runs random scripts in bash there
  and in qpsh here.
* `python -I bench/fuzz.py sed --ref ssh:USER@HOST` gives `sed` (or `sort`, `grep`,
  `awk`) random scripts and input and compares output and status with GNU's, here on a
  Linux PC (`--ref C:/msys64/usr/bin/bash.exe` uses MSYS2's, which is slower). What is still
  different after thousands of cases are oddities of GNU's own, such as `sed` splitting an `é`.
* `python -I bench/fuzzfiles.py` needs only Python, and checks `tar`, `gzip`, `bzip2`, `xz` and
  `zstd` against Python's own implementations: random folders packed and unpacked,
  archives with damage or with names that lead out of the folder, and compressed data with
  changed or missing bytes, which must never come out as other data with status 0.

What both found is in the [changes](https://github.com/monikapurpl3/qpsh/blob/main/CHANGELOG.md),
wrong output included.

Build with `CARGO_TARGET_DIR` set to a fresh folder if another qpsh is
running from `target/`, since Windows cannot overwrite a running
executable.

## Optimized builds

An ordinary release build uses fat link-time optimization. `bench/pgo.sh`
adds profile-guided optimization (PGO) and uses Thin LTO. The four
combinations, over 220 commands and shell operations:

| | time (geometric mean) | size | last build step |
|---|---|---|---|
| fat LTO (`cargo build --release`) | 1.00 | 10.3 MB | 90 s |
| Thin LTO | 1.01 | 10.4 MB | 65 s |
| fat LTO + PGO | 0.94 | 9.4 MB | 105 s |
| Thin LTO + PGO (`bench/pgo.sh`) | 0.94 | 9.4 MB | 48 s |

Code that the training (`bench/train.sh`) never runs is optimized for size,
so it gets slower: a first version had no tabs in the input for `expand`,
which then took 1.5 times as long. Every tool and every kind of shell
operation should run there for a moment. `bench/pgogaps.py` finds what is
missing: it lists the functions that VTune saw in real work (a configure
script, a large make) with how often the training ran them.

## Profiling

The `profiling` cargo profile is the release build with full symbols, for
Intel VTune and Advisor:

```powershell
cargo build --profile profiling -p qpsh
```
