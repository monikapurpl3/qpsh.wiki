What qpsh trusts, what it checks, and what it does to your PC.

## qpsh itself

You build it from source, so there is no binary to trust. It has no
third-party Rust packages; the only foreign code is the C source of two
compression libraries, kept in the repository: liblzma 5.8.5 (not one of the
backdoored releases 5.6.0 and 5.6.1) and zstd 1.6.0. The build runs none of
their scripts.

qpsh has no telemetry and no automatic updates. It goes online only for
**organic**, when you ask for packages, and to fetch `perl` once when a script
needs it and you have none (`QPSH_AUTO_PERL=0` prevents that).

It installs no service and changes no registry settings. It writes to:

| place | what |
|---|---|
| `%USERPROFILE%\.qpsh\bin` | the commands, after `--install` |
| `%USERPROFILE%\.qpsh\b` | libraries while they are being built, and the logs of one that failed |
| `%USERPROFILE%\.qpsh\conan`, `uv` | ConanCenter's packages and the tools that build them, once you use one |
| `~/.qpsh_history` | the commands you typed in interactive shells |
| `%LOCALAPPDATA%\qpsh` | remembered compiler environments, `config.site` |
| `%LOCALAPPDATA%\organic` | package index and downloads, the global environment, build tools for libraries |
| `.organic` in a project | the project's libraries |

Deleting these removes qpsh completely (and the `PATH` entry you added).

## Libraries from conda-forge

Packages come from `conda.anaconda.org` over HTTPS, with Windows' own
certificate checks. The index holds a SHA-256 for every part of itself and
for every package:

* A download that doesn't match its SHA-256 is refused, and so is a package
  for which the index has none.
* A package can't write outside its own folder.
* The scripts some conda packages bring (post-link scripts) are never run.
* `organic.lock` records the exact file and SHA-256 of every package. With
  it, `organic sync` installs the same bytes on every PC, or fails. Commit it.

**What this doesn't cover:** packages aren't *signed*. The hashes prove that
you got what the server has, not who made it. You trust conda-forge and
Anaconda's servers, as with conda, mamba and pixi. The first `organic add`
decides what goes into the lock file; after that, a changed package on the
server is noticed.

A channel of your own (`channel = "https://…"` in `organic.toml`) is trusted in
the same way. For one with plain `http://`, organic warns: anyone between you and
the server could change both the packages and their hashes.

## Libraries from vcpkg

vcpkg downloads sources and builds them on your PC, which runs the build
scripts of those projects. vcpkg checks each source archive against the
hash in its registry. `organic.lock` records which state of the registry was
used. If you have no vcpkg, organic gets Microsoft's own from
`github.com/microsoft/vcpkg-tool` and says so.

## Libraries built from their own source

For a library that neither has, organic takes the address from the project's own
build files, from ConanCenter, or from the lists of xmake, Homebrew or Debian, and
**builds it on your PC**. This runs the library's build files, or ConanCenter's
recipe, with your rights. Nobody at qpsh has looked at them, and organic says
so each time.

* Those lists name a SHA-256 or a commit for each source, and a download that
  doesn't match is refused. That proves you got what they list, not that it is
  harmless.
* The first `organic add` writes the SHA-256 or commit into `organic.toml`, so later
  builds, on other PCs too, use the same source or fail.
* For an address you give yourself, and for a git tag in a project's build files,
  there is nothing to compare the first download with.
* GitHub's search results are only shown. organic never picks one by itself.
* Only `https://` addresses are taken.

## Projects you don't trust

Running a stranger's `./configure`, makefile or script gives it all your
rights, in qpsh as in any other shell. Reading is safe: `organic scan` only
reads build files, and the prompt reads the git branch without running git.

Entering a folder is safe too. When you `cd` into a project, qpsh puts the
project's library folders in front of `PATH` (see [[organic]]), so a
`git.exe` in there would run when you type `git`. That is why, as in direnv, it
only uses folders **organic made on this PC**. A ready-made `.organic`, `.pixi`
or `vcpkg_installed` that came with a download is left alone, with a note:

```
organic: not using organic in C:/src/thing: no record that organic made it on this PC; `organic allow` if you trust this project
```

* `organic allow` uses it from then on, and names the programs in it that now
  come before yours. The same goes for what pixi or vcpkg installed when
  you ran them yourself.
* `organic deny` takes that back.
* The record is in `%LOCALAPPDATA%\organic\trusted`, not in the project. It has
  the folder's ID in the file system: a project you rename stays allowed, and a
  copy, or another one unpacked in the same place, has to be allowed again.
* An allowed project stays allowed when its files change, for example after a
  `git pull`. If that is a worry, `ORGANIC_AUTO=0` (in `~/.qpshrc`) turns off
  project folders on `cd` altogether.

qpsh never runs programs from the current folder unless you write `./name`,
unlike `cmd`.

## Administrator rights

`doas` asks through Windows' own consent window and gives administrator rights
to one command; [[Applets]] describes it. Nothing else in qpsh asks for them.
How it passes the command on safely is described in [[Development]].

## When Microsoft Defender complains

`./configure` scripts compile and start many tiny programs, which look odd to a
virus scanner. A known case is FFmpeg's `configure` with gcc: one of its checks is a
five-line program that takes the address of `VirtualAlloc` and ends. Defender may
call that `Trojan:Win64/ShellcodeRunner.GSY!MTB` and delete
`Temp\ffconf.…\test.exe`. It does so when the same file is compiled without qpsh,
too, and the build isn't harmed: the check only has to link.

To see what was found, in PowerShell:

```powershell
Get-MpThreatDetection | Sort-Object InitialDetectionTime | Select-Object -Last 5 InitialDetectionTime, Resources, ProcessName
```

A test program in a `configure`'s temporary folder is most likely a false alarm.
Anything else deserves a closer look. Don't exclude folders from scanning because a
web page says so, this one included: qpsh doesn't need it.

## Reporting a problem

Please open an [issue](https://github.com/monikapurpl3/qpsh/issues). For
something others could abuse, use GitHub's private "Report a vulnerability" if
the repository offers it, or leave the details out of the issue.
