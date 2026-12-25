organic gets libraries for your project. It installs native, MSVC-compatible
libraries from **conda-forge** (prebuilt) or **vcpkg** (built with your
compiler). It also makes them visible to compilers, `./configure`, CMake,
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
| `organic remove NAME…` | remove them (and whatever only they needed) |
| `organic sync` | install exactly what `organic.lock` lists |
| `organic update [NAME…]` | re-resolve to the newest allowed versions (all, or just these) |
| `organic search TERM` | find packages on conda-forge, and in vcpkg if it is installed |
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
newest baseline. A name nobody has is refused and `organic.toml` is
left as it was.

### Libraries that neither has

Some libraries aren't on conda-forge and not in vcpkg. For these organic has
recipes of its own, mostly for the ones FFmpeg can use:

| | |
|---|---|
| video | `davs2`, `lcevcdec`, `openapv`, `svt-jpeg-xs`, `uavs3d`, `xavs2`, `xevd`, `xeve`, `xvidcore`, `vidstab` |
| audio | `libbs2b`, `liblc3`, `mpeghdec`, `opencore-amr`, `shine`, `vo-amrwbenc`, `pocketsphinx` |
| the rest | `aribb24`, `astcenc`, `libcaca`, `libklvanc`, `libplacebo`, `librist`, `zvbi` |

`organic add xavs2` is all it takes. vcpkg downloads the project's own source,
checks it against the SHA-512 in the recipe and builds it with your compiler
(MSVC or gcc), so it lands in the `[vcpkg]` section like the others. If you have no
vcpkg (Visual Studio brings one), organic fetches it. When vcpkg gets a port of the
same name, that one is used instead. Most take a few
seconds and `davs2` a minute; `libplacebo` first builds the Vulkan shader compilers
it needs, which takes several. With MSVC, `libplacebo` and `zvbi` also need `clang-cl`,
from LLVM or Visual Studio's "C++ Clang tools". The recipes are in
[`crates/organic/ports`](https://github.com/monikapurpl3/qpsh/tree/main/crates/organic/ports).

Mind the licenses: `davs2`, `xavs2`, `xvidcore`, `vidstab` and `zvbi` are GPL or
partly GPL, and `mpeghdec` has terms of Fraunhofer's own. `organic info NAME` shows them.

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
library maps to a conda-forge package, else a vcpkg port, else one of organic's
own recipes (`from source`); what nobody has is listed at the end. Python packages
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
