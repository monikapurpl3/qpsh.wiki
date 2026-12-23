Windows shells usually break on three things: file names that aren't
ASCII, paths over 260 characters (MAX_PATH), and the console's code page.
This page says what qpsh does with each. Everything here is covered by
tests (`crates/qpsh/tests/winpaths.rs`, the `utf8-*` shell cases recorded
from bash).

## Text is UTF-8

File names, arguments, variables, and what qpsh's tools read and write
are UTF-8. Accented, CJK and emoji names work everywhere: globs, `ls`,
`find`, `grep -r`, `cp`/`mv`/`rm`, `sed -i`, `chmod`, `stat`, `du`, `tar`
and `gzip`, make targets, `cd`, and native programs given those names.

Text operations count characters, as bash and GNU tools do in a UTF-8
locale:

| | counts |
|---|---|
| `${#x}`, `${x:1:2}`, `${x#?}`, `?` in patterns | characters |
| `cut -c`, awk `length`/`substr`/`index`/`printf`, `.` in sed and grep, `wc -m` | characters |
| `fold`, `wc -L`, `ls` columns | display columns (CJK and emoji take two) |
| `printf '%5s'` (the shell's and the command), `cut -b`, `head -c` | bytes, as in bash and coreutils |

Case conversion (`${x^^}`, `${x,,}`, `${x~~}`, `declare -u`, awk
`toupper`, sed `\U`) works character by character, as bash's towupper
does: `straße` becomes `STRAßE`, not `STRASSE`. `${x^^pattern}` changes only
the characters that match the pattern.

Two deliberate differences from GNU coreutils, where GNU works on bytes
and cuts characters apart: `cut -c` counts characters (as POSIX says, and
as the patched coreutils of RHEL-family systems do; checked on AlmaLinux
10), and `tr` with non-ASCII
operands works on characters (`tr čć cC`). `tr`'s classes such as
`[:upper:]` are ASCII, as in GNU, and ASCII operands work on bytes, which
leaves UTF-8 untouched.

## The console

qpsh reads and writes the console with the wide-character API, so its own
output is right whatever the code page. Native programs are another
matter: many (cmd, C programs) convert text through the console's code
page, which is an OEM code page by default (850 or 437 in western
Europe), and then even pipes get that encoding:

```
$ cmd /c echo čćž日本       # with code page 850
ccz??
```

So while qpsh runs it switches the console to UTF-8 (code page 65001, as
`chcp 65001` does) and restores the previous code page when it exits, a
crash included. With several qpsh processes in one console, the last one to
leave does it, whatever order they started in. If the last one is killed from
outside (`taskkill /f`), the next qpsh in that console puts it back. Native programs
then produce UTF-8 like every qpsh tool:

```
$ cmd /c echo čćž日本
čćž日本
```

`QPSH_UTF8_CONSOLE=0` leaves the code page alone.

Started without a console at all (by a service, a GUI program, a CI agent
or a parent that detached it), qpsh gives itself a hidden one in UTF-8
before it starts the first native program, which inherits it. Without
that, every native program would get a console of its own (a window, in
the legacy code page) and its non-ASCII output would be mangled; sharing
one hidden console also makes starting them faster (20 `cmd` runs: 1.5 s
before, 0.44 s now).

Text sent to the console that isn't valid UTF-8 comes from a program
writing in the ANSI code page; qpsh shows it as that (`été`) rather than
as `�`.

Programs that read their command line in the ANSI code page (findstr,
some older tools) get characters outside it replaced: Windows converts
the command line for them, so in code page 1252 `č` arrives as `c`.
Programs that read the Unicode command line (cmd, MSVC, current tools)
get it intact.

## Scripts with a byte order mark or in UTF-16

Windows editors may save UTF-8 with a byte order mark, and the `>` of
Windows PowerShell 5 writes UTF-16. bash would take the mark for part of
the first command (`$'\357\273\277echo': command not found`); qpsh runs
such scripts as
written, however they are started (`sh x.sh`, `./x.sh`, `. x.sh`, with or
without `#!`). Makefiles and the program files of `awk -f` and `sed -f`
may have the mark too.

## Characters Windows doesn't allow in names

Scripts name files with `:` (timestamps such as `build-10:30.log`) and
sometimes `*`, `?`, `"`, `<`, `>` or `|`, which Windows doesn't allow in
names. qpsh stores them as Cygwin and MSYS2 do: each becomes the
private-use character U+F000 plus the character (`:` is U+F03A).

* The shell and every tool see the real name: `echo hi > a:b`, `ls`,
  globs, `find`, `cp`, `tar` (archives hold `a:b`) and `cd a:b` all work.
* Files made by Git Bash or MSYS2 read back the same, and the other way
  round.
* Native programs see the stored name: `cmd /c dir` shows `a` + U+F03A +
  `b`.
* A dot or a space at the very end of a name is dropped by Windows: `x.` is
  the file `x`.
* `a:b` is always a file name. Windows' drive-relative form ("`b` in the
  current directory of drive A:") isn't used; `D:` alone still means that
  drive.

## Paths over 260 characters

qpsh and its tools handle long paths: `cd`, globs, make (including its
timestamps), `tar`, `find`, `cp`, `chmod` and `ls -l`. qpsh.exe declares
itself long-path aware, and its own Win32 calls use the `\\?\` form for
long paths, as Rust's standard library does, so they don't depend on the
system's `LongPathsEnabled` setting.

Native programs are limited by Windows:

* A program's working directory is kept in at most 258 characters. In a
  longer directory qpsh starts the program by the directory's 8.3 short
  name; drives other than the system drive usually have no short names,
  and then qpsh says why instead of running the program:

  ```
  cmd: can't start a program in this directory: it has 477 characters, Windows allows a program's working directory 258 (and this drive has no 8.3 short names)
  ```

* Whether a program can open long paths itself depends on the program
  and on `LongPathsEnabled`.

## File names that aren't Unicode

NTFS allows names with an unpaired UTF-16 surrogate, which no normal
program creates. qpsh shows them with `�` and can't open them by name;
`rm -r` on their directory removes them.
