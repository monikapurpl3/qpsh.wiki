Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 10s | ✅ 15s | ✅ 12s |
| curl | 8.11.1 | configure | ✅ 108s | ✅ 73s | ✅ 32s |
| dav1d | 1.6.0 | meson | ✅ 85s | ✅ 89s | ✅ 58s |
| jq | 1.8.1 | autoreconf | ✅ 66s | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 55s | ✅ 42s | ✅ 40s |
| libiconv | 1.18 | configure | ✅ 24s | ✅ 30s | ✅ 20s |
| libvpx | 1.15.0 | own configure | ✅ 62s | – | ✅ 198s |
| libxml2 | 2.13.5 | configure | ✅ 17s | ✅ 15s | ✅ 14s |
| lua | 5.4.7 | make | ✅ 3s | ✅ 6s | ✅ 3s |
| openssl | 3.4.0 | perl | ✅ 448s | ✅ 261s | ✅ 544s |
| opus | 1.5.2 | configure | ✅ 16s | ✅ 46s | ✅ 13s |
| pcre2 | 10.44 | configure | ✅ 22s | ✅ 11s | ✅ 15s |
| sqlite | 3.47.2 | configure | ✅ 52s | ✅ 10s | ✅ 18s |
| xz | 5.8.5 | configure | ✅ 53s | ✅ 34s | ✅ 17s |
| zlib | 1.3.1 | cmake | ✅ 7s | ✅ 8s | ✅ 6s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/51981501969) was with e6e3f53, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
