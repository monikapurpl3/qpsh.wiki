Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 10s | ✅ 15s | ✅ 11s |
| curl | 8.11.1 | configure | ✅ 132s | ✅ 73s | ✅ 29s |
| dav1d | 1.6.0 | meson | ✅ 94s | ✅ 88s | ✅ 52s |
| jq | 1.8.1 | autoreconf | ✅ 72s | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 59s | ✅ 40s | ✅ 37s |
| libiconv | 1.18 | configure | ✅ 29s | ✅ 33s | ✅ 19s |
| libvpx | 1.15.0 | own configure | ✅ 75s | – | ✅ 187s |
| libxml2 | 2.13.5 | configure | ✅ 25s | ✅ 11s | ✅ 17s |
| lua | 5.4.7 | make | ✅ 4s | ✅ 5s | ✅ 3s |
| openssl | 3.4.0 | perl | ✅ 531s | ✅ 251s | ✅ 567s |
| opus | 1.5.2 | configure | ✅ 19s | ✅ 37s | ✅ 13s |
| pcre2 | 10.44 | configure | ✅ 26s | ✅ 14s | ✅ 16s |
| sqlite | 3.47.2 | configure | ✅ 63s | ✅ 12s | ✅ 19s |
| xz | 5.8.5 | configure | ✅ 64s | ✅ 34s | ✅ 17s |
| zlib | 1.3.1 | cmake | ✅ 9s | ✅ 8s | ✅ 6s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/52006847249) was with 22c2393, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
