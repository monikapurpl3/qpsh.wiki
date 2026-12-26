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
  Intel's for `icx`, none for gcc, llvm-mingw and zig, else MSVC's. With
  neither `CC` nor `CXX` set, a new build folder is for the gcc on `PATH`
  (w64devkit's, for example), as it would be without qpsh. Without a gcc, or
  when the project has libraries from organic, which are for MSVC then, it is
  for `cl`.
* **cargo and rustc** find MSVC without help. In a project with organic
  libraries they get its environment anyway, so that C code in crates finds
  both.

The environment is also loaded:

* when you only look a tool up: `command -v cl`, `type cl`, `which cl`;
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
under qpsh, so `cl x.c $(pkg-config --cflags --libs zlib)` links. `cl` also takes
`-c -o x.o`, which make's built-in rules write.

## clang in builds made for gcc

LLVM's clang for Windows uses Microsoft's headers, libraries and kind of linker. A
`configure` script that sees a Unix shell on Windows expects MinGW's, and passes
options that this linker doesn't know. That is why FFmpeg's `configure
--toolchain=llvm` or `--cc=clang` normally ends in puzzling errors. Under qpsh both
work, as does `./configure CC=clang CXX=clang++` elsewhere:

* GNU ld's options are translated (`-Wl,--out-implib,x.lib`, `--output-def`,
  `--stack`, `--gc-sections`, `--whole-archive`) or left out where they mean
  nothing in a Windows program (`-Wl,--as-needed`, `-fPIC`, `-lm`). One without an
  equivalent, such as a version script, fails, so a script that tests for it gets the
  right answer.
* What libtool writes for a Microsoft compiler is put in clang's words, so shared
  libraries work.
* Microsoft's C++ headers need C++14: `-std=c++11` becomes that.
* `configure` scripts made by autoconf believe that clang and `cl` have no C99 or C11,
  since Microsoft's headers go without `__STDC__`. qpsh's `config.site` tells them.

MSYS2's own clang and llvm-mingw build for MinGW and are left alone, and so is clang
with `--target=x86_64-w64-mingw32`.

## What it takes, next to MSYS2

FFmpeg with each compiler: everything to do between an installed compiler and `make -j32`.
In qpsh it is one line, typed in any terminal:

| | qpsh | MSYS2 |
|---|---|---|
| gcc | `../ffmpeg/configure` | the same, in the MINGW64 shell, after `pacman -S make diffutils nasm mingw-w64-x86_64-gcc` |
| `cl` | `… --toolchain=msvc` | the same, in a shell that has Visual Studio's environment ¹ |
| `clang-cl` | `… --toolchain=msvc --cc=clang-cl` | the same ¹, and LLVM's folder on `PATH` |
| LLVM's `clang` | `… --toolchain=llvm` | ends in an error, also in that shell ². MSYS2 has a clang of its own, for its CLANG64 shell |
| Intel's `icx-cl` | `… --toolchain=msvc --cc=icx-cl --cxx=icx-cl` | a shell with oneAPI's environment ³, a folder added to `LIB`, and `--extra-libs=clang_rt.builtins-x86_64.lib` |
| `zig cc` | `… --cc='zig cc' --cxx='zig c++' --ar='zig ar' --ranlib='zig ranlib'` | the same, with zig's folder on `PATH` |
| llvm-mingw | its `bin` folder in front of `PATH`, then `… --cc=clang --cxx=clang++` | the same |

¹ Open the "x64 Native Tools Command Prompt for VS" and start MSYS2 from it, with the
environment passed on:

```bat
set MSYS2_PATH_TYPE=inherit
C:\msys64\msys2_shell.cmd -mingw64 -defterm -no-start -here
```

There `link` is still MSYS2's coreutils command and not Microsoft's linker. FFmpeg looks for
the right one next to `cl`; other projects need `PATH="$(dirname "$(which cl)"):$PATH"`.

² "Building with assembly enabled is not supported on platforms without aligned memory
allocations". The reason is under "clang in builds made for gcc".

³ The same as ¹ after `"C:\Program Files (x86)\Intel\oneAPI\setvars.bat"`. The folder for
`LIB` is `compiler\latest\lib\clang\VERSION\lib\windows` in oneAPI's.

gcc and nasm have to be there in both; in qpsh `organic add gcc gxx nasm` gets them. The times are in [[Benchmarks]].

## nmake with several jobs

Some projects build with `cl` through a makefile for `nmake`, which runs one command at a
time however many cores there are. `jom` reads the same makefiles and runs several.
`organic add jom` gets it, and qpsh loads Visual Studio's environment for it. OpenSSL 3.4 on 32
threads takes 2 minutes with it and 12½ with `nmake`:

```sh
organic add perl nasm jom
perl Configure VC-WIN64A /FS && jom -j32
```

`/FS` lets several `cl` write the same `.pdb` file.

## Which projects build

`qpsh tests/projects/build.sh COMPILER` builds these from their release archives as
their own instructions say, and runs the result:

| | gcc | clang | `cl` |
|---|---|---|---|
| bzip2, Lua (make) | yes | yes | yes |
| curl, libiconv, libxml2, Opus, PCRE2, SQLite, xz (`configure`) | yes | yes | yes |
| libjpeg-turbo, zlib (CMake), dav1d (Meson) | yes | yes | yes |
| OpenSSL (Perl) | yes | yes | yes |
| libvpx (its own `configure`) | yes | – | yes |
| jq (`autoreconf`, then `configure`) | yes | – | – |

– means that the project itself doesn't support that compiler. With `cl`, curl and
libxml2 are built with their CMake files, bzip2 and OpenSSL with their makefiles for
`nmake`, as they ask for. FFmpeg builds with all of gcc, clang, `cl`, `clang-cl`, icx, llvm-mingw and
zig.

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
