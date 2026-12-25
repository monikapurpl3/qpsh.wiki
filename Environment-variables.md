Everything you can set. Most are read when they're needed, so `NAME=value
command` works too. To set one for good, put `export NAME=value` in `~/.qpshrc`
(interactive shells) or into Windows' environment variables (everywhere).

## The shell

| variable | effect |
|---|---|
| `QPSH_AUTO_ENV=0` | don't load the MSVC / oneAPI environments automatically |
| `QPSH_AUTO_PERL=0` | don't fetch `perl` from conda-forge when a script needs it and you have none |
| `QPSH_VSINSTALLDIR` | the Visual Studio installation to use |
| `QPSH_NATIVE` | names of built-in commands to take from `PATH` instead: `QPSH_NATIVE="find sort"` |
| `QPSH_NOARGCONV=1` | don't convert POSIX paths for native programs |
| `QPSH_KEEPCR=1` | keep CR characters in `$(…)` output |
| `QPSH_UTF8_CONSOLE=0` | leave the console's code page alone (qpsh normally switches it to UTF-8 while it runs) |
| `QPSH_TITLE` | the window title, written like `PS1` (default `\w`); empty: none |
| `QPSH_OSC=0` | don't send the terminal the title, the folder or prompt marks (see [[Shell]]) |
| `QPSH_PROGRESS` | `0`: don't show what a quiet `./configure` is doing; `1`: show it for every script (see [[Shell]]) |
| `QPSH_TMP` | the folder `/tmp` stands for |
| `QPSHRC` | interactive startup file (default `~/.qpshrc`) |
| `HISTFILE` | where the history is kept (default `~/.qpsh_history`) |
| `FUNCNEST` | how deep functions may nest, as in bash (default 4000) |
| `CONFIG_SITE` | your own defaults for `./configure`; without it, qpsh sets one that gives the build triple of MSYS2 |

## make

| variable | effect |
|---|---|
| `QMAKE_PROGRESS` | `0`/`1`: progress counters off/on |
| `QMAKE_HINTS=0` | only GNU make's messages, no extra hints |
| `QMAKE_ISOLATE=1` | recipes run in qpsh processes of their own, so a crash fails only that recipe (1–3% slower); see [[Stability and limits]] |
| `MAKEFLAGS` | as in GNU make |

## organic and pkg-config

| variable | effect |
|---|---|
| `ORGANIC_AUTO=0` | don't use a project's libraries and programs on `cd` (see [[Security]]) |
| `ORGANIC_TOOLCHAIN` | whose compiler the libraries are for: `msvc`, `gnu`, `llvm-mingw` or `zig` |
| `CC`, `CXX`, `FC` | the same, by the compiler's name |
| `ORGANIC_PREFIX` | extra library folders (`;`-list) |
| `ORGANIC_HOME` | where organic keeps its caches and the global environment (default `%LOCALAPPDATA%\organic`) |
| `PIXI_ENVIRONMENT_NAME` | the pixi environment to use (default `default`) |
| `CONDA_PREFIX`, `VCPKG_ROOT` | an activated conda environment, vcpkg's folder: their libraries are found too |
| `VCPKG_INSTALLED_DIR`, `VCPKG_TARGET_TRIPLET`, `VCPKG_DEFAULT_TRIPLET` | as in vcpkg |
| `CONDA_OVERRIDE_CUDA` | the CUDA version organic assumes, as in conda |
| `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `PKG_CONFIG_SYSROOT_DIR` | as in pkgconf |

## Tools

`LESS`, `LS_COLORS` and `GREP_COLORS` work as in the originals. `TZ` takes the
POSIX form (`TZ=JST-9`, `TZ=CET-1CEST,M3.5.0,M10.5.0/3`); city names such as
`Asia/Tokyo` aren't known yet and give local time.

## What the shell sets

* `HOME`, `USER`, `HOSTNAME`, `TMPDIR`, `SHELL` and `TERM`, unless you have them
* `SHLVL`, and `QPSH`: the path of `qpsh.exe`
* `QPSH_VERSION`: a script can test it to see whether it runs in qpsh
* `QPSH_LAST_MS`: how long the last command took, in interactive shells
* `PERL5SHELL`, so that perl's `system()` runs its commands in qpsh
