## Language

POSIX `sh`, plus the bash features that scripts actually use:

* arrays and associative arrays (`declare -a`, `declare -A`, `mapfile`)
* `[[ ]]` with `=~` and `BASH_REMATCH`, and `(( ))` arithmetic
* parameter forms: `${var//pat/rep}`, `${var^^}`, `${var,,}`, `${var@Q}`,
  `${var:off:len}`, `${!prefix*}`
* brace expansion, `local`, `declare`, `printf -v`, here-strings
* process substitution `<(…)` and `>(…)`, through named pipes
* `PIPESTATUS`, `set -o pipefail`, traps (`EXIT`, `ERR`, `INT`), `getopts`,
  `select`
* job control: `&`, `wait`, `jobs` and `kill` (including in-process jobs,
  which end with status 143 like a SIGTERM), and `time`

Invoked as `sh` it is still the same shell. `--posix` (or `set -o posix`)
selects POSIX mode.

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
* `/c/x`, `/cygdrive/c/x` and `/mnt/c/x` are accepted.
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

## Differences from bash worth knowing

* There is no `fork`: a subshell is a copy of the interpreter in the same
  process, so `$$` and `$BASHPID` are the same in a subshell.
* Signals map onto Windows: Ctrl-C interrupts, and `kill` terminates
  processes and stops in-process jobs.
* Files have no POSIX permissions; `chmod` and `umask` are accepted and
  mostly ignored.
* As on Cygwin and MSYS, `test -e/-f/-x/-s/-r foo` also accepts `foo.exe`.
