## You usually don't have to do anything

qpsh loads a toolchain's environment the moment it is needed:

* **MSVC**:
  * when `cl`, `link`, `lib`, `rc`, `mt`, `nmake`, `ml64`, `dumpbin` or a
    similar tool isn't on `PATH`;
  * when a native clang (`clang`, `clang++`, `clang-cl`, `lld-link`) or
    `flang` needs the MSVC headers and libraries;
  * for `nvcc`, which only works with `cl`.
* **Intel oneAPI**: when `icx`, `icpx`, `ifx` or `ifort` isn't on `PATH`.
* **LLVM**: `clang`, `clang-cl`, `lld-link`, `clang-format` and the
  `llvm-*` tools are found in LLVM's own folder in Program Files, or in
  Visual Studio's copy, when they aren't on `PATH`.
* **CMake, Meson and Ninja** get the environment of the compiler in `CC`:
  Intel's for `icx`, none for gcc, llvm-mingw and zig, else MSVC's. If
  neither `CC` nor `CXX` is set and the project's libraries are for MSVC,
  CMake is told to use `cl`; by itself it would take the first gcc on
  `PATH`, which can't link them.
* **cargo and rustc** find MSVC without help. In a project with organic
  libraries they get its environment anyway, so that C code in crates finds
  both.

The environment is also loaded:

* when you only look a tool up: `command -v cl`, `type cl`;
* for compiler wrappers whose first argument is a toolchain command:
  `ccache cl`, `sccache clang-cl`, FFmpeg's `mscl cl.exe`;
* for MSVC tools started by their full path from a Visual Studio folder,
  for example `"$(dirname "$(command -v cl)")/link"`. A tool of the same
  name elsewhere, such as Git's coreutils `link.exe`, doesn't trigger it.

It prints one line the first time, for example `qpsh: loaded the MSVC
x64 environment for 'clang'`. `QPSH_AUTO_ENV=0` turns this off.

## Other compilers

gcc, llvm-mingw and zig need no environment: put them on `PATH`, or let
`organic add gcc gxx` install gcc in the project. Which libraries they get
is described under [[organic]].

`cl`, `clang-cl` and Intel's compilers accept `-L<dir>` and `-l<name>`
under qpsh, so `cl x.c $(pkg-config --cflags --libs zlib)` links.

Paths such as `/c/x` in environment variables (`JAVA_HOME=/c/jdk`,
`CFLAGS=-I/c/x`) are converted for native programs, as in MSYS2.
`QPSH_NOARGCONV=1`, set before qpsh starts, turns off the conversion of
arguments and variables.

## Doing it yourself

| command | imports |
|---|---|
| `vsenv [-r] [ARCH]` | the newest Visual Studio developer environment (`vcvarsall.bat`), x64 by default |
| `oneapi [-r]` | Intel oneAPI (`setvars.bat`) |
| `batenv FILE.bat [ARGS…]` | whatever any batch file sets |

* `vsenv` finds Visual Studio through the installer's own records,
  including preview versions, and falls back to scanning Program Files.
* `QPSH_VSINSTALLDIR` picks a specific installation.
* Results are cached under `%LOCALAPPDATA%\qpsh\envcache`, keyed on the
  batch file, its arguments and the environment it starts from. Importing
  again takes microseconds instead of the seconds that `vcvarsall.bat`
  needs. `-r` refreshes the cache.

## In make

The same automatic loading applies to make recipes. A makefile that calls
`cl` simply works, and with `-j` the environment is loaded once and shared
by every job.
