Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 12s | ✅ 20s | ✅ 10s |
| curl | 8.11.1 | configure | ✅ 142s | ✅ 60s | ✅ 29s |
| dav1d | 1.6.0 | meson | ✅ 103s | ✅ 76s | ✅ 54s |
| jq | 1.8.1 | autoreconf | ✅ 80s | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 68s | ✅ 37s | ✅ 38s |
| libiconv | 1.18 | configure | ✅ 31s | ✅ 24s | ✅ 19s |
| libvpx | 1.15.0 | own configure | ✅ 96s | – | ✅ 204s |
| libxml2 | 2.13.5 | configure | ✅ 32s | ✅ 9s | ✅ 16s |
| lua | 5.4.7 | make | ✅ 7s | ✅ 4s | ✅ 3s |
| openssl | 3.4.0 | perl | ✅ 607s | ✅ 180s | ✅ 589s |
| opus | 1.5.2 | configure | ✅ 20s | ✅ 21s | ✅ 14s |
| pcre2 | 10.44 | configure | ✅ 28s | ✅ 8s | ✅ 17s |
| sqlite | 3.47.2 | configure | ✅ 64s | ✅ 7s | ✅ 20s |
| xz | 5.8.5 | configure | ✅ 74s | ✅ 25s | ✅ 18s |
| zlib | 1.3.1 | cmake | ✅ 9s | ✅ 6s | ✅ 6s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/51996752633) was with 946fea5, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
