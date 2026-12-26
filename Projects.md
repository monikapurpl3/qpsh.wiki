Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 10s | ✅ 17s | ✅ 13s |
| curl | 8.11.1 | configure | ✅ 151s | ✅ 75s | ✅ 38s |
| dav1d | 1.6.0 | meson | ✅ 105s | ✅ 94s | ✅ 73s |
| jq | 1.8.1 | autoreconf | ❌ | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 68s | ✅ 40s | ✅ 43s |
| libiconv | 1.18 | configure | ✅ 31s | ✅ 29s | ✅ 18s |
| libvpx | 1.15.0 | own configure | ✅ 84s | – | ✅ 232s |
| libxml2 | 2.13.5 | configure | ✅ 29s | ✅ 12s | ✅ 22s |
| lua | 5.4.7 | make | ✅ 5s | ✅ 6s | ✅ 3s |
| openssl | 3.4.0 | perl | ✅ 637s | ✅ 254s | ✅ 663s |
| opus | 1.5.2 | configure | ✅ 22s | ✅ 43s | ✅ 16s |
| pcre2 | 10.44 | configure | ✅ 29s | ✅ 14s | ✅ 20s |
| sqlite | 3.47.2 | configure | ✅ 67s | ✅ 10s | ✅ 23s |
| xz | 5.8.5 | configure | ✅ 77s | ✅ 34s | ✅ 19s |
| zlib | 1.3.1 | cmake | ✅ 9s | ✅ 8s | ✅ 7s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/51976953704) was with 80c5ab1, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
