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

The shell is tested against bash 5.2 with several large test suites and real
configure scripts; [[Compatibility]] has the results.

## Interactive use

* An Emacs-style line editor: word movement, kill and yank, Alt-. for the
  last argument.
* History: Up/Down search by prefix, and Ctrl-R searches incrementally.
  `!!`, `!$`, `!make` and `^old^new` expand as in bash; `fc` and `history`
  list, edit and repeat commands.
* Tab completion for commands, files, directories (after `cd`) and
  variables. `complete`, `compgen` and `compopt` define your own, as in bash.
* The default prompt shows `user@host`, the directory and the git branch
  (`\G` in `PS1`). `PROMPT_COMMAND` is supported, and `PS0`, which is shown
  before a command runs.
* `QPSH_LAST_MS` holds how long the last command took.

### What the terminal is told

An interactive shell sends the terminal (Windows Terminal, WezTerm, VS Code…)
a few invisible escape sequences:

| | sequence | what for |
|---|---|---|
| title | OSC 2 | the tab shows the folder, and the command while one runs |
| folder | OSC 9;9 and OSC 7 | a duplicated tab or pane opens in the same folder |
| marks | OSC 133 | jump from prompt to prompt, select one command's output, see which failed |

Windows Terminal does the last with its `scrollToMark` action and
`showMarksOnScrollbar` setting ([Microsoft's
guide](https://learn.microsoft.com/windows/terminal/tutorials/shell-integration)).
There is nothing to add to your prompt; if yours sends marks already, qpsh leaves
them to it.

`QPSH_TITLE` is the title, written like `PS1` (default `\w`); empty means none. A
title set by `PS1` or `PROMPT_COMMAND` wins. The old title comes back when the
shell ends. `QPSH_OSC=0` turns all of this off.

### What a quiet configure is doing

FFmpeg's `./configure` prints nothing until it's done. When a script called
`configure`, `config`, `autogen` or `bootstrap` has been silent for a second and a
half, the last line of the terminal shows where it is, and the taskbar how far:

```
configure: line 7412 of 9043, 14 s: check_func_headers windows.h GetModuleHandle
```

The line goes away as soon as anything else is printed or asked, and it never
gets into pipes, files or logs. `QPSH_PROGRESS=0` turns it off, and
`QPSH_PROGRESS=1` turns it on for every script.

### The clipboard

`/dev/clipboard` is the clipboard's text, as in Cygwin:

```sh
git diff > /dev/clipboard
sort -u /dev/clipboard
```

Text is UTF-8 with LF lines in the shell and gets CRLF lines on the clipboard.
In an ssh session, writing sends the text to the clipboard of the PC you sit at
(OSC 52, if its terminal allows it); reading isn't possible there. `clip` is
Windows' own and works too.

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

* Commands can come in on standard input (`generate | qpsh`, `bash -s < file`). Each
  runs as soon as it is complete, so a program can keep a shell open and talk to it,
  and `read` in such a script gets the line after it.
* Shell scripts with an `sh`/`bash` shebang, or with no shebang, run
  in-process.
* Other interpreters named in a shebang are looked up as applets, then on
  `PATH`.
* `.bat`/`.cmd` files run through cmd with correct quoting; `.ps1` files
  through PowerShell.
* Windows limits command lines to 32 KB. For compilers, linkers and `ar`
  qpsh writes longer ones to a response file by itself; other programs give
  `Argument list too long`, as in bash, and `xargs` splits the list.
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
* Shell code in the background (`( … ) &`, a function with `&`) runs on after the
  script has ended, as in bash. The qpsh process stays until it is done, since that
  is where it runs; programs in the background are on their own.
* Each subshell has its own job table, as in bash: `wait` in a subshell
  waits only for the jobs that subshell started.
* `chmod` stores Unix modes in an NTFS extended attribute, as WSL does;
  `ls -l`, `stat` and `test -x` read them. `umask` applies to files the
  shell creates with a redirection.
* Strings are UTF-8 text: a NUL byte ends a string, and `$'\377'` gives
  the character U+00FF, not the byte.
* As on Cygwin and MSYS, `test -e/-f/-x/-s/-r foo` also accepts `foo.exe`.
