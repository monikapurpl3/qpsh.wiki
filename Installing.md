## Building

qpsh is written in Rust with no third-party crates. It needs a Rust
nightly toolchain for the MSVC target:

```powershell
git clone https://github.com/monikapurpl3/qpsh
cd qpsh
cargo build --release -p qpsh
```

The repository's `.cargo/config.toml` builds for the CPU you compile on
(`target-cpu=native`) with the C runtime linked statically. Remove that
line to build a binary for other machines.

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
