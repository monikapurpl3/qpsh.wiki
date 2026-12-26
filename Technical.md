What each part of qpsh does next to MSYS2, and what the processor is busy with meanwhile,
measured with Intel's VTune. [[Benchmarks]] has what this means for real builds and big
files; this page is for those who want to know why.

## The PC

| | |
|---|---|
| processor | Intel Core i9-13900HX: 8 fast cores (16 threads) and 16 slow ones, 36 MB of L3 cache |
| memory | 32 GB DDR5-4800 |
| disk | KIOXIA BG6, 1 TB, NVMe, NTFS |
| system | Windows 11 Pro for Workstations (Insider Preview 10.0.29728), Microsoft Defender on, power plan "High performance" |
| qpsh | 0.2.1, commit 5e14f2c, built for this processor with profile-guided optimization |
| MSYS2 | the current one: bash 5.3.20, coreutils 9.0, make 4.4.1, grep 3.12, sed 4.10, gawk 5.4.2, tar 1.35, gzip 1.15, xz 5.8.5, zstd 1.6.0 |
| profiler | VTune 2026.7, sampling in hardware |

Everything ran on the fast cores. On the slow ones each program takes about twice as long, and
Windows moves what isn't in the foreground from one kind to the other as it likes: the
same build of curl took 63 s once and 104 s another time. Pinned, both sides get the same.

## Part by part

Each line is the same work in both; the time is the best of three runs without the
profiler, and includes starting the shell once (about 15 ms for qpsh, 25 for MSYS2). The shares say whose code
the processor ran:

* **the tool**: the program itself, for MSYS2; **own code** is the same for qpsh
* **its Unix layer**: `msys-2.0.dll`, which gives programs `fork` and a Unix file system
* **Windows**: its kernel and DLLs, and Defender

### Shell

| | MSYS2 | qpsh | qpsh is faster | MSYS2: the tool | its Unix layer | Windows | qpsh: own code | Windows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| loop, arithmetic, `[[ ]]` | 1.26 s | 72 ms | **17×** | 16% | 82% | 2% | 85% | 15% |
| functions, `local`, `${x%.*}` | 1.11 s | 79 ms | **14×** | 18% | 79% | 3% | 88% | 12% |
| `while read` | 12.76 s | 545 ms | **23×** | 3% | 13% | 84% | 31% | 69% |
| `x=$(echo hi)` | 2.84 s | 11 ms | **269×** | 2% | 19% | 79% | 9% | 91% |
| `echo x \| cat` | 7.58 s | 10 ms | **771×** | 3% | 19% | 78% | 33% | 67% |
| start a Windows program | 2.55 s | 1.05 s | **2.4×** | 1% | 22% | 77% | 2% | 98% |

### make

| | MSYS2 | qpsh | qpsh is faster | MSYS2: the tool | its Unix layer | Windows | qpsh: own code | Windows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 5,000 targets with `@:` | 549 ms | 86 ms | **6.4×** | 2% | 11% | 86% | 37% | 63% |
| 300 recipes with `echo > file`, -j16 | 6.69 s | 91 ms | **74×** | 3% | 52% | 45% | 9% | 91% |

### Files and folders

| | MSYS2 | qpsh | qpsh is faster | MSYS2: the tool | its Unix layer | Windows | qpsh: own code | Windows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `cat` | 180 ms | 99 ms | **1.8×** | 0% | 8% | 92% | 1% | 99% |
| `cp -r`, 1,000 files | 473 ms | 163 ms | **2.9×** | 0% | 6% | 94% | 1% | 99% |
| `find \| xargs grep -l` | 170 ms | 30 ms | **5.6×** | 1% | 16% | 82% | 6% | 94% |
| `ls -lR` | 75 ms | 13 ms | **5.6×** | 2% | 14% | 85% | 7% | 93% |

### Text

| | MSYS2 | qpsh | qpsh is faster | MSYS2: the tool | its Unix layer | Windows | qpsh: own code | Windows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `grep -c` | 67 ms | 26 ms | **2.6×** | 2% | 18% | 79% | 12% | 88% |
| `grep -E` | 64 ms | 26 ms | **2.4×** | 32% | 13% | 55% | 14% | 86% |
| `sed s///` | 495 ms | 84 ms | **5.9×** | 7% | 53% | 40% | 38% | 62% |
| `awk`, a sum | 458 ms | 136 ms | **3.4×** | 41% | 47% | 12% | 86% | 14% |
| `cut` | 2.14 s | 89 ms | **24×** | 4% | 92% | 4% | 68% | 32% |
| `tr` | 227 ms | 55 ms | **4.1×** | 8% | 9% | 83% | 6% | 94% |
| `wc` | 1.07 s | 25 ms | **43×** | 16% | 78% | 6% | 4% | 96% |
| `sort` | 495 ms | 177 ms | **2.8×** | 17% | 52% | 30% | 87% | 13% |
| `sort -n -k5` | 746 ms | 286 ms | **2.6×** | 69% | 12% | 18% | 93% | 7% |
| `uniq -c` | 2.99 s | 149 ms | **20×** | 2% | 95% | 3% | 71% | 29% |
| `diff` | 1.03 s | 583 ms | **1.8×** | 44% | 35% | 21% | 70% | 30% |

### Checksums, compression, archives

| | MSYS2 | qpsh | qpsh is faster | MSYS2: the tool | its Unix layer | Windows | qpsh: own code | Windows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `sha256sum` | 261 ms | 56 ms | **4.6×** | 78% | 2% | 20% | 64% | 36% |
| `gzip` | 1.86 s | 205 ms | **9.1×** | 94% | 1% | 5% | 96% | 4% |
| `gzip -d` | 341 ms | 165 ms | **2.1×** | 38% | 35% | 26% | 75% | 25% |
| `xz -T1` | 3.28 s | 2.92 s | **1.1×** | 94% | 1% | 5% | 98% | 2% |
| `zstd` | 127 ms | 67 ms | **1.9×** | 70% | 10% | 20% | 81% | 19% |
| `tar c` | 213 ms | 74 ms | **2.9×** | 1% | 11% | 88% | 5% | 95% |
| `tar x`, one big file | 113 ms | 32 ms | **3.5×** | 3% | 6% | 91% | 2% | 98% |

## What the numbers say

* **Starting things is what costs MSYS2 most.** `x=$(echo hi)`, `echo x | cat` and make's recipes
  spend 2 or 3% of their time in the shell or the tool; the rest is the Unix layer and Windows'
  kernel, which make a copy of the process for each step (`fork`). qpsh makes no process there, so
  that part isn't faster but gone.
* **A Windows program** has to be started in both, and Windows does most of that. qpsh takes half
  the time because it starts the program at once and doesn't copy itself first.
* **Text tools in MSYS2 often wait for its layer, not for themselves**: over 90% of `cut` and
  `uniq -c`, 78% of `wc` and about half of `sed`, `awk` and `sort` is `msys-2.0.dll`. qpsh's tools
  read large pieces and work on the bytes; `grep` and `wc` are then so fast that about nine tenths of
  the time is Windows handing over the file.
* **Copying is Windows' work** in both, 88 to 99% of it in `cat`, `cp -r` and `tar`. There it only
  matters how much is asked for at a time.
* **The same code takes the same time.** `xz` is liblzma in both, 94 to 98% of the time is in it,
  and with one thread there is no difference worth the name. `gzip` and `zstd` are faster in qpsh since they
  use all cores.
* **Defender** takes at most 3% in these, in both. Many small new files are another matter: see "Where
  MSYS2 is faster" in [[Benchmarks]].

## What VTune found in qpsh

In December 2026 the plain loops of [w64devkit](Why-qpsh)'s shell were twice as fast as ours. The
profile showed why, and none of it was the design:

| what took the time | what it is now | a million steps of an empty loop |
|---|---|---:|
| Windows' heap: two thirds of a loop went to making and freeing short strings | blocks of up to 1 KiB come from lists that each thread keeps (`qcore::alloc`) | 1.37 → 0.87 s |
| `i<n` was taken apart anew each time | the tokens of the last 64 expressions are kept, and plain numbers are changed in place | 0.87 → 0.34 s |
| each word was copied before it was expanded | quoted text, `$x`, `"a $b"` and `${x##*/}` have ways of their own | |
| threads and Windows pipes for `echo "$x" \| …` | `echo` runs first, into memory, and other parts of pipelines find a waiting thread | |

(Those times are of builds without a profile. With one, a million steps take 0.14 s.)

## Vector instructions

qpsh is compiled for the processor it is built on. What that processor can do with 32 bytes at
a time (AVX2) helps where a tool looks at every byte, and nowhere else: a shell is made of
small decisions, and most file tools wait for Windows.

| | how |
|---|---|
| `grep`, `sed`, `awk` | the search for the first byte of a match |
| `wc`, `tr`, `base64` | the whole work: 2 to 8 times faster than one byte at a time |
| `sha1sum`, `sha256sum` | the processor's SHA instructions |
| `gzip`, `cksum` | checksums with carry-less multiplication |
| `xz`, `zstd` | the libraries' own code, compiled for the same processor |

## Measure it yourself

```sh
python -I bench/profile.py --qpsh qpsh.exe --msys C:/msys64 --work DIR     # this page; needs VTune
python -I bench/commands.py --help       # every command and shell operation
python -I bench/throughput.py --help     # big files
python -I bench/jobs.py --help           # make -j
```
