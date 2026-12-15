Applets are commands built into qpsh. They run in-process: no process
start, and they share the shell's working directory and environment. `help`
lists them all.

## Text

* `grep`, `egrep`, `fgrep`: POSIX BRE/ERE with a lazy-DFA engine and SIMD
  literal search, multi-GB/s on large files.
* `sed`: POSIX sed plus the GNU extensions scripts use (`-i`, `-E`, `\n`
  in replacements, `I`/`M` flags).
* `awk` (also `gawk`, `nawk`, `mawk`): POSIX awk plus the gawk features
  real scripts use:
  * `gensub`, `asort`/`asorti`, `strftime`/`systime`
  * `PROCINFO["sorted_in"]`, `BEGINFILE`/`ENDFILE`, `IGNORECASE`, regex `RS`
  * output pipes and `getline` from commands

## Compression

* `gzip`, `gunzip`, `zcat`: GNU gzip compatible. That covers the options
  (`-c -d -k -l -t -v -N -r -S -1…-9`), suffix rules, concatenated
  members, messages and exit codes. The output stays within about 0.1% of
  GNU gzip's size, and both read each other's files. The DEFLATE code is
  qpsh's own.
* Large inputs compress on all cores, the way pigz does: 128 KiB chunks,
  each primed with the 32 KiB before it, joined into one ordinary gzip
  stream. The bytes are the same whatever the thread count; `-p N` limits
  the threads. Even on one core it is faster than GNU gzip (see
  [[Benchmarks]]).

## Files and text processing

`ls`, `cat`, `cp`, `mv`, `rm`, `mkdir`, `rmdir`, `ln`, `touch`, `find`,
`xargs`, `sort`, `uniq`, `cut`, `tr`, `head`, `tail`, `wc`, `tee`,
`paste`, `join`, `comm`, `fold`, `fmt`, `nl`, `od`, `diff`, `cmp`,
`md5sum`, `sha1sum`, `sha256sum`, `sha512sum`, `base64`, `stat`, `du`,
`df`, `realpath`, `readlink`, `basename`, `dirname`, `mktemp`, `install`,
and more.

## Shell utilities

`test`/`[`, `printf`, `echo`, `expr`, `seq`, `date`, `sleep`, `env`,
`which`, `uname`, `whoami`, `hostname`, `id`, `nproc`, `yes`, `true`,
`false`, `timeout`, `cygpath`.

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
