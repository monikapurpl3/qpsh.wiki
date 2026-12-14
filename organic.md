organic gets libraries for your project. It installs native, MSVC-compatible
libraries from **conda-forge** (prebuilt) or **vcpkg** (built with your
compiler). It also makes them visible to compilers, `./configure`, CMake,
meson and make without any flags.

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
| `organic` | the library prefixes this directory uses, and whether they are active |
| `organic list` | packages (pkg-config modules) in those prefixes |
| `organic which NAME` | where a pkg-config module comes from, with its flags |
| `organic env [--sh\|--cmd\|--pwsh]` | the environment for cmd, PowerShell or CI scripts |
| `organic clean` | empty the package cache |

These options work with `add`, `remove`, `sync` and `update`:

| option | |
|---|---|
| `-g`, `--global` | use the global environment instead of the project's |
| `--vcpkg`, `--pixi`, `--conda` | choose the backend explicitly |
| `--refresh` | re-download the package index now (it is otherwise kept for an hour) |

Specs use conda syntax: `zlib`, `"openssl>=3"`, `libpng=1.6`, `"zlib 1.3.*"`.

## Backends

Which backend a project uses depends on the manifest in its directory
(organic looks upward from the current directory):

* **`organic.toml`: conda-forge** (the default for a new project). Packages
  go into `.organic/env` inside the project. `organic.lock` records the
  exact packages and their SHA-256 hashes, so commit both files; `organic
  sync` recreates the environment exactly. `.organic/` ignores itself in
  git.
* **`vcpkg.json`: vcpkg.** `organic add` runs `vcpkg add port` and `vcpkg
  install`. It uses vcpkg from `VCPKG_ROOT`, from `PATH`, or the copy
  bundled with Visual Studio. In a directory without a manifest, `organic
  add --vcpkg NAME` creates `vcpkg.json` (`vcpkg new --application`).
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

Two things that usually cost an afternoon happen automatically:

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
  `%LOCALAPPDATA%\organic\pkgs`, by organic's own zstd, bzip2, zip and tar
  readers.
* **Linking:** files are hardlinked into environments, or copied when the
  environment is on another drive or the file needs its build prefix
  replaced.
* **Solving:** a backtracking solver with conflict-directed backjumping.
  It prefers the newest versions while keeping what you already have when
  possible.
* **Compatibility:** environments keep conda's `conda-meta` records, so
  conda, mamba and pixi can inspect them.
