| variable | effect |
|---|---|
| `QPSH_NOARGCONV=1` | don't convert POSIX paths in arguments to native programs |
| `QPSH_KEEPCR=1` | keep CR characters in `$(…)` output |
| `QPSH_NATIVE` | space-separated applet names to take from `PATH` instead |
| `QPSH_AUTO_ENV=0` | don't load the MSVC / oneAPI environments automatically |
| `QPSH_VSINSTALLDIR` | the Visual Studio installation `vsenv` uses |
| `QPSH_TMP` | the directory `/tmp` stands for |
| `QPSHRC` | interactive startup file (default `~/.qpshrc`) |
| `QMAKE_PROGRESS` | `0`/`1`: make's progress counters off/on |
| `QMAKE_HINTS=0` | make prints only GNU make's messages, no extra hints |
| `ORGANIC_AUTO=0` | don't apply project library prefixes on `cd` |
| `ORGANIC_PREFIX` | extra library prefixes for organic (`;`-list) |
| `ORGANIC_HOME` | where organic keeps its caches and the global environment (default `%LOCALAPPDATA%\organic`) |
| `CONDA_OVERRIDE_CUDA` | CUDA version organic assumes when solving (as in conda) |
| `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `PKG_CONFIG_SYSROOT_DIR` | as in pkgconf |

The shell sets these at startup:

* `SHELL`, `HOME`, `USER`, `HOSTNAME`, `TMPDIR`, `TERM=xterm-256color`
* `SHLVL`, and `QPSH` (the path of `qpsh.exe`)
