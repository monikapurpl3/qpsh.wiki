## Language

POSIX `sh`, plus the bash features that scripts actually use:

* arrays and associative arrays (`declare -a`, `declare -A`, `mapfile`)
* `[[ ]]` with `=~` and `BASH_REMATCH`, and `(( ))` arithmetic
* parameter forms: `${var//pat/rep}`, `${var^^}`, `${var,,}`, `${var@Q}`,
  `${var:off:len}`, `${!prefix*}`, namerefs (`declare -n`)
* brace expansion, `extglob` patterns, `GLOBIGNORE`, `local`, `declare`
  (`declare -f` prints functions), `printf -v`, here-strings, `read -t`
* process substitution `<(…)` and `>(…)`, through named pipes
* `PIPESTATUS`, `set -o pipefail`, traps (`EXIT`, `ERR`, `INT`, `TERM`,
  `DEBUG` with `BASH_COMMAND`, `RETURN`; `set -E`/`-T`), `export -f`, `getopts`,
  `select`, and `FUNCNAME`, `BASH_SOURCE`, `BASH_LINENO` and `caller` as
  call stacks
* job control: `&`, `wait`, `jobs` and `kill` (including in-process jobs,
  which end with status 143 like a SIGTERM), and `time`

Invoked as `sh` it is still the same shell. `--posix` (or `set -o posix`)
selects POSIX mode.

## Conformance

The shell is tested against the [Oils spec
tests](https://github.com/oils-for-unix/oils/tree/master/spec), bash's own
test suite, bats-core's test suite and real configure scripts, compared
with bash 5.2:

* Oils spec tests: the same output and exit status as bash in 83.8% of
  2,429 cases.
* bash 5.2's `tests/run-*`: 77.3% of the expected lines (bash itself:
  99.7%).
* bats-core 1.14.0's own tests: 468 of 482 pass (bash: 469).
* Release configure scripts (expat, m4, make, pcre2, sed, xz) with MinGW
  gcc: the same `config.h` as under MSYS2's bash (one line differs in m4's
  and make's), 4–8 times faster.

Most of the remaining differences are interactive features (history
expansion, `fc`, `bind`, prompt escapes), `cd`/`pwd` showing `C:/...`,
signal details, and NUL bytes in strings. The scripts that run these
suites, how to reproduce the numbers, and the full list are in
[conformance/](https://github.com/monikapurpl3/qpsh/tree/main/conformance).

## Interactive use

* An Emacs-style line editor: word movement, kill and yank, Alt-. for the
  last argument.
* History: Up/Down search by prefix, and Ctrl-R searches incrementally.
* Tab completion for commands, files, directories (after `cd`) and
  variables.
* The default prompt shows `user@host`, the directory and the git branch
  (`\G` in `PS1`). `PROMPT_COMMAND` is supported.
* `QPSH_LAST_MS` holds how long the last command took.

## Paths

* Paths are shown with forward slashes (`C:/Users/me`).
* `/c/x`, `/cygdrive/c/x` and `/mnt/c/x` are accepted, also in patterns:
  `/c/src/*.c` matches what `C:/src/*.c` does and keeps the `/c/`
  spelling.
* With `IFS=:` a drive's colon doesn't split a field, so a list of Windows
  paths splits into the paths: `C:/a:D:/b:/usr/lib` gives `C:/a`, `D:/b`
  and `/usr/lib`. A one-letter field followed by one starting with `/` or
  `\` (`A:/home`) stays joined too.
* `:`, `*`, `?`, `"`, `<`, `>` and `|` work in file names (see
  [[Text and paths]]).
* `/tmp` is the temp directory (`QPSH_TMP` overrides it).
* `/dev/null`, `/dev/stdin`, `/dev/stdout` and `/dev/stderr` work.
* Arguments to native programs are converted only when that is
  unambiguous:
  * `/c/x` becomes `C:/x`, also in `--prefix=/c/x` and `-I/c/x`.
  * A bare `/c` (as in `cmd /c`) is never touched.
  * `//c` becomes `/c`, as on MSYS.
  * `QPSH_NOARGCONV=1` turns conversion off.
* `PATH` accepts both `;` and `:` as separators.
* `$(…)` output has CRLF turned into LF (`QPSH_KEEPCR=1` keeps it).

## Running programs and scripts

* Shell scripts with an `sh`/`bash` shebang, or with no shebang, run
  in-process.
* Other interpreters named in a shebang are looked up as applets, then on
  `PATH`.
* `.bat`/`.cmd` files run through cmd with correct quoting; `.ps1` files
  through PowerShell.
* Command lines over 32 KB are passed in a response file automatically.
* `type` shows how a name resolves; `QPSH_NATIVE="find sort"` makes the
  listed applet names use the program on `PATH` instead.
* A directory a script puts in front of `PATH` comes before the built-in
  tools: with `PATH=$PWD/stubs:$PATH`, `date` runs `stubs/date`. The
  `PATH` qpsh was started with doesn't replace them, so Windows' own
  `sort.exe` and `find.exe` stay out of the way.

## Differences from bash worth knowing

* There is no `fork`: a subshell is a copy of the interpreter in the same
  process. As in bash, `$$` stays the shell's process id in a subshell
  while `$BASHPID` gets a number of its own (for `( … ) &` it is `$!`).
* Ctrl-C works as in bash: every shell of a script gets it and runs its
  own `INT` and `EXIT` traps, a child that handles it lets the script go
  on, `trap '' INT` protects what the shell runs, and background jobs
  don't get it. After Ctrl-C, `$?` in an `EXIT` trap is 130 (bash: the
  status of the command before).
* `kill` works on in-process jobs (`INT`, `TERM`, `USR1`... run their
  traps) and on programs: `kill -INT` sends a program in the background
  Ctrl-Break, which it can handle; other signals end it. `kill $$` from a
  subshell signals the shell itself, so watchdog timeouts work. After
  `fg`, a program that doesn't end on the first Ctrl-C ends on the
  second.
* Each subshell has its own job table, as in bash: `wait` in a subshell
  waits only for the jobs that subshell started.
* `chmod` stores Unix modes in an NTFS extended attribute, as WSL does;
  `ls -l`, `stat` and `test -x` read them. `umask` applies to files the
  shell creates with a redirection.
* Background jobs that run inside qpsh (builtins, functions, subshells)
  end when the shell exits; external programs keep running.
* Strings are UTF-8 text: a NUL byte ends a string, and `$'\377'` gives
  the character U+00FF, not the byte.
* As on Cygwin and MSYS, `test -e/-f/-x/-s/-r foo` also accepts `foo.exe`.
