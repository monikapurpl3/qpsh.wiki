## You usually don't have to do anything

qpsh loads a toolchain's environment the moment it is needed:

* **MSVC**:
  * when `cl`, `link`, `lib`, `rc`, `mt`, `nmake`, `ml64`, `dumpbin` or a
    similar tool isn't on `PATH`;
  * when a native clang (`clang`, `clang++`, `clang-cl`, `lld-link`)
    needs the MSVC headers and libraries.
* **Intel oneAPI**: when `icx`, `icpx`, `ifx` or `ifort` isn't on `PATH`.

It prints one line the first time, for example `qpsh: loaded the MSVC
x64 environment for 'clang'`. `QPSH_AUTO_ENV=0` turns this off.

## Doing it yourself

| command | imports |
|---|---|
| `vsenv [-r] [ARCH]` | the newest Visual Studio developer environment (`vcvarsall.bat`), x64 by default |
| `oneapi [-r]` | Intel oneAPI (`setvars.bat`) |
| `batenv FILE.bat [ARGS…]` | whatever any batch file sets |

* `vsenv` finds Visual Studio through `vswhere`, including preview
  versions, and falls back to scanning Program Files.
* `QPSH_VSINSTALLDIR` picks a specific installation.
* Results are cached under `%LOCALAPPDATA%\qpsh\envcache`, keyed on the
  batch file, its arguments and the environment it starts from. Importing
  again takes microseconds instead of the seconds that `vcvarsall.bat`
  needs. `-r` refreshes the cache.

## In make

The same automatic loading applies to make recipes. A makefile that calls
`cl` simply works, and with `-j` the environment is loaded once and shared
by every job.
