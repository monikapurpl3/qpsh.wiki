Other people's projects, built with qpsh as their own instructions say. No MSYS2,
no patches. Each is downloaded as a release, built, and what came out is run.

| project | version | build system | gcc | clang | cl |
|---|---|---|---:|---:|---:|
| bzip2 | 1.0.8 | make | ✅ 7s | ✅ 18s | ✅ 19s |
| curl | 8.11.1 | configure | ❌ | ❌ | ✅ 47s |
| dav1d | 1.5.0 | meson | ✅ 63s | ❌ | ❌ |
| jq | 1.8.1 | autoreconf | ❌ | – | – |
| libjpeg-turbo | 3.1.0 | cmake | ✅ 49s | ✅ 40s | ✅ 57s |
| libiconv | 1.18 | configure | ❌ | ❌ | ❌ |
| libvpx | 1.15.0 | own configure | ❌ | – | ❌ |
| libxml2 | 2.13.5 | configure | ❌ | ❌ | ✅ 25s |
| lua | 5.4.7 | make | ✅ 4s | ✅ 5s | ✅ 5s |
| openssl | 3.4.0 | perl | ❌ | ❌ | ✅ 876s |
| opus | 1.5.2 | configure | ❌ | ❌ | ✅ 20s |
| pcre2 | 10.44 | configure | ❌ | ❌ | ✅ 25s |
| sqlite | 3.47.2 | configure | ❌ | ❌ | ✅ 30s |
| xz | 5.8.5 | configure | ❌ | ❌ | ✅ 25s |
| zlib | 1.3.1 | cmake | ✅ 7s | ✅ 7s | ✅ 9s |

The time is that of the whole build (configure, make, install, a test) on one of
GitHub's machines with 4 cores. "–": the project itself isn't for that compiler on Windows.
gcc is MinGW's, clang LLVM's for Windows, cl Visual Studio's. What is missing
for a build, such as nasm or cmake, comes from [[organic]].

[This run](https://github.com/monikapurpl3/qpsh/actions/runs/51958090930) was with ec0a410, on 2026-12-26. It is repeated
when qpsh changes, and every Monday. The builds are in
[`tests/projects/build.sh`](https://github.com/monikapurpl3/qpsh/blob/main/tests/projects/build.sh); to run them yourself:

```sh
qpsh tests/projects/build.sh clang
```
