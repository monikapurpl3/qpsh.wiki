**qpsh** is a native POSIX environment for Windows in one program, with no
Cygwin or MSYS runtime underneath. It works with the tools you already have:
Visual Studio, clang, gcc, Intel oneAPI, CMake, Ninja, Python and Git.

New here? Start with [[Installing]].

## What you get

* **A shell for real scripts**: POSIX sh plus the bash features scripts use
  (arrays, `[[ ]]`, `local`, process substitution…), with a comfortable line
  editor, history search and Tab completion. → [[Shell]]
* **make that works with Windows**: compatible with GNU make 4.4, one job limit
  for all sub-makes, `[n/total]` progress on a terminal, and useful hints when a
  tool or file is missing. → [[Make]]
* **The tools scripts expect**: coreutils, `grep`, `sed`, `awk`, `find`,
  `diff`, `patch`, `m4` (autoconf runs on it), `tar`, `gzip`, `xz`, `bzip2`,
  `zstd`, and everyday ones such as `less` and `watch`. `perl` comes from
  conda-forge the first time a script needs it and you have none.
  → [[Applets]]
* **No toolchain setup**: run `cl`, `link` or clang and qpsh loads the
  Visual Studio environment by itself; the same goes for Intel oneAPI. gcc,
  llvm-mingw and zig work too, and `organic add gcc gxx` installs gcc.
  → [[Native toolchains]]
* **Libraries without hunting**: `organic scan` reads a project's build files
  and says which libraries it needs; `organic add zlib` installs prebuilt ones
  from conda-forge, has vcpkg build what conda-forge lacks, and finds the source of
  what neither has. Compilers,
  CMake, `./configure` and `pkg-config` find them as soon as you `cd` into the
  project. → [[organic]]
* **Windows text and paths handled**: UTF-8 throughout, accented and CJK file
  names, paths over 260 characters. → [[Text and paths]]

## What it is, and what it isn't

MSYS2 brings a world of its own: a package manager and thousands of packages
built for it. qpsh goes the other way. Windows already has compilers, package
collections and build tools, and qpsh makes Unix builds work with them:

* **Libraries** come from conda-forge and vcpkg, in the form native Windows
  programs use. [[organic]] is the part that ties them to your project; it isn't a
  collection of its own. What neither has it [builds from the library's
  source](organic#libraries-that-neither-has), which others' lists tell it where to
  find.
* **Compilers** are the ones you have: Visual Studio's, clang, gcc, Intel's.
* **Built in** is what Unix builds need and Windows lacks, or where a port would
  be slow: the shell, make and the usual tools.
* **Other tools** (CMake, Ninja, NASM, bison and flex…) come from wherever you
  like; `organic add -g` gets them from conda-forge.

So if you want a whole Unix-like system with a package for everything, MSYS2 is
the better choice, and the two work side by side. If you want a project's
`./configure && make` to work with native Windows tools, that is what qpsh is for.

## Good to know

* [[Compatibility]]: how closely it follows bash, GNU make and the GNU tools
* [[Security]]: what is trusted, what is checked, what it writes to your PC
* [[Stability and limits]]: what happens when something crashes
* [[Why qpsh]]: and not w64devkit or busybox-w32, or together with them
* [[Benchmarks]]: numbers against MSYS2 and w64devkit
* [[Technical]]: where the time goes, part by part
* [[Environment variables]]: all settings in one table
* [[Development]]: code layout, design, tests
* [[For AI agents]]: how coding agents should drive qpsh

## How it is fast

MSYS2 and Cygwin emulate `fork()` and a POSIX file system on top of
Windows, and every subshell, `$(...)` and pipeline stage pays for it. qpsh
doesn't fork:

* Subshells are copy-on-write clones of the interpreter state; pipeline
  stages run on threads connected by OS pipes; builtins and applets run
  in-process.
* External programs start with `CreateProcessW`, each child inheriting
  exactly its three standard handles, so parallel spawning is safe at any
  job count.
* Every interpreter has its own working directory and environment, so any
  number of shells (pipeline stages, make jobs) run in one process.
* `make` recipes written for `/bin/sh` run in the embedded interpreter, with
  no shell process per recipe line.

## Does it work with real projects?

curl, OpenSSL, SQLite, libxml2, Opus, PCRE2, xz and eight others are built from their releases with
gcc, clang and `cl` after every change to qpsh: [the table](Projects). In your own
checkout, `qpsh tests/projects/build.sh gcc` does the same.

A larger one, [`examples/build-ffmpeg.sh`](https://github.com/monikapurpl3/qpsh/blob/main/examples/build-ffmpeg.sh),
builds FFmpeg with MSVC, clang or gcc and about 20 libraries from organic, from a clean
checkout.
