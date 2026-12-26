Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 10s | ✅ 18s | ✅ 17s |
| curl | 8.11.1 | configure | ✅ 134s | ✅ 70s | ✅ 46s |
| dav1d | 1.6.0 | meson | ✅ 96s | ✅ 89s | ✅ 82s |
| jq | 1.8.1 | autoreconf | ✅ 73s | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 61s | ✅ 45s | ✅ 57s |
| libiconv | 1.18 | configure | ✅ 30s | ✅ 27s | ✅ 24s |
| libvpx | 1.15.0 | own configure | ✅ 77s | – | ✅ 307s |
| libxml2 | 2.13.5 | configure | ✅ 22s | ✅ 10s | ✅ 33s |
| lua | 5.4.7 | make | ✅ 6s | ✅ 5s | ✅ 6s |
| openssl | 3.4.0 | perl | ✅ 547s | ✅ 230s | ✅ 844s |
| opus | 1.5.2 | configure | ✅ 18s | ✅ 32s | ✅ 19s |
| pcre2 | 10.44 | configure | ✅ 27s | ✅ 10s | ✅ 25s |
| sqlite | 3.47.2 | configure | ✅ 67s | ✅ 13s | ✅ 31s |
| xz | 5.8.5 | configure | ✅ 66s | ✅ 43s | ✅ 23s |
| zlib | 1.3.1 | cmake | ✅ 8s | ✅ 8s | ✅ 8s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/52016218642) was with 3157f32, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
