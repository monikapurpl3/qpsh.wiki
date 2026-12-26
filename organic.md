organic gets libraries for your project. It installs native, MSVC-compatible
libraries from **conda-forge** (prebuilt) or **vcpkg** (built with your
compiler), and builds what neither has from **the library's own source**. It also makes them visible to compilers, `./configure`, CMake,
meson and make without any flags. What it checks and whom it trusts is
described in [[Security]].

## Quick start

```
$ organic add zlib libpng
organic: resolving zlib, libpng from conda-forge
  + libpng 1.6.59
  + libzlib 1.3.2
  + zlib 1.3.2
  ...
organic: 7 packages (2.9 MB) in .organic/env: 7 added, 0 removed, 0.2s
$ pkg-config --cflags --libs libpng
-I.../.organic/env/Library/include/libpng16 -I.../.organic/env/Library/include -L.../.organic/env/Library/lib -lpng16
$ clang main.c $(pkg-config --cflags --libs libpng zlib)
$ clang z.c -lz        # plain flags work too: INCLUDE and LIB point into the environment
```

## Commands

| command | |
|---|---|
| `organic add NAME[SPEC]…` | add packages to the project and install them |
| `organic add ADDRESS…` | the same for a repository or a source archive (`https://…`) |
| `organic remove NAME…` | remove them (and whatever only they needed) |
| `organic sync` | install exactly what `organic.lock` lists |
| `organic update [NAME…]` | re-resolve to the newest allowed versions (all, or just these) |
| `organic search TERM` | find packages: conda-forge, vcpkg (if installed), ConanCenter, the lists of xmake, Homebrew and Debian, GitHub |
| `organic info NAME` | versions, license and dependencies of a package |
| `organic scan [DIR] [--add]` | read the project's build files: the libraries it uses, which are here, what to add for the rest (see below) |
| `organic` | the library prefixes this directory uses, and whether they are active |
| `organic list` | packages (pkg-config modules) in those prefixes |
| `organic which NAME` | where a pkg-config module comes from, with its flags |
| `organic env [--sh\|--cmd\|--pwsh]` | the environment for cmd, PowerShell or CI scripts |
| `organic allow [DIR]`, `organic deny [DIR]` | use, or don't use, libraries that organic didn't install in this project itself (see [Activation](#activation)) |
| `organic toolchain [NAME]` | show or set whose compiler the project's libraries are for (see below) |
| `organic clean` | empty the package cache |

These options work with `add`, `remove`, `sync` and `update`:

| option | |
|---|---|
| `-g`, `--global` | use the global environment instead of the project's |
| `--vcpkg` | in an organic project: take these libraries from vcpkg (the `[vcpkg]` section) |
| `--pixi`, `--conda` | choose the backend explicitly |
| `--refresh` | re-download the package index now (it is otherwise kept for an hour) |

Specs use conda syntax: `zlib`, `"openssl>=3"`, `libpng=1.6`, `"zlib 1.3.*"`.

## Backends

Which backend a project uses depends on the manifest in its directory
(organic looks upward from the current directory):

* **`organic.toml`: conda-forge** (the default for a new project). Packages
  go into `.organic/env` inside the project. `organic.lock` records the
  exact packages and their SHA-256 hashes, so commit both files; `organic
  sync` recreates the environment exactly. `.organic/` ignores itself in
  git. Libraries conda-forge doesn't have go in the `[vcpkg]` section
  (below).
* **`vcpkg.json`: vcpkg.** `organic add` runs `vcpkg add port` and `vcpkg
  install`. It uses vcpkg from `VCPKG_ROOT`, from `PATH`, or the copy
  bundled with Visual Studio.
* **`pixi.toml`: pixi.** organic calls `pixi add`, `pixi remove` and so on.

A new project is created at the git repository root, or in the current
directory outside git.

## organic.toml

```toml
[dependencies]
zlib = "*"
openssl = ">=3"
libpng = "1.6.*"

[organic]
channel = "conda-forge"     # or another channel name or URL
```

`organic add` and `organic remove` edit this file and keep your comments
and formatting.

### Libraries from vcpkg

When conda-forge has no package of a name, `organic add` looks in vcpkg
(if it is installed; the copy in Visual Studio counts) and puts the
library in a `[vcpkg]` section; `--vcpkg` does that on purpose:

```toml
[dependencies]
zlib = "*"

[vcpkg]
fdk-aac = "*"
```

```
$ organic add fdk-aac
organic: fdk-aac isn't on conda-forge; trying vcpkg, which builds from source
organic: building fdk-aac with vcpkg (x64-windows, from source; packages built before come from vcpkg's cache)
```

vcpkg builds them into `.organic/vcpkg/vcpkg_installed/<triplet>`
(x64-windows, or `VCPKG_DEFAULT_TRIPLET`), which is part of the
project's environment like `.organic/env`: `pkg-config`, CMake and the
compilers find them. vcpkg versions come from its registry baseline,
which `organic.lock` records (`# vcpkg baseline: …`), so `organic sync`
elsewhere builds the same versions; `organic update` moves to vcpkg's
newest baseline.

### Libraries that neither has

When a library is neither on conda-forge nor in vcpkg, `organic add NAME` looks for
it elsewhere, in this order:

| where | what it finds |
|---|---|
| the project's own build files | the address that CMake's `FetchContent_Declare` or `ExternalProject_Add`, or a Meson wrap, names |
| ConanCenter | a package, which its own client downloads or builds |
| xmake's repository, Homebrew, Debian | the address of the library's source with its SHA-256 (or its commit); tens of thousands of projects |

organic has no list or recipes of its own. It says what it found and where, and
builds it with the library's own CMake, Meson, `configure` or makefile:

```
$ organic add shine
organic: shine isn't on conda-forge or in vcpkg; Debian's index has shine 4.0.1: https://deb.debian.org/debian/pool/main/s/shine/shine_4.0.1.orig.tar.gz
organic: WARNING: shine is built on this PC, by build files or recipes that nobody at qpsh has
organic:          checked. Small libraries take seconds, big ones long. Ctrl-C stops it.
organic: building shine 4.0.1 with MSVC (https://deb.debian.org/debian/pool/main/s/shine/shine_4.0.1.orig.tar.gz)
organic: shine is in C:/src/player/.organic/source (36s)
```

If nobody lists it, `organic search NAME` also shows what GitHub has. Anyone can put
anything there, so organic takes none of it by itself; you choose one by its
address:

```
$ organic add https://github.com/cktan/tomlc99
$ organic add https://example.org/libthing-1.2.tar.gz
```

Either way the exact source goes into `organic.toml`, so `organic sync` builds the
same one elsewhere:

```toml
[source]
shine = "https://deb.debian.org/debian/pool/main/s/shine/shine_4.0.1.orig.tar.gz#sha256=733332…"
tomlc99 = "https://github.com/cktan/tomlc99.git#commit=62ce93…"
```

* They land in `.organic/source`, and with gcc, llvm-mingw or zig in a folder of
  that compiler's own (`.organic/source-gnu`…), so switching compilers builds them
  again once.
* **Some are written for Unix only** and don't build with Microsoft's headers, such
  as `xvidcore` or `zvbi`. organic then suggests gcc: `CC=gcc organic add xvidcore`.
  A few build with nothing on Windows; the log it names says why.
* Tools a build needs (CMake, Meson, NASM…) are fetched for it and kept apart from
  your project. Those written in Python run through `uv`.
* The source of a name nobody lists isn't guessed: the name is refused and
  `organic.toml` is left as it was.
* Mind the license. Many of these are GPL.

### autoconf, automake and libtool

conda-forge has no Windows build of these, and a checkout from git often comes
without `configure`. `organic add autoconf automake libtool` builds GNU's own
releases once per PC (that takes a while; later projects take seconds) and adds a perl:

```
$ organic add autoconf automake libtool
$ autoreconf -fi && ./configure && make
```

A library you built yourself works too: put its folder (the one with `include`
and `lib`) into `ORGANIC_PREFIX`.

### Libraries for gcc, llvm-mingw and zig

conda-forge's libraries are made with MSVC. The C ones work with every
compiler, so all of them share `.organic/env`. The C++ ones only work with
compilers compatible with MSVC (`cl`, clang, `clang-cl`, Intel's, nvcc).
For the others, vcpkg builds the C++ libraries from source with your
compiler:

```
$ export CC=gcc CXX=g++
$ organic add spdlog zlib
organic: conda-forge's spdlog is C++ made with MSVC, which gcc can't link
organic: building spdlog from source with gcc (vcpkg, x64-mingw-dynamic-release)
organic: WARNING: this compiles the libraries on this PC. [...]
```

Small libraries take seconds, big ones (Qt, OpenCV, Boost) an hour or more
and gigabytes of disk space. vcpkg keeps what it built, so the next time is
quick. Each family has a directory of its own (`.organic/vcpkg-gnu`,
`.organic/vcpkg-llvm-mingw`, `.organic/vcpkg-zig`), so switching compilers
doesn't rebuild anything.

The compiler is, in this order:

1. `ORGANIC_TOOLCHAIN`: `msvc`, `gnu`, `llvm-mingw` or `zig`;
2. `CC`, then `CXX`, then `FC` (Fortran);
3. `organic.toml`: `toolchain` under `[organic]`, which `organic toolchain
   NAME` sets, or gcc if the project has `gcc` or `gxx` from organic;
4. gcc, if it is on `PATH` and there is no Visual Studio;
5. MSVC.

`organic` shows which one applies and what isn't built for it yet.

`organic add gcc gxx gfortran` installs gcc itself from conda-forge.
binutils (`ar`, `windres`, `strip`) comes along, since conda-forge packages
it separately.

## Scanning a project

`organic scan` reads a project's build files, without running them, and
lists the libraries it can use:

```
$ organic scan
Read CMakeLists.txt.

    library   here       organic add  asked for by
  * fdk-aac   2.0.3                   pkg_check_modules(fdk-aac)
  * libpng    missing    conda-forge  find_package(PNG)
  * zlib      1.3.2                   find_package(ZLIB)
    libopus   missing    conda-forge  pkg_check_modules(opus)  [WITH_OPUS]

Programs it looks for: Python3

* = required (the others are optional or behind an option).
Missing and required: organic add libpng
Optional, not here (1): organic add NAME... for the ones you want.
```

| build system | what it reads |
|---|---|
| CMake | `find_package`, `pkg_check_modules`, `pkg_search_module`, `find_library`, `check_library_exists`, and the project's own `Find*.cmake` modules |
| Meson | `dependency()`, `find_library()`, `required:` and `get_option()` |
| autoconf | `PKG_CHECK_MODULES`, `PKG_CHECK_EXISTS`, `AC_CHECK_LIB`, `AC_SEARCH_LIBS`, `AC_CHECK_HEADERS` |
| configure scripts | FFmpeg's `enabled X && require_pkg_config …`, pkg-config wrappers such as x264's, the checks of generated scripts |
| makefiles | `pkg-config` calls and `-l` flags (only when there is no other build system) |

A library is required when the build stops without it (`REQUIRED` outside
any `if()`, a Meson `dependency()` without `required: false`, a
`PKG_CHECK_MODULES` with no fallback); otherwise the switch that enables
it is shown (`--enable-libfdk-aac`, `-Dglib=enabled`, `WITH_OPUS`).
Apple-only and Unix-only parts (`if(APPLE)`, frameworks, ALSA, X11…) are
left out, and programs the build looks for are listed apart. Each
library maps to a conda-forge package, else a vcpkg port, else ConanCenter or its
own source; what nobody has is listed at the end, and what the project downloads
itself (FetchContent) apart. Python packages
of the same name are never picked. `organic scan --add` installs the
missing required libraries.

## The global environment

`organic add -g ninja` installs into `%LOCALAPPDATA%\organic\global\env`.
That environment is active everywhere, after any project's own
environment. It suits tools such as `ninja`, `nasm` and `cmake`, or
libraries you use across projects.

## Activation

When you `cd` into a project, qpsh puts the prefixes it finds in front of
`PATH`, `INCLUDE`, `LIB`, `PKG_CONFIG_PATH` and `CMAKE_PREFIX_PATH`, and
removes them again when you leave. Nearest project first, it looks for:

1. `organic.toml` with `.organic/env`
2. `.pixi/envs/<env>` (`PIXI_ENVIRONMENT_NAME`, default `default`)
3. `vcpkg.json` with `vcpkg_installed/<triplet>`, next to it or in a build
   folder (`build/`, `out/build/<preset>/`); the triplet comes from
   `VCPKG_TARGET_TRIPLET`/`VCPKG_DEFAULT_TRIPLET`, else `x64-windows`, ...

and then, from the environment:

4. `CONDA_PREFIX` (an activated conda environment)
5. `VCPKG_ROOT/installed/<triplet>`
6. `ORGANIC_PREFIX`, a `;`-list of your own prefixes
7. the global environment

Of a project's folders (1–3), only those organic made on this PC are used, since
their programs come before yours. For one that came with a download, or that
you made with pixi or vcpkg yourself, say `organic allow` once; [[Security]] has
the details. Projects set up with an older qpsh need that once, too.

`organic` lists what it found. `ORGANIC_AUTO=0` turns activation off, and
`organic env` prints the same settings for other shells.

## pkg-config

`pkg-config` (also `pkgconf`) is built in and compatible with pkgconf. It
supports:

* `Requires`/`Requires.private` and `--static`
* version checks and `Provides`
* `--msvc-syntax`, `--define-variable`, and the `--cflags-only-*` /
  `--libs-only-*` queries

Its output matches pkgconf's on the test suite. As pkgconf does on Windows,
it relocates `prefix` to where the `.pc` file actually is. Its default
search path is the current project's prefixes, so it works without
`PKG_CONFIG_PATH`. `qpsh --install` links `pkg-config.exe`, so native CMake
(`pkg_check_modules`) and meson use it too.

## Smoothing over Windows packaging

A few things that usually cost an afternoon happen automatically:

* **Development files split into another package.** If a package you
  add installs nothing to build against (no headers, import libraries or
  `.pc` files), organic looks for its development companion (`X-devel`,
  `libX-devel`, `X-dev`) and adds that as well. For example, `organic add
  dav1d` also adds `dav1d-devel`, which has `dav1d.h`, `dav1d.lib` and
  `dav1d.pc`.
* **Library names.** Unix-style build systems link with `-lfoo`, which
  MSVC reads as `foo.lib`, but many packages ship `libfoo.lib`. organic
  also installs such a library as `foo.lib` (a hardlink) when nothing else
  has that name. For example, `-lmp3lame` finds lame's `libmp3lame.lib`.
* **bison and flex.** conda-forge's build for Windows calls them `win_bison` and
  `win_flex`. `organic add bison flex` gets it and installs them under their usual
  names as well, so `./configure` and makefiles find them.

## What organic does not do

* **Python packages.** Use pip or uv. Packages that need Python are only
  considered when you add `python` itself, for example to embed it.
* **Package scripts.** Post-link scripts and menu shortcuts are not run;
  libraries don't use them.
* **CUDA.** organic does not detect the driver; set `CONDA_OVERRIDE_CUDA=12.4`
  (as with conda) to allow CUDA packages.

## How it works

Everything is native code, with no conda, Python or other downloads:

* **Package index:** conda-forge's sharded repodata. A 0.4 MB index
  points to a small file per package name, fetched only for the packages
  involved. Indexes are cached in `%LOCALAPPDATA%\organic\repodata` and
  revalidated with ETags.
* **Downloads:** over WinHTTP (system proxy and TLS), several in parallel.
  Each package is checked against its SHA-256 and unpacked once into
  `%LOCALAPPDATA%\organic\pkgs`. One without a SHA-256 in the index is
  refused.
* **Linking:** files are hardlinked into environments (so editing one there
  changes the cached copy too; `organic clean` empties the cache), or copied when the
  environment is on another drive or the file needs its build prefix
  replaced.
* **Solving:** a backtracking solver with conflict-directed backjumping.
  It prefers the newest versions while keeping what you already have when
  possible.
* **Compatibility:** environments keep conda's `conda-meta` records, so
  conda, mamba and pixi can inspect them.
