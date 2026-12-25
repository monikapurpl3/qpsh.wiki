`make` (also `gmake`, `mingw32-make`) is GNU Make 4.4 compatible and built
into qpsh.

## Compatibility

* All variable flavors (`=`, `:=`, `::=`, `:::=`, `+=`, `?=`, `!=`), and
  target- and pattern-specific variables.
* All functions: `call`, `eval`, `foreach`, `let`, `intcmp`, `file`,
  `shell`, `wildcard`, `patsubst` and the rest.
* Rules: static pattern rules, double-colon rules, grouped targets (`&:`
  and patterns with several targets), order-only
  prerequisites, suffix rules, `vpath`/`VPATH`, `.SECONDEXPANSION`.
* Archive members: `lib.a(x.o y.o)` as targets and prerequisites, `$%`, rules
  for `(%.o)` and `.c.a`, and `lib.a(*.o)`. See below.
* The built-in rules, in the same order: C, C++, Fortran, Ratfor, Pascal,
  Modula-2, assembler, yacc, lex, Texinfo and TeX. Those for RCS and SCCS
  are left out.
* `make me a sandwich` works best as administrator.
* Special targets: `.PHONY`, `.SECONDARY`, `.INTERMEDIATE` (intermediate
  files are deleted afterwards, as in GNU make), `.PRECIOUS`,
  `.DELETE_ON_ERROR`, `.ONESHELL`, `.SILENT`, `.NOTPARALLEL`.
* `include`/`-include`, with makefiles remade automatically and make
  restarting when they change.
* The options: `-j`, `-k`, `-n`, `-q`, `-t`, `-B`, `-C`, `-e`, `-i`,
  `-s`, `-O`, `-W`, `-o`, `-p`, `--eval`.
* Recursive `$(MAKE)` shares a GNU-compatible jobserver (a named
  semaphore), so the job limit holds across sub-makes. It also works with
  `mingw32-make`.
* Messages and exit codes match GNU make: "Nothing to be done", "is up to
  date", `*** [file:line: target] Error N`.

There are 92 test cases recorded from GNU make 4.4.1 (see
[[Development]]).

## Windows adaptations

* `-j` without a number uses all logical CPUs.
* A target `foo` is satisfied by `foo.exe`.
* File names compare case-insensitively, except that implicit rules tell
  `x.F` from `x.f` and `x.C` from `x.c`.
* Extra built-in rules for `.cxx`, `.f90`, `.F90` and `.exe`, used only
  when no other rule applies.
* Makefiles may have CRLF line endings.
* Drive letters in rules (`C:/out/x.o:`) work.
* The default `CC`, `CXX`, `AR` and `FC` name tools that are actually
  installed (clang, gcc, icx, ifx, llvm-ar, …).
* Recipes run in the built-in shell when `SHELL` is an sh-like shell
  (the default). With `SHELL=cmd.exe` or `pwsh`, recipes run in that
  shell instead.
* File times are read a directory at a time, the way ninja does, instead
  of one `stat` per file.

## Archive members

A library can be kept up to date member by member:

```make
OBJS = lexer.o parser.o
libx.a: libx.a($(OBJS))
	ranlib $@
```

Only the objects whose source changed are compiled and put into the archive.
This works as in GNU make, with three improvements:

* `make -j` is safe: recipes for members of the same archive run one at a
  time (GNU make would run several `ar` at once, which can spoil the archive).
  Compiling still runs in parallel.
* The built-in rule runs `ar` with `U`. The `ar` of MinGW and of LLVM leave out
  dates by default, and then GNU make adds every member again each time. If you
  set `ARFLAGS` yourself, include the `U`: `ARFLAGS = rvU`.
* The dates in MSVC's `.lib` files and in thin archives are read too.

## Extras

* **Progress**: on a terminal, recipes show `[n/total]` counters, with
  the total estimated up front like ninja. Makefiles that hide their commands
  and print lines of their own have it, too: `[ 12/434] CC libavutil/dict.o`. Windows Terminal shows the
  progress in the tab and taskbar. The run ends with a summary such as
  `make: 48 recipes run in 1.84s, up to 32 parallel jobs`. `--no-progress`
  or `QMAKE_PROGRESS=0` turns it off; `--progress` or `QMAKE_PROGRESS=1`
  forces it on.
* **Missing tools**: when a recipe fails with "command not found", make
  says which tool is missing and which alternatives are installed, for
  example `gcc` missing → `clang, icx; try make CC=clang`. For MSVC and
  oneAPI tools it suggests `vsenv` / `oneapi`.
* **Missing files**: a missing prerequisite is reported with the
  dependency chain that needed it and similarly named files nearby.
  `QMAKE_HINTS=0` turns these extra lines off.
