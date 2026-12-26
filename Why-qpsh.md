qpsh was made in love and hatred towards MSYS2. It isn't an answer to
[w64devkit](https://github.com/skeeto/w64devkit) or
[busybox-w32](https://frippery.org/busybox/), which are good at what they do. They run
Unix tools on Windows without MSYS2 too, though, so: why would you want qpsh instead? Or
next to one of them?

## Which one for what

| you want to | use |
|---|---|
| build other people's projects, with Visual Studio, clang, Intel's compiler or gcc | qpsh |
| write C, C++ or Fortran with gcc: one download, with a debugger, no internet | w64devkit |
| both of these | [w64devkit and qpsh together](#both-together) |
| have `grep`, `sed` and a small `sh` on any PC, in one file | busybox-w32 |
| have a Unix-like system with a package for everything | MSYS2 |

## Why qpsh instead

* **It works with the compilers Windows has.** w64devkit is a gcc. qpsh runs `./configure
  && make` with `cl`, clang, Intel's icx, zig and gcc, and loads the environment that
  each of them needs. See [[Native toolchains]].
* **Libraries.** `organic add zlib libpng`, and the compiler, `pkg-config`, CMake and
  `./configure` find them. The other two leave libraries to you. See [[organic]].
* **More projects build.** Of 14 well-known ones, all do in qpsh and 12 in w64devkit: OpenSSL
  needs a Perl that writes Unix paths, and libvpx a `diff` that knows `--version`. qpsh
  gets a Perl by itself.
* **They build faster.** A `configure` script or a makefile starts thousands of small
  tools. In qpsh those are part of the shell. In the others each one is a new process,
  which takes Windows about 15 ms.
* **It is made for coding agents as well**: one program that runs the bash they write,
  with [a guide](For-AI-agents) and messages that say what to do next.

## What they do better

**w64devkit**

* You download it (70 MB), unpack it and it runs. qpsh has to be built first, and you
  need a compiler for your own code.
* It never uses the internet. qpsh does for libraries, and for Perl.
* gcc, gdb, CMake, Ninja, ccache, gfortran and Vim are in it, and manuals for them.
* There is a kit for 32-bit PCs, and its programs run on older versions of Windows.
* Its shell, [unabashed](https://github.com/skeeto/unabashed), is closer to bash than ours:
  it gives 96% of what bash's own tests expect, qpsh 88%.

**busybox-w32**

* One file of 0.7 MB. Copy it to a PC and use it.
* It has some commands that qpsh doesn't: `vi`, `ed`, `bc`, `dc`, `cpio`, `unzip`, `nc`,
  `httpd`, `wget`.

Its shell is an `ash`, a small one for POSIX scripts, with a few things from bash.

## Both together

w64devkit has a compiler and a debugger, and no libraries. qpsh has libraries, and no compiler. So
they fit:

| from w64devkit | from qpsh |
|---|---|
| gcc, g++, gfortran | the shell, `make`, `sed`, `grep`... inside one process |
| gdb, ccache | libraries (`organic add`), `pkg-config` |
| CMake, Ninja | Visual Studio, clang and Intel's compiler when a project wants them |

Unpack w64devkit and put its folder **behind** the others on `PATH`, in Windows' settings
or in `~/.qpshrc`:

```sh
PATH="$PATH:/c/w64devkit/bin"
```

In front (`PATH="/c/w64devkit/bin:$PATH"`) its `sed`, `grep` and `make` would take the place
of qpsh's. Then, in a project:

```console
$ organic toolchain gcc          # only if you have Visual Studio too
$ organic add zlib fmt
$ g++ -std=c++17 main.cpp $(pkg-config --cflags --libs fmt zlib) -o main
$ gdb ./main.exe
```

`organic toolchain gcc` says that the project's libraries are for gcc. Without Visual Studio
organic sees that by itself. C++ libraries of one compiler don't work with another, and
those for gcc are often built on your PC, which takes a minute or more the first time.

`./configure`, CMake and Meson find w64devkit's gcc without being told.

Next to **busybox-w32** qpsh gains little: it has nearly all of those commands itself, and
faster. Put busybox behind it on `PATH` for the few that it hasn't.

## In numbers

**Building.** Twelve projects that all of them build, from `configure` to `make install`, with
the same gcc: 4½ minutes in qpsh, 8 in w64devkit and 21 in MSYS2. curl alone takes 67, 153
and 449 seconds. [[Benchmarks]] has each one.

**Shell and tools**, the same work in each. "w64devkit" is its shell with busybox's tools,
which it comes with; bold is the fastest, and what is within 10% of it:

| | qpsh | w64devkit | busybox-w32 | MSYS2 |
|---|---:|---:|---:|---:|
| a loop, 100,000 steps | **39 ms** | 78 ms | 242 ms | 528 ms |
| 50,000 function calls | **37 ms** | 63 ms | 174 ms | 548 ms |
| 50,000 × `${x##*/}` and `${x%%.*}` | **37 ms** | 69 ms | 207 ms | 529 ms |
| `while read` over 20,000 lines | **61 ms** | 72 ms | 335 ms | 367 ms |
| 300 × `x=$(echo hi)` | 18 ms | **16 ms** | 4.9 s | 4.6 s |
| 200 × `echo x \| cat` | **18 ms** | 3.1 s | 3.9 s | 10.3 s |
| 200 × `sed` on a small file | **83 ms** | 2.9 s | 3.2 s | 5.9 s |
| 50 × starting a Windows program | 800 ms | **710 ms** | 2.2 s | 1.5 s |
| `make`, 3,000 targets, nothing to do ¹ | **146 ms** | 5.1 s | 550 ms | 630 ms |
| `make -j8`, 200 recipes with `sed` and `mv` ¹ | **104 ms** | 2.1 s | 11.7 s | 4.5 s |
| `grep -c` in 64 MB | **33 ms** | 331 ms | 303 ms | 116 ms |
| `sed s/a/b/` on 64 MB | **75 ms** | 533 ms | 485 ms | 368 ms |
| `awk`, a sum over 64 MB | **110 ms** | 858 ms | 875 ms | 271 ms |
| `sort`, 64 MB | **117 ms** | 2.0 s | 2.0 s | 352 ms |
| `wc`, 64 MB | **25 ms** | 514 ms | 513 ms | 802 ms |
| `sha256sum`, 64 MB | **46 ms** | 86 ms | 93 ms | 199 ms |
| `gzip`, 64 MB | **181 ms** | 486 ms | 1.8 s | 1.5 s |

¹ qpsh's own make, GNU make 4.4.1 in w64devkit and MSYS2, pdpmake in busybox-w32.

**As close to bash as...** The tests are bash's own and those of the
[Oils](https://github.com/oils-for-unix/oils) project; "random scripts" are 2,000 to 8,000 made by
`bench/fuzz.py`, compared with the bash version that each follows. qpsh was improved with
that last test in hand, the others weren't.

| | qpsh | w64devkit's shell | busybox-w32's `ash` | MSYS2's bash |
|---|---:|---:|---:|---:|
| bash 5.2's tests: lines as expected | 87.7% | **96.3%** | – | 93.7% |
| 2,429 cases of Oils: same as bash on Linux | 86.7% | 89.0% | 48.1% | **92.5%** |
| random scripts: same output and status | **99.7%** | 99.4% | – | – |

What is missing in qpsh is listed under [[Compatibility]]. Most of it is about history,
listing variables and languages other than UTF-8, which scripts seldom use.

Measured on 26 December 2026 on one PC, on its fast cores, one program at a time: qpsh 0.2.1,
w64devkit 2.12.1 (unabashed 0.10.1), busybox-w32 1.39.0 FRP-6354 and MSYS2 with bash 5.3.20.
[[Technical]] describes the PC.
