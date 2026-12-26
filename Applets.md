Applets are commands built into qpsh. They run in-process: no process
start, and they share the shell's working directory and environment. That
makes them fast: a small `cat` or `sed` in a loop costs next to nothing (see
[[Benchmarks]]). `help` lists them all, `type NAME` says what a name is.

## Searching and editing

* `grep`, `egrep`, `fgrep`: POSIX BRE/ERE with a lazy-DFA engine and SIMD
  literal search, multi-GB/s on large files.
* `sed`: POSIX sed plus the GNU extensions scripts use (`-i`, `-E`, `\n`
  in replacements, `I`/`M` flags).
* `awk` (also `gawk`, `nawk`, `mawk`): POSIX awk plus the gawk features
  real scripts use:
  * `gensub`, `asort`/`asorti`, `strftime`/`systime`
  * `PROCINFO["sorted_in"]`, `BEGINFILE`/`ENDFILE`, `IGNORECASE`, regex `RS`
  * output pipes and `getline` from commands

## Archives and compression

`tar`, `gzip`, `xz` (also `lzma`), `bzip2` and `zstd`, with their `un…` and `…cat`
forms.

* `tar` reads and writes all of these formats by itself (`tar xf x.tar.zst`).
* `xz` and `zstd` are the original libraries, built into qpsh.
* Files of any size are handled in pieces, so they don't have to fit into memory.
* `zstd` uses all cores (the original takes at most four); `-T4` or `--single-thread`
  use fewer.
* `gzip` is compatible with GNU gzip: options, suffix rules, concatenated members,
  messages and exit codes. Its output stays within about 0.1% of GNU gzip's
  size, and both read each other's files.
* `gzip` compresses large inputs on all cores, the way pigz does: 128 KiB
  chunks, each primed with the 32 KiB before it, joined into one ordinary gzip
  stream. The bytes are the same whatever the thread count; `-p N` limits
  the threads.

## Files

`ls` (`dir`, `vdir`), `cp`, `mv`, `rm`, `ln`, `link`, `unlink`, `mkdir`, `rmdir`,
`install`, `touch`, `truncate`, `dd`, `chmod`, `chown`, `chgrp`, `stat`, `du`, `df`, `find`,
`tree`, `file`, `mktemp`, `realpath`, `readlink`, `basename`, `dirname`, `sync`

`chmod` stores Unix modes as WSL does, and `ls -l`, `test -x`, `cp` and `tar` use
them. `chown` and `chgrp` accept everything and change nothing.

`dd` does what GNU's does, conversions included. Files are read in large pieces however
small `bs` is, and `bs=1G` takes no gigabyte of memory. `if=//./PhysicalDrive1` is a whole
disk, for which Windows wants an administrator.

`ls --hyperlink=auto` and `tree --hyperlink` make the names links that open in a
click (Ctrl-click in Windows Terminal). `ls` writes control characters in names as
GNU does (`'a'$'\033''b'`), so a file's name can't send commands to the terminal.

`less -R` shows colours and links, and prints any other escape sequence as text.

## Working with text

* show: `cat`, `tac`, `head`, `tail`, `less` (`more`), `nl`, `od`, `hexdump`, `xxd`,
  `strings`
* cut and join: `cut`, `paste`, `join`, `split`, `csplit`, `column`, `fold`,
  `expand`, `unexpand`, `tr`, `rev`
* sort and compare: `sort`, `uniq`, `comm`, `tsort`, `shuf`, `diff`, `cmp`, `wc`
* convert: `iconv`, `dos2unix`, `unix2dos`, `numfmt`, `base64`, `base32`
* checksums: `cksum`, `md5sum`, `sha1sum`, `sha224sum`, `sha256sum`, `sha384sum`,
  `sha512sum`, `b2sum`
* build tools: `patch`, `m4`

## Processes and system

* `ps`, `pgrep`, `pkill`, `killall`, `pidof`, `kill`, `nice`, `nohup`, `timeout`,
  `xargs`, `watch`
* `free`, `uptime`, `nproc`, `uname`, `arch`, `hostname`, `whoami`, `logname`, `id`,
  `groups`, `getconf`, `tty`, `stty`
* `date`, `cal`, `sleep`, `usleep`, `env`, `printenv`, `which`, `whereis`, `seq`,
  `expr`, `factor`, `yes`, `tee`, `clear` (`cls`), `reset`, `tput`
* `echo`, `printf`, `test` (`[`), `true`, `false`, `pwd` and `kill` are part of the
  shell, and exist as commands for other programs too
* `cygpath` converts paths; `doas` runs a command as administrator (below)

`timeout` works as GNU's: `-s` picks the signal, and `-k` sends KILL when
the command ignores it.

## `doas`: run as administrator

`doas COMMAND [ARG...]` runs one command as administrator, after OpenBSD's
tool of that name. Windows asks for your consent; "Show more details" in
that window shows the exact command.

```sh
doas net stop spooler
grep -v '^#' new-hosts | doas tee -a C:/Windows/System32/drivers/etc/hosts > /dev/null
doas -s                    # an administrator's shell, until you exit
```

It behaves like any other command: it works in the same terminal and
directory, in pipes, redirections and `$(...)`. You get its exit status, and
Ctrl-C, `kill` and `timeout` reach it. Good to know:

* The command gets the administrator's own environment, as with OpenBSD's
  doas. Pass a variable with `doas env NAME=value COMMAND`.
* A redirection belongs to your shell, not to doas: `doas echo x > file`
  writes the file as you. Use `doas tee file`, as above.
* Shell functions and aliases aren't known there; `doas sh -c '...'` runs a
  piece of script.
* Network drives you mapped usually aren't there for administrators.
* `-n` fails instead of asking. In a shell that is elevated already, nothing
  is asked. `-u root` is accepted; other users aren't supported, and there
  is no `doas.conf`: Windows decides who may.

## Libraries

`organic` and `pkg-config`/`pkgconf`: see [[organic]].

## `link`

`link` (coreutils) is a *weak* applet. When a real `link.exe` is on `PATH`
(MSVC's linker, once the Visual Studio environment is loaded), that one is
used. `link.exe` written out always means a program. `qpsh --install`
doesn't create a `link.exe`, so CMake and meson always find MSVC's linker.

## Using the Windows or MSYS version instead

`QPSH_NATIVE="find sort"` makes the listed names resolve to the program on
`PATH` instead of the applet.
