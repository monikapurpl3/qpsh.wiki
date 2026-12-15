**qpsh** is a native POSIX environment for Windows: a fast `sh`/`bash`
compatible shell, GNU-compatible `make`, coreutils, grep, sed and awk in one
executable, plus **organic** for getting libraries. It needs no Cygwin or
MSYS runtime and works with the tools you already have: MSVC, clang, Intel
oneAPI, CMake, Ninja, Python and Git.

## Pages

* [[Installing]]: build, install, Windows Terminal profile
* [[Shell]]: what the shell supports, interactive use, paths, scripts
* [[Native toolchains]]: MSVC and oneAPI without the setup ritual
* [[Make]]: GNU make compatibility, Windows adaptations, progress and hints
* [[organic]]: libraries from conda-forge and vcpkg, and pkg-config
* [[Applets]]: the built-in commands
* [[Environment variables]]
* [[Benchmarks]]: numbers against MSYS2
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
