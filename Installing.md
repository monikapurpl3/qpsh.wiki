## Building

qpsh is written in Rust with no third-party crates. It needs
[Rust](https://rustup.rs) for the MSVC target and Visual Studio's C++ tools
(or its Build Tools). There are no ready-made binaries yet.

```powershell
git clone https://github.com/monikapurpl3/qpsh
cd qpsh
cargo build --release -p qpsh
```

This makes one `qpsh.exe` that needs no other files and runs on every PC with 64-bit
Windows and a processor with AVX2 (`x86-64-v3`: Intel since 2013, AMD since 2015). On
an older one it says so and ends. Building only for your own processor
(`target-cpu=native`) makes it no faster; `.cargo/config.toml` says how.

### With profile-guided optimization

`bench/pgo.sh` builds qpsh with counters, runs a few seconds of typical work
with it (configure-style scripts, make, every text tool, archives), and
builds it again with what was counted, so the compiler knows which code
matters:

```powershell
.\target\release\qpsh.exe bench/pgo.sh
.\target\pgo\release\qpsh.exe --install
```

This takes a few minutes and gets `llvm-tools` through rustup if they
are missing. Compared with an ordinary build, over 220 commands and shell
operations, it is 5 to 6% faster on average, up to 30% for sed, awk and gunzip,
and the program is 9% smaller. [Development](Development) has more about it.

## Installing

```powershell
.\target\release\qpsh.exe --install            # into %USERPROFILE%\.qpsh\bin
.\target\release\qpsh.exe --install D:\tools    # or a folder of your choice
```

`--install` copies `qpsh.exe` and hardlinks these to it:

* `sh.exe`, `make.exe`, `gmake.exe`
* every applet (`ls.exe`, `grep.exe`, `pkg-config.exe`, `organic.exe`, …)

Native programs that start `sh`, `make`, `sed` or `pkg-config` by name,
such as CMake, meson, Python and Git hooks, then find them.

Names that would shadow tools in `C:\Windows\System32` are skipped unless
you pass `--all`, so cmd batch files keep working: `find`, `sort`,
`timeout`, and `bash` (the WSL launcher). Inside qpsh the built-in
versions are used anyway.

The installer prints the command that appends the folder to your user
`PATH`. Appending keeps Windows' own tools first outside qpsh.

Running `--install` again replaces a running copy safely: the old file is
renamed aside first.

### Removing it

Delete `%USERPROFILE%\.qpsh` and its entry in your `PATH`. The other folders qpsh
may have made are listed in [[Security]].

## Windows Terminal

The installer prints a profile entry. Add it to the `profiles.list` array
in Windows Terminal's settings.json:

```json
{ "name": "qpsh", "commandline": "C:\\Users\\you\\.qpsh\\bin\\qpsh.exe", "startingDirectory": "%USERPROFILE%" }
```

## Startup files

* Interactive shells read `~/.qpshrc`. Set `QPSHRC` or pass `--rcfile` to
  use another file, or `--norc` to skip it.
* History is kept in `~/.qpsh_history`.
* `HOME` defaults to `%USERPROFILE%`.
