Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 10s | ✅ 15s | ✅ 14s |
| curl | 8.11.1 | configure | ✅ 107s | ✅ 75s | ✅ 47s |
| dav1d | 1.6.0 | meson | ✅ 83s | ✅ 103s | ✅ 95s |
| jq | 1.8.1 | autoreconf | ❌ | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 50s | ✅ 41s | ✅ 57s |
| libiconv | 1.18 | configure | ✅ 23s | ✅ 29s | ✅ 24s |
| libvpx | 1.15.0 | own configure | ✅ 62s | – | ✅ 329s |
| libxml2 | 2.13.5 | configure | ✅ 17s | ✅ 11s | ✅ 25s |
| lua | 5.4.7 | make | ✅ 4s | ✅ 5s | ✅ 4s |
| openssl | 3.4.0 | perl | ✅ 450s | ✅ 280s | ❌ |
| opus | 1.5.2 | configure | ✅ 16s | ✅ 30s | ✅ 20s |
| pcre2 | 10.44 | configure | ✅ 22s | ✅ 10s | ✅ 24s |
| sqlite | 3.47.2 | configure | ✅ 53s | ✅ 10s | ✅ 30s |
| xz | 5.8.5 | configure | ✅ 54s | ❌ | ✅ 25s |
| zlib | 1.3.1 | cmake | ✅ 7s | ✅ 9s | ✅ 9s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/51971480809) was with 60f6d11, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
