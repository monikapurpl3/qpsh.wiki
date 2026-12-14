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

## Using the Windows or MSYS version instead

`QPSH_NATIVE="find sort"` makes the listed names resolve to the program on
`PATH` instead of the applet.
