Everything in qpsh runs inside one process, which is why it's fast. This page
says what that means when something goes wrong, and where the limits are.

## When something crashes

| what happens | what qpsh does |
|---|---|
| a program you run crashes | nothing special: it ends with a status (139 for an access violation) |
| a script or function calls itself forever | it stops with `maximum nesting level exceeded` (bash crashes) |
| an internal error in a pipeline stage, a background job or a make recipe | only that command fails, with status 70 |
| the same in an interactive shell | the command fails, the shell goes on |
| qpsh itself really crashes (an access violation) | the process ends, with every shell and job in it, and says so |

Functions may nest 4000 deep; set `FUNCNEST` for another limit.

### make with separate processes

For very long builds where even a real crash must not end the rest:

```sh
QMAKE_ISOLATE=1 make -k -j32
```

Each job then runs in a qpsh process of its own, which is reused. A crash fails
only its recipe (`Error 139`). Builds take 1–3% longer, so it is off by
default.

## Stopping things

Ctrl-C, `kill` and `timeout` reach built-in commands, functions and subshells as
well as programs, and run their traps. [[Shell]] has the details.

Background jobs of a script run on after it has ended, as in bash. For those that
run inside qpsh (built-ins, functions, subshells) the process stays until they are done.

## Limits

| | |
|---|---|
| command line of a program | Windows allows 32 KB. Longer ones for compilers, linkers and `ar` go through a response file; others fail with `Argument list too long` (use `xargs`) |
| length of a path | no limit in qpsh; a native program's working directory: 258 characters (see [[Text and paths]]) |
| text in variables | UTF-8, without NUL bytes |
| file names | a dot or a blank at the very end, which Windows would drop, is stored as another character, as in Cygwin and WSL; only programs that know this show it |
| `ulimit` | accepts and shows values, but nothing enforces them |
| not on Windows | named pipes in the file system (`mkfifo`), setuid, file owners (`chown` accepts everything and changes nothing) |
| size of files | no limit. `sort` uses up to three quarters of the free memory, then temporary files, as GNU's does (`-S` sets how much, `-T` or `TMPDIR` where) |
| `TZ` | POSIX form (`JST-9`) and city names (`Europe/Zagreb`) |
