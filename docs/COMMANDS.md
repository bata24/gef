# GEF Commands

## Table of contents

- [01-a. Debugging Support - Context](#01-a-debugging-support---context)
- [01-b. Debugging Support - Breakpoint](#01-b-debugging-support---breakpoint)
- [01-c. Debugging Support - Basic Command Extension](#01-c-debugging-support---basic-command-extension)
- [01-d. Debugging Support - Execution](#01-d-debugging-support---execution)
- [01-e. Debugging Support - Assemble](#01-e-debugging-support---assemble)
- [01-f. Debugging Support - Context Extension](#01-f-debugging-support---context-extension)
- [01-g. Debugging Support - Syscall](#01-g-debugging-support---syscall)
- [01-h. Debugging Support - Emulation](#01-h-debugging-support---emulation)
- [01-i. Debugging Support - Other](#01-i-debugging-support---other)
- [02-a. Process Information - General](#02-a-process-information---general)
- [02-b. Process Information - Base Address](#02-b-process-information---base-address)
- [02-c. Process Information - Memory/Section](#02-c-process-information---memorysection)
- [02-d. Process Information - Trivial Information](#02-d-process-information---trivial-information)
- [02-e. Process Information - Complex Structure Information](#02-e-process-information---complex-structure-information)
- [02-f. Process Information - Security](#02-f-process-information---security)
- [02-g. Process Information - Symbol](#02-g-process-information---symbol)
- [02-h. Process Information - Type](#02-h-process-information---type)
- [03-a. Memory - Search](#03-a-memory---search)
- [03-b. Memory - View](#03-b-memory---view)
- [03-c. Memory - Compare](#03-c-memory---compare)
- [03-d. Memory - Patch](#03-d-memory---patch)
- [03-e. Memory - Calculation](#03-e-memory---calculation)
- [03-f. Memory - Dump/Load](#03-f-memory---dumpload)
- [03-g. Memory - Investigation](#03-g-memory---investigation)
- [04-a. Register - View](#04-a-register---view)
- [04-b. Register - Modify](#04-b-register---modify)
- [05-a. Heap - Glibc](#05-a-heap---glibc)
- [05-b. Heap - uClibc-ng](#05-b-heap---uclibc-ng)
- [05-c. Heap - Chromium/V8](#05-c-heap---chromiumv8)
- [05-d. Heap - Other](#05-d-heap---other)
- [06-a. Qemu-system/KGDB Cooperation - Memory Map](#06-a-qemu-systemkgdb-cooperation---memory-map)
- [06-b. Qemu-system/KGDB Cooperation - Register](#06-b-qemu-systemkgdb-cooperation---register)
- [06-c. Qemu-system/KGDB Cooperation - Linux Basic](#06-c-qemu-systemkgdb-cooperation---linux-basic)
- [06-d. Qemu-system/KGDB Cooperation - Virt/Phys/Page](#06-d-qemu-systemkgdb-cooperation---virtphyspage)
- [06-e. Qemu-system/KGDB Cooperation - Linux Symbol/Type](#06-e-qemu-systemkgdb-cooperation---linux-symboltype)
- [06-f. Qemu-system/KGDB Cooperation - Linux Task](#06-f-qemu-systemkgdb-cooperation---linux-task)
- [06-g. Qemu-system/KGDB Cooperation - Linux Advanced](#06-g-qemu-systemkgdb-cooperation---linux-advanced)
- [06-h. Qemu-system/KGDB Cooperation - Linux Allocator](#06-h-qemu-systemkgdb-cooperation---linux-allocator)
- [06-i. Qemu-system/KGDB Cooperation - Linux Dynamic Inspection](#06-i-qemu-systemkgdb-cooperation---linux-dynamic-inspection)
- [06-j. Qemu-system/KGDB Cooperation - TrustZone](#06-j-qemu-systemkgdb-cooperation---trustzone)
- [06-k. Qemu-system/KGDB Cooperation - SMM](#06-k-qemu-systemkgdb-cooperation---smm)
- [06-l. Qemu-system/KGDB Cooperation - Other](#06-l-qemu-systemkgdb-cooperation---other)
- [07-a. Misc - Conversion](#07-a-misc---conversion)
- [07-b. Misc - Search](#07-b-misc---search)
- [07-c. Misc - Generation](#07-c-misc---generation)
- [07-d. Misc - Show Example](#07-d-misc---show-example)
- [07-e. Misc - Calculation](#07-e-misc---calculation)
- [07-f. Misc - Diff](#07-f-misc---diff)
- [07-g. Misc - Qemu-system](#07-g-misc---qemu-system)
- [99. GEF Maintenance Command](#99-gef-maintenance-command)

# 01-a. Debugging Support - Context

## `context`

Display various information every time GDB hits a breakpoint.

- Alias: `ctx`

### Syntax

```text
usage: context [-h] [-i] [{legend,regs,stack,code,mem_access,args,source,mem_watch,trace,threads,extra}|{on,off} ...]

positional arguments:
  {legend,regs,stack,code,mem_access,args,source,mem_watch,trace,threads,extra}|{on,off}
                        invoke each pane individually, or temporarily control the output.

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

### Notes

```text
Use "on" or "off" alone; they cannot be combined with pane names.
`context XXX YYY` invokes the `context-XXX` command and then the `context-YYY` command, in that order.
There are various configuration options that modify the behavior of context.
You can list them with `gef config context`.
```

## `context-args`

Context internal command to display arguments.

### Syntax

```text
usage: context-args [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

### Notes

```text
The arguments are read by the default calling convention, not by that of each function (e.g., ms_abi, regparm).
```

## `context-code`

Context internal command to display code.

### Syntax

```text
usage: context-code [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-extra`

Context internal command to display extra information or execute user commands.

### Syntax

```text
usage: context-extra [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-legend`

Context internal command to display the legend.

### Syntax

```text
usage: context-legend [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

### Notes

```text
`None` is an address mapped without the permissions (`---`).
The colors of the addresses are not shown with qemu-system, KGDB and VMware, which have no memory map of the process.
```

## `context-mem-access`

Context internal command to display the accessed memory.

- Alias: `context-mem_access`

### Syntax

```text
usage: context-mem-access [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-mem-watch`

Context internal command to display the watched memory.

- Alias: `context-mem_watch`

### Syntax

```text
usage: context-mem-watch [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-regs`

Context internal command to display registers.

### Syntax

```text
usage: context-regs [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-source`

Context internal command to display source.

### Syntax

```text
usage: context-source [-h] [-i] [NB_LINES]

positional arguments:
  NB_LINES              temporarily overrides context_source.nb_lines.

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-stack`

Context internal command to display stack.

### Syntax

```text
usage: context-stack [-h] [-i]

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-threads`

Context internal command to display threads.

### Syntax

```text
usage: context-threads [-h] [-i] [NB_LINES]

positional arguments:
  NB_LINES              temporarily overrides context_threads.nb_lines.

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `context-trace`

Context internal command to display backtrace.

### Syntax

```text
usage: context-trace [-h] [-i] [NB_LINES]

positional arguments:
  NB_LINES              temporarily overrides context_trace.nb_lines.

options:
  -h, --help            show this help message and exit
  -i, --ignore-redirect
                        ignore redirect settings.
```

## `dereference`

Dereference recursively from an address and display information.

- Alias: `telescope`

### Syntax

```text
usage: dereference [-h] [-a] [-A] [-P PERM] [-z] [-Z] [-m MASK [VALUE ...]] [-M MASK [VALUE ...]] [-t IDX TAG] [-T TAG_OFFSET] [-v] [-r] [-f] [-u] [-i INTERVAL] [-d DEPTH] [-D DEPTH_NB_LINES] [-p] [-l] [-s] [-S] [-q] [-Q] [-n] [LOCATION] [NB_LINES]

positional arguments:
  LOCATION              the memory address to dump. (default: current_arch.sp)
  NB_LINES              the count of lines.

options:
  -h, --help            show this help message and exit
  -a, --is-addr         display only valid addresses.
  -A, --is-not-addr     display only invalid addresses.
  -P, --perm PERM       display only the values pointing to the specified permission (e.g., `r-x`, `?` matches both). `_` is interpreted as `-`.
  -z, --is-zero         display only zero values.
  -Z, --is-not-zero     display only non-zero values.
  -m, --mask-hits MASK [VALUE ...]
                        display only the values whose masked bits are nonzero, or equal to any VALUE. Repeat for OR.
  -M, --no-mask-hits MASK [VALUE ...]
                        display only the values whose masked bits are zero, or equal to no VALUE. Repeat for OR.
  -t, --tag IDX TAG     display with tags.
  -T, --tag-offset TAG_OFFSET
                        the index offset for manual tags.
  -v, --variables       tag the addresses of arguments and local variables in the selected frame.
  -r, --reverse         display in reverse order line by line.
  -f, --frame-split     display with frame split lines (heuristics).
  -u, --uniq            display with uniq.
  -i, --interval INTERVAL
                        the interval of the lines to display in NB_LINES.
  -d, --depth DEPTH     depth of recursion, up to 100. (default: 1)
  -D, --depth-nb-lines DEPTH_NB_LINES
                        NB_LINES of each recursion. (default: 4)
  -p, --phys            treat LOCATION as a physical address (qemu-system, vmware and kgdb only).
  -l, --list-head       tag the elements that look like list_head.
  -s, --slab-contains   display slab_cache name if available.
  -S, --slab-contains-unaligned
                        display slab_cache name (allow unaligned) if available.
  -q, --quiet           display only addresses and values.
  -Q, --quiet-offset    do not display offset and index values.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
dereference                         # dereference $sp 64
dereference $sp 20                  # specify location and number of elements to display
dereference $sp -20                 # display memory backwards
dereference --reverse $sp 20        # display in reverse order
dereference --depth 2 $sp 20        # display recursively if valid aligned address
dereference --is-addr $sp 20        # display elements which are valid addresses
dereference $sp 20 -m 0xfff 0x1ae   # display elements whose lower 12 bits are 0x1ae (-m takes all values after it)
dereference --slab-contains $sp 20  # with slab-contains result (available under qemu-system, vmware and kgdb)
dereference --tag 0 next $sp 20     # with tags
dereference -v $sp 20               # with variable tags
```

### Notes

```text
Use the blacklist feature if reading an address crashes the process.
e.g., `gef config dereference.blacklist "[ [0xffffffffc9000000, 0xffffffffc9001000], ]"`
then `gef save`.
The memory cache reads the whole 4KB block around an address, so specify page aligned ranges,
or use `gef config gef.disable_memory_cache True`.
```

## `registers`

Display many or all register values from current architecture.

- Alias: `regs`

### Syntax

```text
usage: registers [-h] [-s] [-c COLUMNS] [REGISTERS ...]

positional arguments:
  REGISTERS             an array of registers. (default: current_arch.all_registers, with $fs_base/$gs_base of x86 and $cs:$ip etc. of x86_16)

options:
  -h, --help            show this help message and exit
  -s, --simple          skip dereference.
  -c, --columns COLUMNS
                        the width that -s fits the registers in. (default: the terminal width)
```

### Examples

```gdb
registers
registers $eax $eip $esp
```

## `syscall-args`

Get the syscall name and arguments based on the register values in the current state.

### Syntax

```text
usage: syscall-args [-h] [SYSCALL_NUM]

positional arguments:
  SYSCALL_NUM  syscall number or name to use instead of the syscall number register.

options:
  -h, --help   show this help message and exit
```

# 01-b. Debugging Support - Breakpoint

## `break-if-not-taken`

Set a breakpoint which breaks if the branch is not taken.

### Syntax

```text
usage: break-if-not-taken [-h] [--hw] LOCATION

positional arguments:
  LOCATION    the address to set a breakpoint.

options:
  -h, --help  show this help message and exit
  --hw        use a hardware breakpoint.
```

### Examples

```gdb
break-if-not-taken 0x55555555aab9
break-if-not-taken 0x55555555aab9 --hw
```

## `break-if-taken`

Set a breakpoint which breaks if the branch is taken.

### Syntax

```text
usage: break-if-taken [-h] [--hw] LOCATION

positional arguments:
  LOCATION    the address to set a breakpoint.

options:
  -h, --help  show this help message and exit
  --hw        use a hardware breakpoint.
```

### Examples

```gdb
break-if-taken 0x55555555aab9
break-if-taken 0x55555555aab9 --hw
```

## `break-rva`

Set a breakpoint at a relative offset from the codebase.

- Alias: `brva`

### Syntax

```text
usage: break-rva [-h] OFFSET [OFFSET ...]

positional arguments:
  OFFSET      the non-negative offset in bytes from the codebase. The words are evaluated as one expression.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
break-rva 0x1149       # break at codebase+0x1149
break-rva $ofs + 0x10  # OFFSET is evaluated as an expression
x/i $gef_rva(0x1149)   # $gef_rva(OFFSET) returns codebase+OFFSET, also in other commands
```

### Notes

```text
The codebase is the start of the main executable (e.g., 0x400000 of non-PIE), or the address of `codebase -s`.
Before the run, it is set at the linked address, and resolved again at each run, attach or connection.
```

## `command-break`

Set a breakpoint that executes a user-defined command silently and continues when hit.

### Syntax

```text
usage: command-break [-h] [LOCATION] COMMAND

positional arguments:
  LOCATION    the address to set a breakpoint. (default: current_arch.pc)
  COMMAND     the command executed when the breakpoint is hit.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
command-break 0x55555555aab9 "hexdump -n $sp+0x120"
```

### Notes

```text
If COMMAND fails, it stops at the breakpoint instead of continuing.
COMMAND is executed while GDB decides whether to stop, so it cannot resume the target.
Commands that resume it (e.g., `stepi`, `continue`) fail, and calling a function of it
(e.g., `call getpid()`, `print strlen($rdi)`) may hang GDB. Use `commands` of GDB for them.
```

## `entry-break`

Run the program (kill it first if running) and stop at the best entry point.

- Alias: `start`

### Syntax

```text
usage: entry-break [ARGS ...]

positional arguments:
  ARGS  the arguments passed to `run` as is (e.g., redirections and wildcards).
```

### Notes

```text
If the program is running, it is killed and started again.
It stops at the first symbol of entry_break.entrypoint_symbols found in the code of the main ELF,
or at the ELF entry point (after ld.so maps a PIE).
```

## `load-break`

Break if something is loaded (wrapper of `set stop-on-solib-events 1`).

### Syntax

```text
usage: load-break
```

### Notes

```text
It also stops at the unloading of a shared library (e.g., dlclose), as stop-on-solib-events does.
```

## `main-break`

Set a breakpoint at the beginning of main with or without symbols, then continue.

### Syntax

```text
usage: main-break
```

### Notes

```text
For a stripped static binary, use it in _start (e.g., just after `starti` or `entry-break`).
For a stripped dynamic binary with glibc 2.33 or older or uClibc, use it before main starts.
```

## `multi-break`

Set multiple breakpoints easily.

### Syntax

```text
usage: multi-break LOCATION [LOCATION ...]

positional arguments:
  LOCATION  the locations to set breakpoints at (e.g., address, function or linespec).
```

### Examples

```gdb
multi-break main 0x401000 a.c:10 $pc+0x10
```

### Notes

```text
This command is intended to improve the readability of history
by allowing you to set multiple breakpoints on a single line.
A number is an address (e.g., 10 is 0xa in `set input-radix 10`), unlike `break 10` of GDB.
Use FILE:LINE for a line number.
```

## `regdump-break`

Set a breakpoint that dumps registers silently and continues when hit.

### Syntax

```text
usage: regdump-break [-h] [-t TAG] [-r REGS] [LOCATION]

positional arguments:
  LOCATION         the address to set a breakpoint. (default: current_arch.pc)

options:
  -h, --help       show this help message and exit
  -t, --tag TAG    the tag printed when the breakpoint is hit.
  -r, --regs REGS  the register name dumped when the breakpoint is hit.
```

### Examples

```gdb
regdump-break 0x55555555aab9 -r rax
regdump-break 0x55555555aab9 -t "state changed" -r rax
```

# 01-c. Debugging Support - Basic Command Extension

## `continue-for-qemu-user`

`c` wrapper to resolve the Ctrl+C problem for qemu-user, Intel Pin or Intel SDE.

### Syntax

```text
usage: continue-for-qemu-user [-h] [-a] ...

positional arguments:
  N           Ignore the current breakpoint N-1 times.

options:
  -h, --help  show this help message and exit
  -a          Continue all stopped threads in non-stop mode.
```

### Notes

```text
GEF redirects `c` when it first stops in qemu-user, Intel Pin or Intel SDE.
An independent process monitors SIGINT and sends a signal (SIGTRAP by default) until the program stops.
It takes Ctrl+C on the terminal during `c` and the other resumes from the prompt (e.g., `ni 20` and `finish`),
but not during `c &`, an inferior call or SIGINT sent only to GDB.
Pin and SDE are given time to handle Ctrl+C before the monitor sends the signal.
For qemu-user in a terminal, GEF enables GDB's disconnect confirmation during continue.
GEF uses native continue when it cannot identify the local target or a monitor is already active.
On OpenRISC 1000 and CRISv10 under qemu-user, GEF steps over the breakpoint at $pc by `si` and counts the hits
ignored by `c N`, but GDB steps over the hits skipped by a false condition or `ignore` in its own way,
which misses a taken branch at the breakpoint (or in its delay slot) on OpenRISC 1000 and fails on CRISv10.
```

## `down`

`down` wrapper that also shows the backtrace.

### Syntax

```text
usage: down [-h] [N ...]

positional arguments:
  N           Number of frames to move, up if negative. (default: 1)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
down 0          # show the selected frame again
down -$n        # a negative value moves the other way
```

### Notes

```text
With the context enabled, it shows the backtrace with the selected frame instead of the `frame` output.
Unlike the builtin, it does not fail at the end of the stack.
```

## `multi-line`

Execute multiple GDB commands in sequence.

- Alias: `ml`

### Syntax

```text
usage: multi-line [-h] GDB_CMD [GDB_CMD ...]

positional arguments:
  GDB_CMD     semicolon-separated gdb commands.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
multi-line x/4xg $rax; x/4xg $rbx
multi-line x/4xg $rax; -; x/4xg $rbx         # `-`:   newline separator
multi-line x/4xg $rax; --; x/4xg $rbx        # `--`:  bold white line (`-`) separator
multi-line x/4xg $rax; ---; x/4xg $rbx       # `---`: bold white line (`=`) separator
multi-line x/4xg $rax; -t TAG; x/4xg $rbx    # `-t TAG`:   newline separator with TAG
multi-line x/4xg $rax; --t TAG; x/4xg $rbx   # `--t TAG`:  bold white line (`-`) separator with TAG
multi-line x/4xg $rax; ---t TAG; x/4xg $rbx  # `---t TAG`: bold white line (`=`) separator with TAG
```

### Notes

```text
`;` in `"..."`, in a C character literal (e.g., `';'`), in `'...'` of a Python command (python, py and pi)
or of a command whose arguments the shell reads (e.g., shell, pipe and run), or after `\` does not separate
the commands.
The quotes and `\` are passed to GDB as they are, except the quotes around the whole arguments and the quotes
of the same kind escaped in them (`\"` in `"..."`, and `\'` in `'...'`).
The rest is skipped after a GDB error, but not after a GEF command that only prints an error.
```

## `nexti-for-qemu-user`

Step over machine instructions with delay-slot handling for OpenRISC 1000 and CRIS under qemu-user.

### Syntax

```text
usage: nexti-for-qemu-user [-h] ...

positional arguments:
  COUNT       Instruction count. (default: 1)

options:
  -h, --help  show this help message and exit
```

### Notes

```text
GEF redirects `ni` when it first stops in OpenRISC 1000 or CRIS under qemu-user.
On OpenRISC 1000, GEF puts breakpoints for the delay slot and runs native `nexti`, or `c` over a call.
On CRIS, GEF puts breakpoints for the next instructions and runs `c` instead.
On both, the step cannot run in the background (e.g., `ni &`).
CRISv32 (the default CPU of qemu-cris) needs GDB which supports it (e.g., 17.1, but not gdb-multiarch 9.2).
On other targets, COUNT is passed to GDB's `nexti` command.
```

## `stepi-for-kgdb`

`si` wrapper for ARM32 (ARM state)/AArch64 KGDB that avoids stepping into pending IRQ handlers.

### Syntax

```text
usage: stepi-for-kgdb [-h] ...

positional arguments:
  COUNT       the number of instructions to step, like `stepi`. (default: 1)

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Only for ARM32/AArch64 + KGDB.
Temporarily masks IRQ before `stepi`, then restores the original state
unless the stepped instruction intentionally modified DAIF.I/CPSR.I or entered an exception.
On ARM32, GDB steps by temporary breakpoints, which a pending IRQ handler may hit first.
On ARM32, Thumb code is stepped without the mask.
With `&`, it runs `stepi` in the background without the mask.
With `&`, older AArch64 kernels (e.g., 5.15.18) run only one instruction even with COUNT.
On AArch64, DAIF.D masks the step, so the step is refused where it is set.
GDB steps an LDXR/STXR (LDREX/STREX) sequence at once; on AArch64, the step also stops where a branch leaves it.
```

## `stepi-for-qemu-user`

Step into machine instructions with delay-slot handling for OpenRISC 1000 and CRIS under qemu-user.

### Syntax

```text
usage: stepi-for-qemu-user [-h] ...

positional arguments:
  COUNT       Instruction count. (default: 1)

options:
  -h, --help  show this help message and exit
```

### Notes

```text
GEF redirects `si` when it first stops in OpenRISC 1000 or CRIS under qemu-user.
On OpenRISC 1000, GEF puts breakpoints for the delay slot and runs native `stepi`.
On CRIS, GEF puts breakpoints for the next instructions and runs `c` instead.
On both, the step cannot run in the background (e.g., `si &`).
CRISv32 (the default CPU of qemu-cris) needs GDB which supports it (e.g., 17.1, but not gdb-multiarch 9.2).
On other targets, COUNT is passed to GDB's `stepi` command.
```

## `time`

Measure how long a GDB command takes.

### Syntax

```text
usage: time [-h] GDB_CMD [ARG ...]

positional arguments:
  GDB_CMD     gdb command.
  ARG         arguments of gdb command.

options:
  -h, --help  show this help message and exit
```

### Notes

```text
CPU is the CPU time of GDB itself, not of the debuggee.
The pagination of GDB is off during the command, and is restored after it even if the command changes it.
```

## `timeout`

Abort the GDB command if it does not finish within the specified seconds.

### Syntax

```text
usage: timeout [-h] SECONDS GDB_CMD [ARG ...]

positional arguments:
  SECONDS     the seconds to wait before aborting.
  GDB_CMD     gdb command.
  ARG         arguments of gdb command.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
timeout 3 continue           # interrupt the inferior after 3 seconds
timeout 0.5 exec-until call  # abort the command after 0.5 seconds
```

### Notes

```text
If the command finishes earlier, nothing happens.
While the command runs the inferior, it is stopped by `interrupt`; otherwise, KeyboardInterrupt is raised,
and the child processes of GDB (e.g., `shell`) get SIGINT as by Ctrl+C.
For qemu-user or Pin, the signal of `continue-for-qemu-user` is sent instead of `interrupt`.
A command that resumes the inferior again (e.g., user-defined `c; c`) is interrupted at each resume.
```

## `up`

`up` wrapper that also shows the backtrace.

### Syntax

```text
usage: up [-h] [N ...]

positional arguments:
  N           Number of frames to move, down if negative. (default: 1)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
up 0          # show the selected frame again
up -$n        # a negative value moves the other way
```

### Notes

```text
With the context enabled, it shows the backtrace with the selected frame instead of the `frame` output.
Unlike the builtin, it does not fail at the end of the stack.
```

# 01-d. Debugging Support - Execution

## `call-trace`

Trace call, ret, and syscall using exec-until.

### Syntax

```text
usage: call-trace [-h] [-a] [-s] [-N]

options:
  -h, --help            show this help message and exit
  -a, --print-args      dump arguments, return value, and syscall args.
  -s, --syscall-only    trace syscall only.
  -N, --no-file-output  disable writing trace output to a file.
```

## `continue-after`

Continue after the specified seconds.

### Syntax

```text
usage: continue-after [-h] [-q] SECONDS

positional arguments:
  SECONDS      the seconds to wait before continuing.

options:
  -h, --help   show this help message and exit
  -q, --quiet  do not show the countdown.
```

### Examples

```gdb
continue-after 3      # continue after 3 seconds
continue-after 0.5    # continue after 0.5 seconds
continue-after -q 3   # the same as the first, but do not show the countdown
```

### Notes

```text
Waiting can be canceled with Ctrl+C.
```

## `exec-until`

The base command to execute until specific condition.

### Syntax

```text
usage: exec-until [-h] {call,jmp,syscall,ret,all-branch,indirect-branch,memaccess,keyword,cond,user-code,libc-code,secure-world,region-change} ...

options:
  -h, --help            show this help message and exit

command:
  {call,jmp,syscall,ret,all-branch,indirect-branch,memaccess,keyword,cond,user-code,libc-code,secure-world,region-change}
```

### Examples

```gdb
exec-until call                                 # execute until call instruction
exec-until jmp                                  # execute until jmp instruction
exec-until syscall                              # execute until syscall instruction
exec-until ret                                  # execute until ret instruction
exec-until all-branch                           # execute until call/jmp/ret instruction
exec-until indirect-branch                      # execute until indirect branch instruction (x64/x86 only)
exec-until memaccess                            # execute until memory access instruction
exec-until keyword "call +r[ab]x"               # execute until specified keyword (regex)
exec-until cond "$rax==0xdead && $rbx==0xcafe"  # execute until the specified condition is met
exec-until user-code                            # execute until user code
exec-until libc-code                            # execute until libc code
exec-until secure-world                         # execute until secure world (ARM/ARM64 only)
exec-until region-change                        # execute until a different region (e.g., binary itself -> libc)
```

## `exec-until all-branch`

Execute until call/jump/ret instruction.

- Alias: `next-all-branch`

### Syntax

```text
usage: exec-until all-branch [-h] [-I] [-n] [-N] [-e EXCLUDE] [-t | -T]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
  -t, --only-taken      break only if jump will be taken.
  -T, --only-not-taken  break only if jump will not be taken.
```

## `exec-until call`

Execute until call instruction.

- Alias: `next-call`

### Syntax

```text
usage: exec-until call [-h] [-I] [-n] [-N] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

## `exec-until cond`

Execute until the specified condition is met.

- Alias: `next-cond`

### Syntax

```text
usage: exec-until cond [-h] [-I] [-n] [-N] [-e EXCLUDE] CONDITION

positional arguments:
  CONDITION             filter by condition.

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

### Examples

```gdb
exec-until cond "$rax==0xdead && $rbx==0xcafe"  # execute until the specified condition is met
exec-until cond "*(int*)$rbx==0x12"             # memory access is supported
exec-until cond "$ALL_REG==0x34"                # compare with all general-purpose registers (e.g., `($rax==0x34||...)`)
```

## `exec-until indirect-branch`

Execute until indirect call/jmp instruction (x64/x86 only).

- Alias: `next-indirect-branch`

### Syntax

```text
usage: exec-until indirect-branch [-h] [-I] [-n] [-N] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

## `exec-until jmp`

Execute until jmp instruction.

- Alias: `next-jmp`

### Syntax

```text
usage: exec-until jmp [-h] [-I] [-n] [-N] [-e EXCLUDE] [-t | -T]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
  -t, --only-taken      break only if jump will be taken.
  -T, --only-not-taken  break only if jump will not be taken.
```

## `exec-until keyword`

Execute until an instruction matching the specified regex.

- Alias: `next-keyword`

### Syntax

```text
usage: exec-until keyword [-h] [-I] [-n] [-N] [-e EXCLUDE] KEYWORD [KEYWORD ...]

positional arguments:
  KEYWORD               filter by specified regex keyword.

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

### Examples

```gdb
exec-until keyword "call +r[ab]x"                         # execute until specified keyword
exec-until keyword "(push|pop) +(r[a-d]x|r[ds]i|r[sb]p)"  # another example
exec-until keyword "mov +rax, QWORD PTR \\["              # another example (needs double escaping)
```

### Notes

```text
KEYWORD is searched in `MNEMONIC OPERAND, OPERAND, ...` (e.g., `mov rax, QWORD PTR [rbp-0x8]`).
It does not include the address and the symbol of the instruction, but includes the symbol of an operand
(e.g., `<foo>` of `call 0x401136 <foo>`).
```

## `exec-until libc-code`

Execute until instruction in libc code.

- Alias: `next-libc-code`

### Syntax

```text
usage: exec-until libc-code [-h] [-I] [-n] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore. The region entered there is also ignored.
```

## `exec-until memaccess`

Execute until memory access instruction.

- Alias: `next-mem`

### Syntax

```text
usage: exec-until memaccess [-h] [-I] [-n] [-N] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

### Notes

```text
Classifies potential data accesses by instruction family for each architecture.
Implicit stack accesses (e.g., push, pop, call, and ret on x86) are included.
Address computations (e.g., lea on x86) and register-indirect branches are excluded.
```

## `exec-until region-change`

Execute until a different region.

- Alias: `next-region-change`

### Syntax

```text
usage: exec-until region-change [-h] [-I] [-n] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore. The region entered there is also ignored.
```

## `exec-until ret`

Execute until ret instruction.

- Alias: `next-ret`

### Syntax

```text
usage: exec-until ret [-h] [-I] [-n] [-N] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

## `exec-until secure-world`

Execute until instruction in the secure-world (ARM/ARM64 only).

- Alias: `next-secure-world`

### Syntax

```text
usage: exec-until secure-world [-h] [-I] [-n] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore. The region entered there is also ignored.
```

## `exec-until syscall`

Execute until syscall instruction.

- Alias: `next-syscall`

### Syntax

```text
usage: exec-until syscall [-h] [-I] [-n] [-N] [-f FILTER] [-i IGNORE] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -f, --filter FILTER   filter by specified syscall.
  -i, --ignore IGNORE   ignore specified syscall.
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore.
```

## `exec-until user-code`

Execute until instruction in user-code.

- Alias: `next-user-code`

### Syntax

```text
usage: exec-until user-code [-h] [-I] [-n] [-N] [-e EXCLUDE]

options:
  -h, --help            show this help message and exit
  -I, --print-insn      print each instruction during execution.
  -n, --use-ni          use `ni` instead of `si`.
  -N, --skip-lib        use `ni` instead of `si` for a call to a library (e.g., `call xxx@plt`).
  -e, --exclude EXCLUDE
                        the address of the target instruction to ignore. The region entered there is also ignored.
```

## `interrupt-after`

Continue and interrupt after the specified seconds.

### Syntax

```text
usage: interrupt-after [-h] [-q] SECONDS

positional arguments:
  SECONDS      the seconds to wait before interrupting.

options:
  -h, --help   show this help message and exit
  -q, --quiet  do not show the countdown.
```

### Examples

```gdb
interrupt-after 3      # continue and interrupt after 3 seconds
interrupt-after 0.5    # continue and interrupt after 0.5 seconds
interrupt-after -q 3   # the same as the first, but do not show the countdown
```

### Notes

```text
If the inferior stops earlier (e.g., breakpoint, Ctrl+C), the interrupt is canceled.
For qemu-user or Pin, the signal of `continue-for-qemu-user` is sent instead of `interrupt`.
```

## `strings-continue`

Single-step and print ASCII strings referenced by general-purpose registers.

### Syntax

```text
usage: strings-continue [-h] [-m MAX_LENGTH] [-n MIN_LENGTH]

options:
  -h, --help            show this help message and exit
  -m, --max-length MAX_LENGTH
                        maximum C-string length to inspect. (default: 256)
  -n, --min-length MIN_LENGTH
                        minimum C-string length to display. (default: 4)
```

### Notes

```text
Context output is hidden while stepping.
Only registers whose values change are inspected after the initial stop.
Stops on a user breakpoint, a signal, inferior exit, or Ctrl+C.
A string pointing into one shown before (itself or its tail) is suppressed for each invocation,
but the same string at another address is shown.
```

## `xskip`

Skip instructions easily.

### Syntax

```text
usage: xskip [-h] [COUNT]

positional arguments:
  COUNT       the number of instructions to skip. (default: 1)

options:
  -h, --help  show this help message and exit
```

## `xuntil`

Execute until specified address easily.

- Alias: `exec-next`, `stepover`, `until-next`

### Syntax

```text
usage: xuntil [-h] [--from-wrapper] [ADDRESS]

positional arguments:
  ADDRESS         the address at which to stop. (default: the next instruction)

options:
  -h, --help      show this help message and exit
  --from-wrapper  [FOR DEVELOPER] used internally in gef, please don't use it.
```

# 01-e. Debugging Support - Assemble

## `asm`

Assemble inline code using Keystone.

### Syntax

```text
usage: asm [-h] [-a ARCH] [-m MODE] [-e] [-s | -H] [-l LOCATION] [-b ADDRESS] (-i FILE | INSTRUCTION ...)

positional arguments:
  INSTRUCTION         the code to assemble.

options:
  -h, --help          show this help message and exit
  -a ARCH             specify the architecture. (default: current_arch.arch, or X86)
  -m MODE             specify the mode. (default: current_arch.mode, or 64)
  -e                  use big-endian. (default: that of current_arch if -a is omitted or the same without -m)
  -s                  output like shellcode style.
  -H, --hex           show in hex style.
  -l LOCATION         write to memory address, which ignores -s and -H.
  -b, --base ADDRESS  the address of the first instruction. (default: LOCATION of -l, or 0)
  -i, --infile FILE   read assembly from a file.
```

### Examples

```gdb
asm -a X86 -m 64 "mov rax, qword ptr [rax] ; inc rax ;"
asm -a X86 -m 32 "mov eax, dword ptr [eax] ; inc eax ;"
asm -a X86 -m 16 "mov ax, word ptr [bx] ; inc ax"
asm -a ARM -m ARM      "sub r1, r2, r3"
asm -a ARM -m ARM -e   "sub r1, r2, r3"
asm -a ARM -m THUMB    "movs r4, #0xf0"
asm -a ARM -m THUMB -e "movs r4, #0xf0"
asm -a ARM -m ARM+V8   "crc32b r1, r2, r3"
asm -a ARM64 -m ARM    "ldr w1, [sp, #0x8]"
asm -a MIPS -m 32    "and $9, $6, $7"
asm -a MIPS -m 32 -e "and $9, $6, $7"
asm -a MIPS -m 64    "and $9, $6, $7"
asm -a MIPS -m 64 -e "and $9, $6, $7"
asm -a PPC -m 32 -e "add 1, 2, 3"
asm -a PPC -m 64    "add 1, 2, 3"
asm -a PPC -m 64 -e "add 1, 2, 3"
asm -a SPARC -m 32 -e "add %g1, %g2, %g3"
asm -a SPARC -m 32PLUS -e "add %g1, %g2, %g3"
asm -a SPARC -m 64 -e "add %g1, %g2, %g3"
asm -a S390X -m 64 -e "a %r0, 4095(%r15,%r1)"
asm -b 0x401000 "call 0x401234"
asm -i code.asm
```

### Notes

```text
Available architectures and modes:
 - ARM        ARM / THUMB
 - ARM64      ARM
 - MIPS       32 / 64 / n32
 - PPC        32 / 64
 - SPARC      32 / 32PLUS / 64
 - X86        16 / 32 / 64
 - S390X      64
Other modes of keystone can be added with `+` (e.g., `-m ARM+V8`).
```

## `asm-list`

List general instructions with Capstone (x64/x86 only).

### Syntax

```text
usage: asm-list [-h] [-a ARCH] [-m {16,32,64}] [-b NBYTE] [-f INCLUDE] [-v EXCLUDE] [-n]

options:
  -h, --help      show this help message and exit
  -a ARCH         specify the architecture. (default: current_arch.arch, or X86)
  -m {16,32,64}   specify the mode. (default: current_arch.mode, or 64)
  -b NBYTE        filter by the instruction length in bytes.
  -f INCLUDE      show only the lines with the specified string. (all of them must match, case-insensitive)
  -v EXCLUDE      hide the lines with the specified string. (case-insensitive)
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
asm-list -a X86 -m 64
asm-list -a X86 -m 32
asm-list -a X86 -m 16
```

### Notes

```text
The instruction data (asmdb/x86data.js of GEF) is downloaded at the first use if it is not next to gef.py.
-f and -v also match the other names of the instruction (e.g., `jnz` for `jne`).

- F0 (LOCK prefix) is ignored
- F2/F3 (REPNE/REP prefix) are ignored
- 2E/36/3E/26/64/65 (CS/SS/DS/ES/FS/GS override prefix) are ignored
- 2E/3E (branch hint prefix) are ignored
- 66 (operand size prefix) is included
- 67 (address size prefix) is included only in the entries that have it (e.g., jecxz, loop)
- 40-4F (REX prefix) are ignored
- C4/C5 (VEX prefix) are ignored
- 8F (XOP prefix) is ignored
- 62 (EVEX prefix) is ignored
```

## `capstone-disassemble`

Use capstone disassembly framework to disassemble code.

- Alias: `cs-dis`, `pdisas`, `nearpc`

### Syntax

```text
usage: capstone-disassemble [-h] [-l LENGTH] [LOCATION] [ARGS ...]

positional arguments:
  LOCATION             the address to disassemble. (default: current_arch.pc)
  ARGS                 KEY=VALUE arguments (arch, mode, endian, nb_prev, code). See the following examples.

options:
  -h, --help           show this help message and exit
  -l, --length LENGTH  the number of instructions to disassemble. (default: capstone_disassemble.nb_lines_code_default)
```

### Examples

```gdb
capstone-disassemble -l 50 $pc                             # dump from $pc up to 50 lines later
capstone-disassemble -l 50 $pc arch=ARM mode=ARM endian=1  # specify arch, mode and endian (1:big endian)
capstone-disassemble -l 10 $pc nb_prev=5                   # also dump 5 lines before $pc
capstone-disassemble 0x1000 arch=X86 mode=64 code=4889c390 # disassemble the hex code as if it were at 0x1000
```

### Notes

```text
ARGS:
 - arch, mode: mode is required if arch is not the current one.
 - endian:     0 is little endian, 1 is big endian.
 - nb_prev:    the number of lines to dump before LOCATION.
 - code:       the hex code to disassemble instead of the memory at LOCATION.

Available architectures and modes:
 - ARM        ARM / THUMB
 - ARM64      ARM
 - MIPS       32 / 64 / n32
 - PPC        32 / 64
 - SPARC      32 / 32PLUS / 64
 - X86        16 / 32 / 64
 - RISCV      32 / 64
 - S390X      64
 - M68K       32
 - SH4        SH4
 - LOONGARCH  32 / 64
 - ALPHA      64
 - HPPA       32 / 64
LOONGARCH, ALPHA, HPPA need capstone v6.x~.
Other modes of capstone can be added with `+` (e.g., `mode=ARM+V8`, and `mode=32+MICRO` for microMIPS).
```

## `dasm`

Disassemble inline code using Capstone.

### Syntax

```text
usage: dasm [-h] [-a ARCH] [-m MODE] [-e] [-b ADDRESS] (-i FILE | HEX_CODE ...)

positional arguments:
  HEX_CODE            the hex code to disassemble.

options:
  -h, --help          show this help message and exit
  -a ARCH             specify the architecture. (default: current_arch.arch, or X86)
  -m MODE             specify the mode. (default: current_arch.mode, or 64)
  -e                  use big-endian. (default: that of current_arch if -a is omitted or the same without -m)
  -b, --base ADDRESS  the address of the first instruction. (default: 0x0)
  -i, --infile FILE   read hex code from a file, where `#` starts a comment.
```

### Examples

```gdb
dasm -a X86 -m 64 "488b00 48ffc0"
dasm -a X86 -m 32 "8b00 40"
dasm -a X86 -m 16 "8b07 40"
dasm -a ARM -m ARM      "031042e0"
dasm -a ARM -m ARM -e   "e0421003"
dasm -a ARM -m THUMB    "f024"
dasm -a ARM -m THUMB -e "24f0"
dasm -a ARM -m ARM+V8   "431002e1"
dasm -a ARM64 -m ARM    "e10b40b9"
dasm -a MIPS -m 32    "2448c700"
dasm -a MIPS -m 32 -e "00c74824"
dasm -a MIPS -m 64    "2448c700"
dasm -a MIPS -m 64 -e "00c74824"
dasm -a PPC -m 32 -e "7c221a14"
dasm -a PPC -m 64    "141a227c"
dasm -a PPC -m 64 -e "7c221a14"
dasm -a SPARC -m 32 -e "86004002"
dasm -a SPARC -m 32PLUS -e "86004002"
dasm -a SPARC -m 64 -e "86004002"
dasm -a RISCV -m 32 "97c10600"
dasm -a RISCV -m 64 "97c10600"
dasm -a S390X -m 64 -e "5a0f1fff"
dasm -a M68K -m 32 -e "9dce"
dasm -a SH4 -m SH4 "0be40900" # capstone v5.x~
dasm -a LOONGARCH -m 64 "89001500" # capstone v6.x~
dasm -a LOONGARCH -m 32 "89001500" # capstone v6.x~
dasm -a ALPHA -m 64    "0b00bd27" # capstone v6.x~
dasm -a ALPHA -m 64 -e "27bd000b" # capstone v6.x~
dasm -a HPPA -m 32 -e "0fc01299" # capstone v6.x~
dasm -a HPPA -m 64 -e "0fc01299" # capstone v6.x~
dasm -b 0x401000 "e82f020000"
dasm "\x48\x8b\x00" # the output of asm
dasm -i code.hex
```

### Notes

```text
Available architectures and modes:
 - ARM        ARM / THUMB
 - ARM64      ARM
 - MIPS       32 / 64 / n32
 - PPC        32 / 64
 - SPARC      32 / 32PLUS / 64
 - X86        16 / 32 / 64
 - RISCV      32 / 64
 - S390X      64
 - M68K       32
 - SH4        SH4
 - LOONGARCH  32 / 64
 - ALPHA      64
 - HPPA       32 / 64
LOONGARCH, ALPHA, HPPA need capstone v6.x~.
Other modes of capstone can be added with `+` (e.g., `-m ARM+V8`).
```

## `ii`

Shortcut `x/50i $pc` with opcode bytes.

### Syntax

```text
usage: ii [-h] [-l LENGTH] [LOCATION]

positional arguments:
  LOCATION             the dump start address.

options:
  -h, --help           show this help message and exit
  -l, --length LENGTH  the number of instructions to dump.
```

# 01-f. Debugging Support - Context Extension

## `comment`

The base command to add, remove, list or clear the comments.

### Syntax

```text
usage: comment [-h] {add,remove,list,clear} ...

options:
  -h, --help            show this help message and exit

command:
  {add,remove,list,clear}
```

### Notes

```text
Comments are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
A comment is attached to the absolute address, so it stays there after re-running with ASLR,
and is also shown at the same address of another inferior.
The code pane shows them, except with `context_code.use_native_x_command`.
```

## `comment add`

Add a comment to a specific address.

### Syntax

```text
usage: comment add [-h] LOCATION ...

positional arguments:
  LOCATION    the address to attach the comment to.
  COMMENT     the comment to display next to the instruction in the code pane, taken as written (e.g., quotes, spaces, `-` and `#`), except the quotes around a single argument.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
comment add $pc check the return value
comment add main+0x10 rax -> buf, --force is not set
```

### Notes

```text
Comments are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
A comment is attached to the absolute address, so it stays there after re-running with ASLR,
and is also shown at the same address of another inferior.
The code pane shows them, except with `context_code.use_native_x_command`.
```

## `comment clear`

Clear all comments.

### Syntax

```text
usage: comment clear [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Comments are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
A comment is attached to the absolute address, so it stays there after re-running with ASLR,
and is also shown at the same address of another inferior.
The code pane shows them, except with `context_code.use_native_x_command`.
```

## `comment list`

List the comments.

### Syntax

```text
usage: comment list [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Comments are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
A comment is attached to the absolute address, so it stays there after re-running with ASLR,
and is also shown at the same address of another inferior.
The code pane shows them, except with `context_code.use_native_x_command`.
```

## `comment remove`

Remove the specified comment, or all comments at the address.

### Syntax

```text
usage: comment remove [-h] LOCATION [INDEX]

positional arguments:
  LOCATION    the address of the comments.
  INDEX       the index of the comment to remove. If omitted, all comments at the address are removed.

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Comments are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
A comment is attached to the absolute address, so it stays there after re-running with ASLR,
and is also shown at the same address of another inferior.
The code pane shows them, except with `context_code.use_native_x_command`.
```

## `extra`

The base command to add, remove, list or clear user-specified commands of `context extra`.

### Syntax

```text
usage: extra [-h] {add,remove,list,clear} ...

options:
  -h, --help            show this help message and exit

command:
  {add,remove,list,clear}
```

### Notes

```text
The commands are executed in the `extra` pane each time the context is displayed.
They are shared by all inferiors.
Removing them while they are executed (e.g., `extra clear` by one of them) takes effect from the next display.
They are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
```

## `extra add`

Add a user-specified command to execute each time the context is displayed.

### Syntax

```text
usage: extra add [-h] GDB_CMD [ARG ...]

positional arguments:
  GDB_CMD     GDB command. The quotes around the whole command are not added.
  ARG         arguments of GDB command.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
extra add telescope $sp 8
extra add "x/4gx $sp"
```

### Notes

```text
The commands are executed in the `extra` pane each time the context is displayed.
They are shared by all inferiors.
Removing them while they are executed (e.g., `extra clear` by one of them) takes effect from the next display.
They are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
```

## `extra clear`

Clear all user-specified commands to execute each time the context is displayed.

### Syntax

```text
usage: extra clear [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The commands are executed in the `extra` pane each time the context is displayed.
They are shared by all inferiors.
Removing them while they are executed (e.g., `extra clear` by one of them) takes effect from the next display.
They are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
```

## `extra list`

List user-specified commands to execute each time the context is displayed.

### Syntax

```text
usage: extra list [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The commands are executed in the `extra` pane each time the context is displayed.
They are shared by all inferiors.
Removing them while they are executed (e.g., `extra clear` by one of them) takes effect from the next display.
They are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
```

## `extra remove`

Remove a user-specified command to execute each time the context is displayed.

### Syntax

```text
usage: extra remove [-h] INDEX

positional arguments:
  INDEX       the index of the command to remove from the automatic execution.

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The commands are executed in the `extra` pane each time the context is displayed.
They are shared by all inferiors.
Removing them while they are executed (e.g., `extra clear` by one of them) takes effect from the next display.
They are temporary only. Note that they will be deleted when GDB exits or by `gef reload`,
and `gef save` does not save them.
```

## `highlight`

The base command to highlight user-defined text matches in most GEF output.

### Syntax

```text
usage: highlight [-h] {add,remove,list,clear} ...

options:
  -h, --help            show this help message and exit

command:
  {add,remove,list,clear}
```

### Notes

```text
The highlight table is kept until GDB exits (`gef save` does not save it), and is shared by all inferiors.
```

## `highlight add`

Add a match to the highlight table.

### Syntax

```text
usage: highlight add [-h] MATCH COLOR [COLOR ...]

positional arguments:
  MATCH       text or regex pattern to highlight.
  COLOR       colors or styles to apply.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
highlight add "call   rcx" bold yellow
highlight add -- -h red                 # use `--` for MATCH starting with `-`
```

### Notes

```text
Use `gef config highlight.regex true` to add MATCH as a regex. MATCH keeps the type when the config is changed.
The regex is of Python `re`, where ^ and $ match at each line. An empty match (e.g., \b) colors nothing.
Enclose MATCH in double quotes, and put a backslash before each backslash and double quote (e.g., "\\d+", "a\"b").
Changing the color of an existing MATCH keeps its place in the applied order (see `highlight list`).
bold_off and highlight_off reset both bold and highlight.
```

## `highlight clear`

Clear the highlight table.

### Syntax

```text
usage: highlight clear [-h]

options:
  -h, --help  show this help message and exit
```

## `highlight list`

Display the current highlight table with matches to colors and styles.

### Syntax

```text
usage: highlight list [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Notes

```text
The matches are applied from the top, and a later one overrides the color of an earlier one.
```

## `highlight remove`

Remove a match from the highlight table.

### Syntax

```text
usage: highlight remove [-h] MATCH

positional arguments:
  MATCH       the MATCH given to `highlight add` (not the highlighted text).

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
highlight remove "call   rcx"
highlight remove "\\d+"         # MATCH as shown by `highlight list`
highlight remove -- -h           # use `--` for MATCH starting with `-`
```

## `memory`

The base command to manage the memory ranges shown in `context mem_watch`.

### Syntax

```text
usage: memory [-h] {watch,unwatch,reset,list} ...

options:
  -h, --help            show this help message and exit

command:
  {watch,unwatch,reset,list}
```

## `memory list`

List all memory watches shown in context.

### Syntax

```text
usage: memory list [-h]

options:
  -h, --help  show this help message and exit
```

## `memory reset`

Remove all memory watches of the selected inferior.

### Syntax

```text
usage: memory reset [-h]

options:
  -h, --help  show this help message and exit
```

## `memory unwatch`

Remove address ranges from the memory view.

### Syntax

```text
usage: memory unwatch [-h] ADDRESS

positional arguments:
  ADDRESS     the memory address to deregister for display in `context mem_watch`.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
memory unwatch 0x603000
memory unwatch $sp
```

### Notes

```text
ADDRESS is evaluated again, so give the address shown by `memory list` after it changes (e.g., `$sp`).
```

## `memory watch`

Add address ranges to the memory view.

### Syntax

```text
usage: memory watch [-h] ADDRESS [COUNT] [{byte,word,dword,qword,pointers}]

positional arguments:
  ADDRESS               the memory address to register for display in `context mem_watch`.
  COUNT                 the number of pointers (backward if negative), or bytes for byte/word/dword/qword. (default: 16)
  {byte,word,dword,qword,pointers}
                        the size of unit. (default: pointers)

options:
  -h, --help            show this help message and exit
```

### Examples

```gdb
memory watch 0x603000 0x100 byte
memory watch $sp
memory watch $sp -0x10    # a negative value of pointers goes backward
```

### Notes

```text
ADDRESS is evaluated once when registered (e.g., `$sp` is the value at that time).
Register it again after the address changes (e.g., re-run with ASLR, or another process).
The watches are kept for each inferior.
```

## `smart-cpp-function-name`

Toggle the setting of `context.smart_cpp_function_name`.

- Alias: `cpp`

### Syntax

```text
usage: smart-cpp-function-name [-h]

options:
  -h, --help  show this help message and exit
```

# 01-g. Debugging Support - Syscall

## `call-syscall`

A wrapper for calling a syscall easily.

### Syntax

```text
usage: call-syscall [-h] SYSCALL_NAME [SYSCALL_ARG ...]

positional arguments:
  SYSCALL_NAME  the name of the system call to invoke, or its number if it is not in the table.
  SYSCALL_ARG   the arguments of the system call.

options:
  -h, --help    show this help message and exit
```

### Examples

```gdb
call-syscall write 1 "*(void**)($rsp+0x18)" 15
call-syscall 39                     # the syscall number 39, whose arguments are passed one per register
```

### Notes

```text
The child of fork, vfork, clone and clone3 is not usable, since it continues from the injected code
with the modified registers.
execve and execveat replace the program, so the original state is not restored.
```

## `hijack-fd`

Redirect the file descriptor during execution.

### Syntax

```text
usage: hijack-fd [-h] [--file | --socket] [-q] OLD_FD NEW_OUTPUT

positional arguments:
  OLD_FD       file descriptor number to redirect.
  NEW_OUTPUT   the location where redirected data is stored.

options:
  -h, --help   show this help message and exit
  --file       treat NEW_OUTPUT as a file path.
  --socket     treat NEW_OUTPUT as a host:port socket.
  -q, --quiet  quiet execution.
```

### Examples

```gdb
hijack-fd 2 /tmp/gef/stderr.txt
hijack-fd 2 localhost:8000  # determined as the socket by the presence of `:`.
```

### Notes

```text
OLD_FD loses FD_CLOEXEC, as with dup2().
The debuggee opens the file, so its path is resolved from the current directory and the root of the debuggee.
An existing file is appended to (O_APPEND), even by pwrite() and by write() after lseek().
`socketcall` is not supported; on i386, s390x and m68k with Linux < 4.3, SPARC32 with Linux < 4.4,
or old qemu-user, the socket redirection fails with ENOSYS.
IPv6 socket destinations accept `::1:PORT` and `[::1]:PORT`.
The host name is resolved by gdb, not by the debuggee (e.g., in a container or on a remote target).
If the connection fails, the next address of the name is tried (IPv4 first).
```

## `kill-threads`

Invoke pthread_exit(0) for a specific THREAD_ID.

### Syntax

```text
usage: kill-threads [-h] [-a] [-e EXCLUDE] [-c] [THREAD_ID ...]

positional arguments:
  THREAD_ID             the thread id (not TID) to kill.

options:
  -h, --help            show this help message and exit
  -a, --all             kill all threads except the current thread.
  -e, --exclude EXCLUDE
                        the thread id not to kill.
  -c, --commit          actually perform the kill.
```

### Examples

```gdb
kill-threads 2 3            # show threads whose `Thread ID` is 2 or 3 without killing them
kill-threads 2 3 --commit   # kill threads whose `Thread ID` is 2 or 3
```

### Notes

```text
-e alone selects all non-current threads except excluded IDs.
-a takes precedence over explicit THREAD_IDs; -e still excludes IDs.
```

## `mmap`

Allocate new memory.

### Syntax

```text
usage: mmap [-h] [LOCATION] [SIZE] [PERMISSION]

positional arguments:
  LOCATION    the address to allocate at. (default: 0, chosen by the kernel)
  SIZE        the size to allocate. (default: one target page)
  PERMISSION  the permission to allocate. `_` is interpreted as `-`. (default: rwx)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
mmap 0x10000 0x1000 r-x
mmap 0 0x1000 _wx        # '_' means '-'
```

## `mprotect`

Change the permission of a memory mapping (default: rwx).

### Syntax

```text
usage: mprotect [-h] [-s SIZE] LOCATION [PERMISSION]

positional arguments:
  LOCATION         the address to change the permission.
  PERMISSION       the permission to set for LOCATION. `_` is interpreted as `-`. (default: rwx)

options:
  -h, --help       show this help message and exit
  -s, --size SIZE  the size to change the permission, rounded up to the page size.
```

### Examples

```gdb
mprotect $sp rwx
mprotect 0x7ffff7e1b000 ___           # '_' means '-'
mprotect 0x7ffff7e1b000 ___ -s 0x1000 # change only first 0x1000 bytes
```

### Notes

```text
By default, the permissions will be changed for the entire mapping containing the specified address.
If a size is specified, the permissions will only be changed for SIZE bytes starting at the specified address.
```

## `munmap`

Unmap a memory mapping.

### Syntax

```text
usage: munmap [-h] LOCATION [SIZE]

positional arguments:
  LOCATION    the address to unmap.
  SIZE        the size to unmap, rounded up to the page size. (default: the entire map)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
munmap 0x7ffff7ff8000         # unmap the entire map containing the address
munmap 0x7ffffffde000 0x1000  # unmap specified area
```

### Notes

```text
By default, the entire map containing the specified address is unmapped.
If a size is specified, the area of that size starting at the specified address will be unmapped.
```

## `syscall-search`

Search for the syscall number for a specified architecture.

- Alias: `ss`

### Syntax

```text
usage: syscall-search [-h] [-a ARCH] [-m MODE] [-n] [-v] [SYSCALL_NAME|SYSCALL_NUM]

positional arguments:
  SYSCALL_NAME|SYSCALL_NUM
                        syscall name (case-insensitive) or number to search. Regex and a register (e.g., $rax) are available.

options:
  -h, --help            show this help message and exit
  -a ARCH               specify the architecture. (default: current_arch.arch, or X86)
  -m MODE               specify the mode, case-insensitive (see examples). (default: the mode of the current process, or 64. For another architecture by -a, 32 of X86 and ARM, and it is required for MIPS, PPC, SPARC, RISCV and ARC)
  -n, --no-pager        do not use the pager.
  -v, --verbose         display prototype of syscall and the registers of arguments. The registers follow each argument (HIGH:LOW of a 64-bit one) if a 64-bit one is passed in two registers.
```

### Examples

```gdb
syscall-search -a X86 -m 64       "^writev?"  # amd64
syscall-search -a X86 -m 32       "^writev?"  # i386 on amd64
syscall-search -a X86             "^writev?"  # the mode of the current process for x86, or i386 on amd64
syscall-search -a X86 -m N32      "^writev?"  # i386 native
syscall-search -a X86 -m x32      "^writev?"  # x32 mode
syscall-search -a ARM64 -m ARM    "^writev?"  # arm64
syscall-search -a ARM -m 32       "^writev?"  # arm32 on arm64
syscall-search -a ARM -m N32      "^writev?"  # arm32 native
syscall-search -a MIPS -m 32      "^writev?"  # mips32
syscall-search -a MIPS -m n32     "^writev?"  # mipsn32
syscall-search -a MIPS -m 64      "^writev?"  # mips64
syscall-search -a PPC -m 32       "^writev?"  # ppc32
syscall-search -a PPC -m 64       "^writev?"  # ppc64
syscall-search -a SPARC -m 32     "^writev?"  # sparc32
syscall-search -a SPARC -m 32PLUS "^writev?"  # sparc32plus
syscall-search -a SPARC -m 64     "^writev?"  # sparc64
syscall-search -a RISCV -m 32     "^writev?"  # riscv32
syscall-search -a RISCV -m 64     "^writev?"  # riscv64
syscall-search -a S390X           "^writev?"  # s390x
syscall-search -a S390X -m 32     "^writev?"  # s390 on s390x
syscall-search -a SH4             "^writev?"  # sh4
syscall-search -a M68K -m 32      "^writev?"  # m68k
syscall-search -a ALPHA           "^writev?"  # alpha
syscall-search -a HPPA -m 32      "^writev?"  # hppa32
syscall-search -a OR1K            "^writev?"  # or1k
syscall-search -a NIOS2           "^writev?"  # nios2
syscall-search -a MICROBLAZE      "^writev?"  # microblaze
syscall-search -a XTENSA          "^writev?"  # xtensa
syscall-search -a CRIS            "^writev?"  # cris
syscall-search -a LOONGARCH -m 64 "^writev?"  # loongarch64
syscall-search -a ARC -m 32       "^writev?"  # arc32
syscall-search -a ARC -m 64       "^writev?"  # arc64
syscall-search -a CSKY            "^writev?"  # csky
syscall-search -a ARM64 -m S      "_log$"     # OP-TEE (secure world)
syscall-search -a ARM64 -m ldelf  "_map_"     # ldelf of OP-TEE (secure world)
syscall-search -a X86 -m 16       "Write"     # DOS (int 21h)
```

## `xtap`

Tap read/write syscalls on specific file descriptors and hexdump the transferred data.

### Syntax

```text
usage: xtap [-h] [-a] [--max MAXLEN] [FD ...]

positional arguments:
  FD            the file descriptor(s) to tap.

options:
  -h, --help    show this help message and exit
  -a, --all     tap all file descriptors.
  --max MAXLEN  limit the number of bytes to hexdump per transfer. (default: xtap.max_default)
```

### Examples

```gdb
xtap 0               # tap stdin
xtap 4               # tap fd 4 (e.g. a socket)
xtap 0 1 2           # tap stdin/stdout/stderr
xtap -a              # tap all fds (e.g. the socket fds returned by accept())
xtap 4 --max 0x40    # tap fd 4, dump at most 0x40 bytes per transfer
```

### Notes

```text
Hooked syscalls:
  read-like: read, recv, recvfrom, recvmsg, recvmmsg, recvmmsg_time64, pread64, preadv, preadv2, readv
  write-like: write, send, sendto, sendmsg, sendmmsg, pwrite64, pwritev, pwritev2, writev
  i386 (also `int 0x80` on x86_64): socketcall suboperations for socket transfers

- Relies on `catch syscall`.
- Auto-continues; stops on a user breakpoint, signal, or Ctrl+C.
```

# 01-h. Debugging Support - Emulation

## `angr`

Use angr to find simple constraints.

### Syntax

```text
usage: angr [-h] [-f FIND] [-a AVOID] [-s LOCATION SIZE] [-t TYPE] [-S] [-H]

options:
  -h, --help            show this help message and exit
  -f, --find FIND       addresses to find.
  -a, --avoid AVOID     addresses to avoid.
  -s, --sym LOCATION SIZE
                        make memory symbolic, SIZE up to 0x10000.
  -t, --type TYPE       symbolic variable type. (A:A-Z, a:a-z, 0:0-9, s:0x20-0x7e, ?:0x00-0xff, z:0x00)
  -S, --skip-execution  do not execute, just save the script.
  -H, --hook-stack-chk-fail-by-direct-return
                        hook `__stack_chk_fail@plt` (or `__stack_chk_fail` without the PLT) by just `return`.
```

### Examples

```gdb
angr -f 0x400607 -a 0x400613 -s $rdi 30
angr -f 0x400607 -a 0x400613 -s $rdi 30 -t Aa0                 # sym0:[A-Za-z0-9]+
angr -f 0x400607 -a 0x400613 -s $rdi 30 -t ? -s $rdx 20 -t Az  # sym0:[0x00-0xff]+, sym1:[A-Z\0]+
```

### Notes

```text
If the symbolic memory overwrites the stack canary, angr may fail to find the solution.
(The TLS of the process is given to angr, so the canary stored before the start matches.)
To avoid it, you need to replace these instructions (e.g., `sub rdx, fs:28h; jnz loc_XXX`) with `nop`s.
Please patch memory or make other appropriate modifications before running the `angr` command.

The -H option is designed to handle this issue automatically.
But it assumes that there is a `ret` after `call __stack_chk_fail@plt`.
Note that it will fail if there is a `ret` before `call __stack_chk_fail@plt`.
It also fails on i386 PIE, which calls it from `__stack_chk_fail_local` without a `ret` after it.
```

## `future-calls`

Display future function calls from the current function.

- Alias: `fcalls`

### Syntax

```text
usage: future-calls [-h] [-d DEPTH] [-b NB_INSN] [-N NB_NODE] [-a] [-n] [--debug] [ADDRESS]

positional arguments:
  ADDRESS               the address to start from. (default: current_arch.pc)

options:
  -h, --help            show this help message and exit
  -d, --depth DEPTH     maximum call depth to descend into. (default: unlimited)
  -b, --nb-insn NB_INSN
                        maximum number of instructions to emulate. (default: 2048)
  -N, --nb-node NB_NODE
                        maximum number of call tree nodes to collect. (default: 256)
  -a, --args            show the guessed arguments (up to 6) and return values.
  -n, --no-pager        do not use the pager.
  --debug               show the faulting instruction for Unicorn errors.
```

### Examples

```gdb
future-calls                         # display future calls from $pc
future-calls -d 4                    # descend into callees up to depth 4
future-calls -b 4096                 # emulate up to 4096 instructions
future-calls -N 1024                 # collect up to 1024 tree nodes
future-calls -a                      # show the guessed arguments and return values
future-calls -n                      # do not use the pager
future-calls --debug                 # show Unicorn fault details
```

### Notes

```text
This command is a best-effort concrete preview based on Unicorn emulation.
Only x86, x86-64, ARM32, ARM64, RISC-V, and MIPS32 are supported (big endian is not supported).
The kernel of x86-64 needs unicorn 2.1.2 or later.
A loop is cut only when the registers and written memory repeat; other loops run until --nb-insn.
The left column is the address of each call or ret instruction.
-a reads up to 6 arguments by the calling convention and the return register at each ret; both are guesses.
A jump to the head of another function (e.g., `return f();` built with -O2) is shown as `tail call`, and the calls
and the ret of that function are at the same level as it.
A call tagged [not run: ...], [failed: ...], [stopped: loop detected] or [stopped: rep limit reached ...] is skipped
by restoring the registers to those before the call, so its return value is lost while the memory written until it
stopped is kept, and the path after it is a guess.
The walk ends at a skipped call followed by another function, since it never returns (e.g., abort), and at exit
and exit_group ([no return: process exit]).
A call tagged [no return: non-local jump] went to an outer frame (e.g., longjmp and a C++ exception); the calls
after it are shown under the function where it landed.
The calls in the lazy binding resolver (the loader entered from a PLT) are run without nodes, depth and limits.
Only mmap, munmap, mremap, brk, mprotect (to read-write), madvise, getrandom (with fixed bytes) and the read of
/proc/sys/vm/overcommit_memory (as 0) are emulated among syscalls; a call that issues another syscall fails at it.
Unicorn does not support some instructions (e.g., AVX-512, SVE).
The AVX2 instructions used by the glibc string functions and xsavec of the lazy binding are emulated in gef.
```

## `unicorn-emulate`

Use Unicorn-Engine to emulate the behavior of the binary (in-process, no script generation).

- Alias: `emulate`

### Syntax

```text
usage: unicorn-emulate [-h] [-f FROM_LOCATION] [-g NB_GADGET | -t TO_LOCATION | -n NB_INSN] [-i] [-v] [-S] [-A] [-E] [-q]

options:
  -h, --help            show this help message and exit
  -f, --from-location FROM_LOCATION
                        specify the start address of the emulated run. (default: current_arch.pc)
  -g, --nb-gadget NB_GADGET
                        the number of instructions to execute. (default mode, NB_GADGET: 10)
  -t, --to-location TO_LOCATION
                        the end address of the emulated run.
  -n, --nb-insn NB_INSN
                        the number of instructions from `FROM_LOCATION`.
  -i, --only-insns      show only instructions (no registers, memories, etc).
  -v, --verbose         display the register values for each executed instruction.
  -S, --add-sse         initialize and display the SIMD registers (XMM of x86, D of ARM32, and Q of ARM64).
  -A, --avoid-avx-neon-opt-func
                        patch the GOT to replace the AVX/EVEX/FMA/NEON/SVE versions with the plain ones (e.g., __XXX_avx2 -> __XXX_sse2), as Unicorn does not support them.
  -E, --emulate-mmap    emulate mmap/munmap/mremap/brk/mprotect/madvise/getrandom on a best-effort basis (e.g., heap expansion), and /proc/sys/vm/overcommit_memory as 0.
  -q, --quiet           quiet execution.
```

### Examples

```gdb
unicorn-emulate -g 10               # from $pc to the point where 10 instructions are executed
unicorn-emulate -n 5                # from $pc to 5 instructions later (assuming there is no branch)
unicorn-emulate -t 0x805678a4       # from $pc to specified address
```

### Notes

```text
This command emulates entirely inside gef, without generating an external script or dumping memory to files.
Memory is mapped on demand from the inferior, so Linux kernel emulation is supported (like future-calls).
Kernel emulation is only supported on x86, x86-64, ARM32, and ARM64.
Kernel emulation on x86-64 needs unicorn 2.1.2 or later.
Big endian is not supported.
MIPS16e and microMIPS are not supported.
Unicorn does not emulate syscalls (use -E to emulate mmap/munmap/mremap/brk/mprotect/madvise/getrandom).
Unicorn does not support some instructions (e.g., AVX-512, SVE).
The AVX2 instructions used by the glibc string functions and xsavec of the lazy binding are emulated in gef.
-A needs the symbols of libc (e.g., libc6-dbg).
x86: at a stop in a syscall (e.g., attached to a process waiting in read), it starts from the syscall instruction
that the kernel runs again, unless -f is given.
Unicorn does not emulate the ARM kernel-provided user helpers (e.g., $pc=0xffff0fe0, 0xffff0fc0).
see: https://www.kernel.org/doc/Documentation/arm/kernel_user_helpers.txt
```

## `unicorn-emulate-script`

Use Unicorn-Engine to emulate the behavior of the binary (generates and runs a standalone script).

### Syntax

```text
usage: unicorn-emulate-script [-h] [-f FROM_LOCATION] [-g NB_GADGET | -t TO_LOCATION | -n NB_INSN] [-i] [-s] [-v] [-S] [-A] [-E] [--region-size-threshold REGION_SIZE_THRESHOLD] [-q]

options:
  -h, --help            show this help message and exit
  -f, --from-location FROM_LOCATION
                        specify the start address of the emulated run. (default: current_arch.pc)
  -g, --nb-gadget NB_GADGET
                        the number of instructions to execute. (default mode, NB_GADGET: 10)
  -t, --to-location TO_LOCATION
                        the end address of the emulated run.
  -n, --nb-insn NB_INSN
                        the number of instructions from `FROM_LOCATION`.
  -i, --only-insns      show only instructions (no registers, memories, etc).
  -s, --skip-emulation, --save
                        do not run, just save the script.
  -v, --verbose         display the register values for each executed instruction.
  -S, --add-sse         initialize and display the SIMD registers (XMM of x86, D of ARM32, and Q of ARM64).
  -A, --avoid-avx-neon-opt-func
                        patch the GOT to replace the AVX/EVEX/FMA/NEON/SVE/MOPS versions with the plain ones (e.g., __XXX_avx2 -> __XXX_sse2), as Unicorn does not support them.
  -E, --emulate-mmap    emulate mmap/munmap/brk on a best-effort basis (e.g., for main_arena expansion).
  --region-size-threshold REGION_SIZE_THRESHOLD
                        threshold for the size of anonymous maps to skip dumping (0: no skip). (default: 0x40000000)
  -q, --quiet           quiet execution.
```

### Examples

```gdb
unicorn-emulate-script -g 10               # from $pc to the point where 10 instructions are executed
unicorn-emulate-script -n 5                # from $pc to 5 instructions later (assuming there is no branch)
unicorn-emulate-script -t 0x805678a4 -s    # from $pc to specified address with saving script
```

### Notes

```text
MIPS16e and microMIPS are not supported.
Unicorn does not emulate syscalls (use -E for a best-effort mmap/munmap/brk emulation).
Unicorn does not support some instructions (e.g., xsavec, vpbroadcastb, AVX-512, SVE).
-A needs the symbols of libc (e.g., libc6-dbg).
x86: at a stop in a syscall (e.g., attached to a process waiting in read), it starts from the syscall instruction
that the kernel runs again, unless -f is given.
Unicorn does not emulate the ARM kernel-provided user helpers (e.g., $pc=0xffff0fe0, 0xffff0fc0).
see: https://www.kernel.org/doc/Documentation/arm/kernel_user_helpers.txt
```

# 01-i. Debugging Support - Other

## `add-symbol-temporary`

Add symbol from command temporarily.

### Syntax

```text
usage: add-symbol-temporary [-h] [--mode {arm,thumb,mips,mips16,micromips}] [-q] FUNCTION_NAME START_ADDR [END_ADDR]

positional arguments:
  FUNCTION_NAME         new symbol name to add.
  START_ADDR            start address to add a symbol.
  END_ADDR              end address (exclusive) to add a symbol. (default: the next symbol added by this command, or the end of the page of START_ADDR)

options:
  -h, --help            show this help message and exit
  --mode {arm,thumb,mips,mips16,micromips}
                        the instruction set of the function (ARM32 and MIPS only). (default: the current one, or the compressed one if START_ADDR is odd)
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
add-symbol-temporary your_func_name $rip $rip+0x20
```

### Notes

```text
Adding the same name again replaces the old symbol.
To remove the symbol, use `remove-symbol-file -a ADDRESS`.
```

## `follow`

View / modify the follow-fork-mode and detach-on-fork settings of GDB.

### Syntax

```text
usage: follow [-h] [-d {on,off}] [{child,parent}]

positional arguments:
  {child,parent}        set the follow-fork-mode setting of GDB.

options:
  -h, --help            show this help message and exit
  -d, --detach-on-fork {on,off}
                        set the detach-on-fork setting of GDB (off keeps the other process as a stopped inferior).
```

## `format-string-helper`

Continue until a writable format string or another stop, then remove helper breakpoints.

- Alias: `fmtstr-helper`

### Syntax

```text
usage: format-string-helper [-h] [-r] [-v] [--setup-only]

options:
  -h, --help            show this help message and exit
  -r, --remove-breakpoint
                        remove the format-string-helper related breakpoints.
  -v, --verbose         display target functions of breakpoint.
  --setup-only          set the breakpoints and keep them (no continue, no automatic cleanup).
```

### Examples

```gdb
format-string-helper                # continue until a writable format string is passed
format-string-helper --setup-only   # keep the breakpoints, also for the libraries loaded later and the next runs
format-string-helper -r             # remove the breakpoints set by `--setup-only`
```

### Notes

```text
It stops only if the format string is in a writable page; a read-only one (e.g., in .rodata) is not checked.
With the explored maps (e.g., qemu-user of old GDB), it also stops at a page of unknown permission (<explored>).
The breakpoints are internal, so `info breakpoints` does not show them unless `-v` is used.
```

## `onegadget`

Invoke `one_gadget`.

### Syntax

```text
usage: onegadget [-h] [-s] [-o FORMAT]

options:
  -h, --help            show this help message and exit
  -s, --apply-smart-filter
                        filter valid gadgets for the current register and memory values (x64 only).
  -o, --output-format FORMAT
                        pass the output format to one_gadget (pretty, raw or json).
```

### Examples

```gdb
onegadget           # the offsets from the libc base
onegadget -s        # the addresses of the gadgets that the current state satisfies
onegadget -o raw
```

### Notes

```text
`-s` evaluates the constraints with the registers and the memory at the current stop, which may differ from
those when the gadget runs (e.g., rsp before the ret or call to the gadget differs by 8 bytes).
```

## `ropper`

Invoke ropper to search rop gadgets.

### Syntax

```text
usage: ropper [-h] [ROPPER_OPTIONS ...]

positional arguments:
  ROPPER_OPTIONS  An array of arguments to pass as is to the ropper command. (default: --file <debuggee>)

options:
  -h, --help      show this help message and exit
```

### Examples

```gdb
ropper
ropper -h                  # show option details
ropper --jmp "rax,rcx"     # filter by jmp registers
ropper --search "pop r?x"  # filter by pop registers
```

## `rp`

Invoke rp++ (v2) command to search rop gadgets.

### Syntax

```text
usage: rp [-h] (--bin | --libc | --file FILE | --kernel) [-f FILTER] [-r ROP_N] [-a] [--thumb] [--rescan] [-n] [--no-print]

options:
  -h, --help            show this help message and exit
  --bin                 apply rp++ to binary itself.
  --libc                apply rp++ to libc.so searched from vmmap.
  --file FILE           apply rp++ to specified file.
  --kernel              dump kernel, then apply vmlinux-to-elf and rp++.
  -f, --filter FILTER   REGEXP filter.
  -r, --rop ROP_N       the max length of rop gadget. (default: 3)
  -a, --allow-branches  enable --allow-branches.
  --thumb               enable --thumb (ARM only).
  --rescan              do not use cache.
  -n, --no-pager        do not use the pager.
  --no-print            run rp, create a temporary file, but don't display it.
```

### Examples

```gdb
rp --bin -f "pop r[abcd]x"
rp --libc -f "(xchg|mov) [re]sp, \\w+" -f "ret"
rp --bin -a                                      # show more gadgets
rp --libc --thumb                                # Thumb gadgets of ARM
rp --kernel                                      # only under qemu-system or vmware
```

## `seccomp`

Invoke `ceccomp` or `seccomp-tools`.

- Alias: `ceccomp`

### Syntax

```text
usage: seccomp [-h] [-c | -s] ...

positional arguments:
  argv                  arguments for a new target process (after --).

options:
  -h, --help            show this help message and exit
  -c, --force-ceccomp   use only ceccomp.
  -s, --force-seccomp-tools
                        use only seccomp-tools.
```

### Notes

```text
Default: Search `ceccomp` -> `seccomp-tools`, and use the one found.
With `-c` or `-s`: Forces GEF to use the specified one.
Without `--`, the filters of the local process are read by ptrace if GDB has CAP_SYS_ADMIN (e.g., root).
Otherwise, the tool starts a new process with `show args`; use `-- ARGS` to replace them, or `--` for no arguments.
The process also uses `show environment` and `show cwd`, as `run` does, but not `show exec-wrapper`.
`ceccomp probe` emulates the syscalls with the first filter only.
```

# 02-a. Process Information - General

## `elf-info`

Display a limited subset of ELF header information.

### Syntax

```text
usage: elf-info [-h] [-e] [-r] [-f FILE] [-a ADDRESS] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -e, --use-readelf     use readelf (`readelf -a --wide`), which ignores -v.
  -r, --remote          parse remote binary if download feature is available.
  -f, --file FILE       the file path to parse.
  -a, --address ADDRESS
                        the memory address to parse.
  -n, --no-pager        do not use the pager.
  -v, --verbose         dump the content of each section of 0x1000 bytes or less.
```

### Examples

```gdb
elf-info                    # parse binary itself
elf-info -f /bin/ls         # parse binary
elf-info -f /bin/ls -r      # parse remote binary
elf-info -a 0x555555554000  # parse memory
elf-info -e -f /bin/ls      # show `readelf -a FILE | less`
```

## `fds`

Display opened file descriptors.

### Syntax

```text
usage: fds [-h] [-v]

options:
  -h, --help     show this help message and exit
  -v, --verbose  also display /proc/PID/fdinfo/FD (e.g., the position, the flags, the counter of eventfd and the targets of epoll).
```

## `proc-dump`

Dump each file under `/proc/PID`, and under `/proc/PID/task/TID` of the selected thread.

- Alias: `prd`

### Syntax

```text
usage: proc-dump [-h] [-f FILTER] [-e EXCLUDE] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   REGEXP include filter of the path under /proc/PID (e.g., `status`, `net/tcp`).
  -e, --exclude EXCLUDE
                        REGEXP exclude filter of the path under /proc/PID.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Under /proc/PID/task, only the selected thread is dumped if it is not the main thread. Its paths for -f and -e
are under /proc/PID/task/TID (e.g., `status`), so select another thread with `thread N` to dump it.
```

## `proc-info`

Extend the info given by GDB `info proc`.

- Alias: `pr`

### Syntax

```text
usage: proc-info [-h]

options:
  -h, --help  show this help message and exit
```

## `ps`

Display a smart list of processes.

### Syntax

```text
usage: ps [-h] [-a PID] [-n] [-v] [REGEX_PATTERN]

positional arguments:
  REGEX_PATTERN     filter the COMMAND column by regex.

options:
  -h, --help        show this help message and exit
  -a, --attach PID  attach to PID. REGEX_PATTERN is ignored.
  -n, --no-pager    do not use the pager.
  -v, --verbose     include kernel threads, socat, grep, gdb, sshd, bash, systemd, etc.
```

### Examples

```gdb
ps
ps ./a.out
```

# 02-b. Process Information - Base Address

## `codebase`

Display various base addresses.

- Alias: `base`

### Syntax

```text
usage: codebase [-h] [-s ADDR | -r] [-q]

options:
  -h, --help      show this help message and exit
  -s, --set ADDR  set a user-specified base address.
  -r, --reset     reset the user-specified base address.
  -q, --quiet     quiet execution.
```

## `fsbase`

Display fsbase address.

- Alias: `fs`

### Syntax

```text
usage: fsbase [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The alias "fs" replaces "fs" of GDB (an alias of "focus" of TUI), so use "focus" instead.
Reads the base by running get_thread_area (x86) or arch_prctl (x64) in the inferior if the target does not
show it (e.g., gdbserver of x86 and winedbg); seccomp may block or terminate it.
```

## `gsbase`

Display gsbase address.

- Alias: `gs`

### Syntax

```text
usage: gsbase [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Reads the base by running get_thread_area (x86) or arch_prctl (x64) in the inferior if the target does not
show it (e.g., gdbserver of x86 and winedbg); seccomp may block or terminate it.
```

## `heapbase`

Display heap base address.

### Syntax

```text
usage: heapbase [-h] [-s ADDR | -r] [-q]

options:
  -h, --help      show this help message and exit
  -s, --set ADDR  set a user-specified base address.
  -r, --reset     reset the user-specified base address.
  -q, --quiet     quiet execution.
```

## `ld`

Display ld base address.

### Syntax

```text
usage: ld [-h] [-s ADDR | -r] [-q]

options:
  -h, --help      show this help message and exit
  -s, --set ADDR  set a user-specified base address.
  -r, --reset     reset the user-specified base address.
  -q, --quiet     quiet execution.
```

## `libc`

Display libc base address.

### Syntax

```text
usage: libc [-h] [-s ADDR | -r] [-q]

options:
  -h, --help      show this help message and exit
  -s, --set ADDR  set a user-specified base address.
  -r, --reset     reset the user-specified base address.
  -q, --quiet     quiet execution.
```

## `tls`

Display TLS base address.

### Syntax

```text
usage: tls [-h] [-a | -i THREAD_ID] [-s] [-v] [-V] [-n]

options:
  -h, --help            show this help message and exit
  -a, --all             show only the TLS addresses of all threads.
  -i, --thread-id THREAD_ID
                        show the TLS of the specified thread id in the selected inferior (not TID).
  -s, --symbol-hint     show the member names of tcbhead_t from the debug info of libc (x64/x86/s390x/sparc only).
  -v, --verbose         show more entries (+16).
  -V, --more-verbose    show more entries (+256).
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
tls -vvv  # repeat `-v` to display more lines
```

### Notes

```text
Under qemu-user, multi-threaded mips/mipsn32/mips64/m68k targets may produce unreliable TLS/heap results
because ExecAsm/ExecSyscall can fail after thread switches.
```

# 02-c. Process Information - Memory/Section

## `vmmap`

Display a comprehensive layout of the virtual memory mapping.

### Syntax

```text
usage: vmmap [-h] [--outer] [-n] [-q] [-w] [-x] [-A LINES_AFTER] [-B LINES_BEFORE] [-C CONTEXT] [--gaps] [FILTER]

positional arguments:
  FILTER                a part of the path, an address or an expression, or `binary` for the executable itself.

options:
  -h, --help            show this help message and exit
  --outer               display qemu-user's memory map instead of emulated process's memory map.
  -n, --no-pager        do not use the pager.
  -q, --quiet           do not display the offset from the filter address and register information.
  -w, --writable        display writable maps only.
  -x, --executable      display executable maps only.
  -A, --lines-after LINES_AFTER
                        show this many maps after each match.
  -B, --lines-before LINES_BEFORE
                        show this many maps before each match.
  -C, --context CONTEXT
                        show this many maps before and after each match.
  --gaps                display unmapped gaps between maps.
```

### Examples

```gdb
vmmap libc             # show only lines containing the string `libc`
vmmap binary           # 'binary' means the maps of the executable itself
vmmap 0x555555577ab0   # show only the line that includes the specified address
vmmap --outer          # show qemu-user memory map; only valid in qemu-user mode
```

## `xfiles`

Display all libraries (and sections) loaded by the binary.

### Syntax

```text
usage: xfiles [-h] [-n] [FILTER ...]

positional arguments:
  FILTER          regex filter string. A section matching any of them is shown.

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
xfiles libc
xfiles got plt
xfiles IO_vtables
```

## `xinfo`

Retrieve and display runtime information for the location(s) given as parameters.

### Syntax

```text
usage: xinfo [-h] [LOCATION ...]

positional arguments:
  LOCATION    the memory address to show the information. (default: current_arch.pc)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
xinfo $pc
```

# 02-d. Process Information - Trivial Information

## `argv`

Display the program's argv array.

### Syntax

```text
usage: argv [-h] [-v] [-m N] [-i] [-n] [ARRAY]

positional arguments:
  ARRAY                 address of the argv array.

options:
  -h, --help            show this help message and exit
  -v, --verbose         print all elements. (default: up to 100 elements)
  -m, --max-count N     print at most N elements, also with -v.
  -i, --increase-limit  truncate at the page size instead of 128 characters.
  -n, --no-pager        do not use the pager.
```

## `auxv`

Display ELF auxiliary vectors.

### Syntax

```text
usage: auxv [-h] [-f]

options:
  -h, --help            show this help message and exit
  -f, --force-heuristic
                        use heuristic detection.
```

## `dumpargs`

Dump arguments of the current function.

- Alias: `args`

### Syntax

```text
usage: dumpargs [-h] [-c COUNT] [-o]

options:
  -h, --help            show this help message and exit
  -c, --count COUNT     number of arguments to guess.
  -o, --out-of-function
                        assume the current location is just before the call (outside the callee).
```

### Notes

```text
Guesses use default integer argument locations; function ABI and argument types are not considered.
```

## `envp`

Display the current envp from __environ (or the initial envp if it is unavailable), and the one libc allocated last.

### Syntax

```text
usage: envp [-h] [-v] [-m N] [-i] [-n] [ARRAY]

positional arguments:
  ARRAY                 address of the envp array.

options:
  -h, --help            show this help message and exit
  -v, --verbose         print all elements. (default: up to 100 elements)
  -m, --max-count N     print at most N elements, also with -v.
  -i, --increase-limit  truncate at the page size instead of 128 characters.
  -n, --no-pager        do not use the pager.
```

## `errno`

Convert errno (or argument) to its string representation.

### Syntax

```text
usage: errno [-h] [-a] [-n] [ERRNO|NAME]

positional arguments:
  ERRNO|NAME      show specific errno definitions (e.g., 2, $rax, ENOENT, -ENOENT).

options:
  -h, --help      show this help message and exit
  -a, --all       show all errno definitions.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
errno         # show errno of the current thread
errno 2       # show the definition of the number
errno ENOENT  # show the number of the name, which differs by the architecture
errno -a      # show all definitions
```

## `filename`

Display the filename of the program being debugged.

### Syntax

```text
usage: filename [-h] [--symbol | --runtime]

options:
  -h, --help  show this help message and exit
  --symbol    show the local symbol file path.
  --runtime   show the running executable path.
```

## `pid`

Display the local PID or remote PID.

### Syntax

```text
usage: pid [-h]

options:
  -h, --help  show this help message and exit
```

## `stack-frame`

Display the entire stack of the current frame.

### Syntax

```text
usage: stack-frame [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `tid`

Display the Thread ID.

### Syntax

```text
usage: tid [-h]

options:
  -h, --help  show this help message and exit
```

## `vdso`

Disassemble the .text section of the vDSO.

### Syntax

```text
usage: vdso [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `vvar`

Dump the vvar area.

### Syntax

```text
usage: vvar [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

# 02-e. Process Information - Complex Structure Information

## `cpp-vtable`

Dump C++ virtual tables and RTTI from an object or base subobject.

### Syntax

```text
usage: cpp-vtable [-h] [-c COUNT] [-n] ADDRESS

positional arguments:
  ADDRESS            the address of a C++ object or polymorphic base subobject.

options:
  -h, --help         show this help message and exit
  -c, --count COUNT  maximum number of virtual function entries per table. (default: 64)
  -n, --no-pager     do not use the pager.
```

### Examples

```gdb
cpp-vtable 0x55555556b2a0
cpp-vtable '&object'
cpp-vtable '(Base2 *)&object' -c 8
```

### Notes

```text
Uses the Itanium C++ ABI with pointer-sized virtual function entries (Linux GCC/Clang, and MinGW on Wine).
No debug information is required; RTTI is decoded from target memory.
Stripped functions are shown by address; class names are recovered from RTTI.
Relative vtables are unsupported. The entries of PPC64 ELFv1 are shown as function descriptors.
RTTI supplies inheritance and secondary tables, including virtual base offsets.
Without RTTI, only the specified subobject's table is displayed.
Function enumeration stops at non-code entries or --count; the ABI stores no table length.
```

## `dtor-dump`

Display registered destructor functions.

- Alias: `exithandlers`

### Syntax

```text
usage: dtor-dump [-h] [-r] [-f FILE] [--tdl TDL]

options:
  -h, --help       show this help message and exit
  -r, --remote     parse remote binary if download feature is available.
  -f, --file FILE  the file path to parse.
  --tdl TDL        specify the offset of `tls_dtor_list` from TLS base.
```

### Examples

```gdb
dtor-dump
dtor-dump --tdl 0x50                # specify offset of tls_dtor_list
dtor-dump --tdl 0xffffffffffffffa8  # specify negative offset
```

## `dwarf-exception-handler`

Dump the DWARF exception handler information with the byte code itself.

### Syntax

```text
usage: dwarf-exception-handler [-h] [-hh] [-f FILE] [-r] [-x] [-d] [-n]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -f, --file FILE     the file path to parse.
  -r, --remote        parse remote binary if download feature is available.
  -x, --hexdump       with hexdump.
  -d, --debug-frame   parse .debug_frame (also of the separate debug file loaded by gdb) instead of .eh_frame.
  -n, --no-pager      do not use the pager.
```

### Examples

```gdb
dwarf-exception-handler                  # parse loaded binary
dwarf-exception-handler -r               # parse remote binary
dwarf-exception-handler -f /usr/bin/apt  # parse specified binary
dwarf-exception-handler -x               # with hexdump
dwarf-exception-handler -d               # parse .debug_frame
```

### Notes

```text
Simplified DWARF exception structure:

[OLD IMPLEMENTATION]
 libgcc_s.so bss area               ELF Program Header (for .eh_frame_hdr)
+-----------------------+      +-->+----------------+
| ...                   |      |   | p_type         |
| frame_hdr_cache_head  |---+  |   | p_flags        |
+frame_hdr_cache_element+<--+  |   | p_offset       |
| pc_low                |      |   | p_vaddr        |----+
| pc_high               |      |   | p_paddr        |    |
| load_base             |      |   | p_filesz       |    |
| p_eh_frame_hdr        |------+   | p_memsz        |    |
| p_dynamic             |          | p_align        |    |         [NEW IMPLEMENTATION]
| link                  |---+      +----------------+    |          _dlfo_main@ld.so relro area
+frame_hdr_cache_element+<--+                            |          _dlfo_nodelete_mappings[]@heap (pointer in relro)
| pc_low                |                                |         +-------------+
| pc_high               |                                |         | map_start   |
| load_base             |                                |         | map_end     |
| p_eh_frame_hdr        |                                |         | map         |
| p_dynamic             |                                |<--------| eh_frame    |
| link                  |                                |         | (eh_dbase)  |
+-----------------------+                                |         | (eh_count)  |
The frame_hdr_cache_head and frame_hdr_cache[] are       |         +-------------+
initialized the first time they are used.                |
                                                         |
                           +-----------------------------+
                           |
.eh_frame_hdr              |      .eh_frame                                           .gcc_except_table
+----------------------+<--+  +-->+-CIE-------------------+<--+                   +-->+-LSDA-----------------+
| version              |      |   | length                |   |                   |   | lpstart_enc          |
| eh_frame_ptr_enc     |      |   | cie_id (=0)           |   |                   |   | ttype_enc            |
| fde_count_enc        |      |   | version               |   |                   |   | ttype_off            |
| table_enc            |      |   | augmentation_string   |   |                   |   | call_site_encoding   |
| eh_frame_ptr         |------+   | code_alignment_factor |   |                   |   | call_site_table_len  |
| fde_count            |          | data_alignment_factor |   |                   |   |+-CallSite-----------+|
| Table[0] initial_loc |          | retaddr_register      |   |                   |   || call_site_start    || try_start
| Table[0] fde         |---+      | augmentation_len      |   |                   |   || call_site_length   || try_end
| Table[1] initial_loc |   |      | augmentation_data[0]  |   |                   |   || landing_pad        || catch_start
| Table[1] fde         |   |      | ...                   |-(augmentation=='P')-+ |   || action             ||---+
| ...                  |   |      | ...                   |   |                 | |   |+-CallSite-----------+|   |
| Table[N] initial_loc |   |      | augmentation_data[N]  |   |                 | |   || ...                ||   |
| Table[N] fde         |   |      | program               |   |                 | |   |+-ActionTable--------+|<--+
+----------------------+   +----->+-FDE-------------------+   |                 | |   || ar_filter          ||---+
                                  | length                |   |                 | |   || ar_disp            ||   |
                                  | cie_pointer (!=0)     |---+                 | |   |+-ActionTable--------+|   |
                                  | pc_begin              | try_catch_base      | |   || ...                ||   |
                                  | pc_range              |                     | |   |+-TTypeTable---------+|   |
                                  | augmentation_len      |                     | |   || ...(stored upward) ||   |
                                  | augmentation_data[0]  |                     | |   |+-TTypeTable---------+|<--+
                                  | ...                   |-(augmentation=='L')-|-+   || ttype              ||---> type_info
                                  | augmentation_data[N]  |                     |     |+--------------------+|
                                  | program               |                     |     +-LSDA-----------------+
                                  +-CIE-------------------+   +-----------------+     | ...                  |
                                  | ...                   |   |                       +----------------------+
                                  +-FDE-------------------+   |
                                  | ...                   |   |
                                  +-----------------------+   |
                                                              +----> personality_routine(=__gxx_personality_v0@libstdc++.so)
```

## `dynamic`

Display current status of the _DYNAMIC area.

### Syntax

```text
usage: dynamic [-h] [-f FILENAME | -e ELF_ADDRESS | -d DYNAMIC_ADDRESS] [--size DYNAMIC_SIZE] [-n]

options:
  -h, --help           show this help message and exit
  -f FILENAME          the filename to parse.
  -e ELF_ADDRESS       the ELF address to parse.
  -d DYNAMIC_ADDRESS   the dynamic address to parse.
  --size DYNAMIC_SIZE  use specified size of dynamic region, and continue after DT_NULL.
  -n, --no-pager       do not use the pager.
```

### Examples

```gdb
dynamic                                         # dump itself
dynamic -f /usr/lib/x86_64-linux-gnu/libc.so.6  # dump specified binary
dynamic -e 0x555555554000                       # dump specified address as ELF
dynamic -d 0x555555575a98                       # dump specified address as dynamic
dynamic -d 0x555555575a98 --size 0x1c0          # dump specified address with specified size
```

### Notes

```text
-f dumps the memory where the file is loaded, not the file itself.
```

## `fpchain`

Dump chains from _IO_list_all.

### Syntax

```text
usage: fpchain [-h] [-m N] [address]

positional arguments:
  address            the _IO_list_all (ofl_head of musl) address to parse.

options:
  -h, --help         show this help message and exit
  -m, --max-count N  display at most N entries (0: unlimited).
```

### Examples

```gdb
fpchain                 # dump the chain from _IO_list_all
fpchain 0x7ffff7e13480  # dump the chain from the specified address as _IO_list_all
```

## `got`

Display current status of the got/plt inside the process.

- Alias: `plt`

### Syntax

```text
usage: got [-h] [-f FILE] [-e ELF_ADDRESS] [-r] [-n] [-q] [-v] [--exact] [--cppfilt] [FILTER ...]

positional arguments:
  FILTER                filter string.

options:
  -h, --help            show this help message and exit
  -f, --file FILE       the filename to parse.
  -e, --elf-address ELF_ADDRESS
                        the base address where the file of -f (or -r) is loaded.
  -r, --remote          parse remote binary if download feature is available.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
  -v, --verbose         verbose output, which also shows the RELATIVE and TLS entries of the GOT.
  --exact               use exact match for function name.
  --cppfilt             use c++filt to demangle.
```

### Examples

```gdb
got read print                              # filter by the specified keywords
got -f /usr/lib/x86_64-linux-gnu/libc.so.6  # specify the target binary
got -f /bin/ls -e 0x4000000000              # use specified address, it is useful under qemu
```

## `got-all`

Show got entries for all libraries.

### Syntax

```text
usage: got-all [-h] [-r] [-n] [-v] [--exact] [--cppfilt] [FILTER ...]

positional arguments:
  FILTER          filter string.

options:
  -h, --help      show this help message and exit
  -r, --remote    parse remote binary if download feature is available.
  -n, --no-pager  do not use the pager.
  -v, --verbose   verbose output, which also shows the RELATIVE and TLS entries of the GOT.
  --exact         use exact match for function name.
  --cppfilt       use c++filt to demangle.
```

## `iouring-dump`

Dump the userland io_uring rings.

### Syntax

```text
usage: iouring-dump [-h] [-r RINGS] [-s SQES] [--no-scan] [-n]

options:
  -h, --help         show this help message and exit
  -r, --rings RINGS  the address of the rings set up with IORING_SETUP_NO_MMAP (p->cq_off.user_addr).
  -s, --sqes SQES    the address of the SQEs set up with IORING_SETUP_NO_MMAP (p->sq_off.user_addr).
  --no-scan          do not search writable memory for the rings set up with IORING_SETUP_NO_MMAP (the search of a remote process allocates its untouched shared memory).
  -n, --no-pager     do not use the pager.
```

### Examples

```gdb
iouring-dump                                      # dump mmapped rings and search IORING_SETUP_NO_MMAP rings
iouring-dump -r 0x7ffff7fb2000 -s 0x7ffff7fb1000  # dump IORING_SETUP_NO_MMAP rings at the specified address
```

### Notes

```text
If gdb cannot read the rings, they are copied to a temporary mapping by running code in the inferior.
The rings set up with IORING_SETUP_NO_MMAP are in user memory, not in an io_uring mapping.
They are searched in writable memory. Their SQEs are guessed from the liburing layout, or specify --sqes.
```

## `link-map`

Dump useful members of each link_map by iterating over the chain.

### Syntax

```text
usage: link-map [-h] [-e ELF_ADDRESS | -l LINK_MAP_ADDRESS] [-n] [-v]

options:
  -h, --help           show this help message and exit
  -e ELF_ADDRESS       the ELF header address of the executable to parse.
  -l LINK_MAP_ADDRESS  the link_map address to parse.
  -n, --no-pager       do not use the pager.
  -v, --verbose        verbose output (glibc only).
```

### Examples

```gdb
link-map                    # dump all loaded objects
link-map -e 0x555555554000  # dump specified address as ELF
link-map -l 0x7ffff7ffe2e0  # dump specified address as link_map
```

## `stdio-dump`

Dump members of stdin/stdout/stderr.

- Alias: `fp`

### Syntax

```text
usage: stdio-dump [-h] [-n] [address ...]

positional arguments:
  address         the FILE address to parse (default: stdin, stdout, stderr).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
stdio-dump                                # dump stdin, stdout and stderr
stdio-dump 0x5555555592a0                 # dump the FILE at the specified address (e.g., returned by fopen())
stdio-dump 0x5555555592a0 0x555555559480  # dump the FILEs side by side
```

## `unwind-info`

Show the effective DWARF unwind rules at the current or specified PC.

### Syntax

```text
usage: unwind-info [-h] [-v] [PC]

positional arguments:
  PC             the program counter to inspect. (default: current_arch.pc)

options:
  -h, --help     show this help message and exit
  -v, --verbose  decode the selected CIE and FDE.
```

### Examples

```gdb
unwind-info
unwind-info $pc
unwind-info -v $pc
unwind-info 0x55555555529a
```

# 02-f. Process Information - Security

## `aslr`

View / modify the ASLR setting of GDB.

### Syntax

```text
usage: aslr [-h] [{on,off}]

positional arguments:
  {on,off}    set the ASLR setting of GDB.

options:
  -h, --help  show this help message and exit
```

## `canary`

Display the canary value of the current process.

### Syntax

```text
usage: canary [-h] [-m MAX_SCAN_SIZE] [--region-size-threshold REGION_SIZE_THRESHOLD]

options:
  -h, --help            show this help message and exit
  -m, --max-scan-size MAX_SCAN_SIZE
                        maximum number of bytes to scan for canary copies (0: unlimited).
  --region-size-threshold REGION_SIZE_THRESHOLD
                        threshold for the size of anonymous maps to skip scanning (0: no skip). (default: 0x40000000)
```

### Notes

```text
Canary copies are searched for at pointer-aligned addresses in the readable and writable maps.
Each `Found at` is a candidate, since a value equal to the canary by chance is shown as well.
The scan size counts the bytes of the maps in order, including the unreadable pages.
```

## `capability`

Display the capabilities of the debugged process.

### Syntax

```text
usage: capability [-h] [-n] [-v]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
  -v, --verbose   also display detailed bit information.
```

## `checksec`

Check the security properties of the current executable or the one passed as an argument.

- Alias: `cs`

### Syntax

```text
usage: checksec [-h] [-r] [-f FILE]

options:
  -h, --help       show this help message and exit
  -r, --remote     parse remote binary if download feature is available.
  -f, --file FILE  the file path to parse.
```

### Examples

```gdb
checksec -f /bin/ls
checksec -r
```

## `exploitable`

Heuristically classify the exploitability of the current crash.

### Syntax

```text
usage: exploitable [-h] [-v]

options:
  -h, --help     show this help message and exit
  -v, --verbose  show every signal/heuristic detail that fed the risk rating.
```

### Examples

```gdb
exploitable
```

### Notes

```text
Inspects the current stop (a fatal signal) and gives an MSEC !exploitable-style
rating: EXPLOITABLE / PROBABLY_EXPLOITABLE / PROBABLY_NOT_EXPLOITABLE / UNKNOWN.
It is a heuristic triage hint (signal, $_siginfo fault address, $pc mapping, and
faulting instruction class), not a proof. Userland only.
```

## `mte-tags`

Display the MTE tag for the specified address (ARM64 only).

### Syntax

```text
usage: mte-tags [-h] ADDRESS [COUNT]

positional arguments:
  ADDRESS     the start address to display the MTE tag.
  COUNT       the number of MTE tags to display (one per 16 bytes).

options:
  -h, --help  show this help message and exit
```

## `ptr-demangle`

Demangle a mangled value by PTR_MANGLE.

### Syntax

```text
usage: ptr-demangle [-h] [-f] (--source | VALUE)

positional arguments:
  VALUE                 the value to demangle.

options:
  -h, --help            show this help message and exit
  --source              show the source instead of the demangled value.
  -f, --force-heuristic
                        do not use symbols to detect PTR_MANGLE.
```

## `ptr-mangle`

Mangle a pointer value by PTR_MANGLE.

### Syntax

```text
usage: ptr-mangle [-h] [-f] (--source | VALUE)

positional arguments:
  VALUE                 the value to mangle.

options:
  -h, --help            show this help message and exit
  --source              show the source instead of the mangled value.
  -f, --force-heuristic
                        do not use symbols to detect PTR_MANGLE.
```

## `search-mangled-ptr`

Search for mangled values in RW memory.

- Alias: `cookie`

### Syntax

```text
usage: search-mangled-ptr [-h] [-f] [-v] [-s START] [-l LENGTH] [-m MAX_RESULTS] [-x]

options:
  -h, --help            show this help message and exit
  -f, --force-heuristic
                        do not use symbols to detect PTR_MANGLE.
  -v, --verbose         show the section currently being searched.
  -s, --start START     start address of the search.
  -l, --length LENGTH   length of the search.
  -m, --max-results, --limit MAX_RESULTS
                        stop after this many matches (0: unlimited).
  -x, --exec-or-stack   show only the values decoded into executable regions or stacks.
```

### Notes

```text
The results are not exhaustive. A value that is itself a valid address, or a small integer (within a page of
0 or -1), is skipped, since a plain pointer or integer often decodes into a region by chance (especially on 32-bit).
```

## `sighands`

Display the signal dispositions of the current process.

- Alias: `sigactions`

### Syntax

```text
usage: sighands [-h] [-s] [-v] [-n]

options:
  -h, --help          show this help message and exit
  -s, --skip-default  skip the signals of SIG_DFL.
  -v, --verbose       also show sa_restorer, and the blocked signals and the alternate stack of the thread.
  -n, --no-pager      do not use the pager.
```

### Notes

```text
Reads dispositions by running rt_sigaction in the inferior; seccomp may block or terminate it.
Flags and Mask are ??? if the target refuses to query SIGKILL or SIGSTOP (always SIG_DFL).
If SIGTRAP is ignored or blocked, it may be reset to SIG_DFL and unblocked, as by any step or breakpoint on Linux.
```

# 02-g. Process Information - Symbol

## `magic`

Display useful userland addresses and offsets.

### Syntax

```text
usage: magic [-h] [-s | -j] [FILTER ...]

positional arguments:
  FILTER                filter string.

options:
  -h, --help            show this help message and exit
  -s, --smart           show only the most frequently used items.
  -j, --print-file-jumps
                        print _IO_xxx_jumps functions.
```

## `symbols`

List all symbols (shortcut for `maintenance print msymbols`) with coloring.

### Syntax

```text
usage: symbols [-h] [-t {t,d,b,a,s,i,u,?}] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -t, --type {t,d,b,a,s,i,u,?}
                        filter by symbol type, ignoring the case (e.g., `t` for both T and t).
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet execution.
```

### Notes

```text
The minimal symbols of GDB (e.g., of the ELF symbol tables) are listed, but the symbols only in DWARF
(e.g., the local variables) are not.
Before the process starts, the addresses in the files are shown without the memory maps.
```

# 02-h. Process Information - Type

## `dt`

Make it easier to use `ptype /ox TYPE` and `p ((TYPE*) ADDRESS)[0]`.

### Syntax

```text
usage: dt [-h] [-s] [-n] TYPE [ADDRESS]

positional arguments:
  TYPE            the type name, or an expression whose type is used like ptype.
  ADDRESS         the start address of the object to read as TYPE. (default: show the layout of TYPE)

options:
  -h, --help      show this help message and exit
  -s, --smart     override `context.smart_cpp_function_name = True` temporarily (not for ADDRESS).
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
dt "struct malloc_state"       # shortcut for `ptype /ox struct malloc_state`
dt struct malloc_state         # the same as above
dt "struct malloc_state" $rsp  # shortcut for `p ((struct malloc_state*) $rsp)[0]`
dt "struct 'b.c'::foo"         # the one in b.c of the types of the same name
```

### Notes

```text
This command is designed for several purposes.
1. When displaying a very large struct, you may want to use a pager because the results will not fit on one screen.
   However, using a pager, the color information disappears. This command calls the pager while preserving colors.
2. With `ptype /ox TYPE`, expanding member types recursively often makes the result too long and difficult to read.
   This command keeps the result compact by displaying only top-level members (and those of anonymous members).
3. With `p ((TYPE*) ADDRESS)[0]` for a large struct, the GDB setting `max-value-size` is too small to display it.
   This command adjusts it automatically.
4. When debugging a binary written in Go, the offset information of the type is not displayed.
   This command also displays the offset.
5. When debugging a binary written in Go, the `p ((TYPE*) ADDRESS)[0]` command fails with a syntax error.
   This is because the expression parser of GDB for Go does not accept the C-style cast.
   This command creates the display results on the Python side, so we can display it without any problems.
The offset of a bit-field is `byte:bit`, its size is that of the declared type, and `: N` is its width in bits.
Unlike `p`, the value is not recorded in the value history (e.g., `$`).
TYPE of a pointer or an array means its element, so ADDRESS is that of the struct, not of a pointer to it.
```

## `types`

List all types (shortcut for `info types`) with compaction.

### Syntax

```text
usage: types [-h] [-s] [-f FILTER] [-e EXCLUDE] [-E] [-S] [-T] [-U] [-c] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -s, --smart           override `context.smart_cpp_function_name = True` temporarily.
  -f, --filter FILTER   REGEXP include filter.
  -e, --exclude EXCLUDE
                        REGEXP exclude filter.
  -E, --no-enum         without enum.
  -S, --no-struct       without struct.
  -T, --no-typedef      without typedef.
  -U, --no-union        without union.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -v, --verbose         with the output of `dt` command.
```

### Notes

```text
The types of the same name in more than one file (e.g., a struct defined in each source file) are shown with
the file, which `dt` takes like `dt "struct 'b.c'::foo"`.
```

# 03-a. Memory - Search

## `find-syscall`

Find the syscall gadget.

### Syntax

```text
usage: find-syscall [-h] [-b NB_INSNS_BEFORE] [-s MAX_REGION_SIZE] [-n] [SECTION_OR_START_ADDR] [SIZE]

positional arguments:
  SECTION_OR_START_ADDR
                        section name or starting address of search range.
  SIZE                  search range size. Valid only when a start address is specified.

options:
  -h, --help            show this help message and exit
  -b, --nb-insns-before NB_INSNS_BEFORE
                        the number of previous instructions when printing syscall instruction.
  -s, --max-region-size MAX_REGION_SIZE
                        maximum search region size. (default: 0x10000000; 0: infinity)
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
find-syscall libc                   # search syscall from libc .text
find-syscall binary                 # 'binary' means the area of the executable itself
find-syscall 0x400000-0x404000      # search syscall from specific range
find-syscall 0x400000 0x4000        # another valid format
```

### Notes

```text
x86 searches `int 0x80`, `syscall` and `sysenter`, ARM32 searches both ARM and Thumb `svc #0` and
`svc #0x900000`-`#0x9fffff` of OABI (on an arm64 kernel, `svc #0x77` and `svc #0xad` only in [sigpage]),
MIPS also searches `syscall` of microMIPS if the binary is of microMIPS, PPC64 searches `sc` and `scv 0`,
SH4 searches `trapa #0x10`-`#0x1f`, and s390x searches `svc 0`-`svc 255`.
```

## `scan-section`

Find memory addresses mapped across different regions.

- Alias: `peek-pointers`, `leakfind`, `p2p`

### Syntax

```text
usage: scan-section [-h] [-s STRIDE] [HAYSTACK] [NEEDLE]

positional arguments:
  HAYSTACK             where to search for the needle. (default: any)
  NEEDLE               what to search for. (default: any)

options:
  -h, --help           show this help message and exit
  -s, --stride STRIDE  number of bytes between pointer candidates (default: pointer size, or 2 on m68k).
```

### Examples

```gdb
scan-section stack binary                        # scan binary address from stack
scan-section stack libc                          # scan libc address from stack
scan-section stack heap                          # scan heap address from stack
scan-section heap libc                           # scan libc address from heap
scan-section 0x555555772000-0x555555774000 libc  # support address range
scan-section any any
```

### Notes

```text
HAYSTACK and NEEDLE are `any`, `binary` (or `bin`), a region name (e.g., `heap`, `stack`, `libc`), or `START-END`.
`START-END` is a range of hexadecimal addresses with 0x, excluding END.
```

## `search-cfi-gadgets`

Search for CFI-valid, controllable gadgets in the executable area.

### Syntax

```text
usage: search-cfi-gadgets [-h] [-r] [-n] [-s START] [-l LENGTH] [-m MAX_SCAN_SIZE]

options:
  -h, --help            show this help message and exit
  -r, --rescan          do not use cache.
  -n, --no-pager        do not use the pager.
  -s, --start START     start address of the search.
  -l, --length LENGTH   length of the search.
  -m, --max-scan-size MAX_SCAN_SIZE
                        maximum number of bytes to scan (0: unlimited).
```

## `search-pattern`

Search for a pattern in memory.

- Alias: `xfind`, `xf`

### Syntax

```text
usage: search-pattern [-h] [--hex | --hex-regex] [-d] [-b] [-a ALIGNED] [-p PERM] [-i INTERVAL] [-l LIMIT] [-s MAX_REGION_SIZE] [--phys] [-k | -u] [-v] [-q] [-Q] [-S] PATTERN [SECTION_OR_START_ADDR] [SIZE]

positional arguments:
  PATTERN               search target value. "double-escaped string" or 0xXXXXXXXX style.
  SECTION_OR_START_ADDR
                        section name or starting address of search range.
  SIZE                  search range size. Valid only when a start address is specified.

options:
  -h, --help            show this help message and exit
  --hex                 interpret PATTERN as hex. Invalid characters are ignored.
  --hex-regex           interpret PATTERN as hex with REGEX-style. Spaces are ignored.
  -d, --disable-utf16   disable UTF-16 search if PATTERN is an ASCII string.
  -b, --big             interpret PATTERN as big endian if PATTERN is 0xXXXXXXXX style.
  -a, --aligned ALIGNED
                        alignment unit. (default: 1)
  -p, --perm PERM       the filter by permission. (default: r??)
  -i, --interval INTERVAL
                        the interval to skip searching from the last found position within the same section.
  -l, --limit LIMIT     the limit of the search result.
  -s, --max-region-size MAX_REGION_SIZE
                        maximum search region size, also for --hex-regex ranges. (default: 0x10000000; 0: infinity)
  --phys                treat START_ADDR as a physical address (available in qemu-system, vmware and kgdb).
  -k, --kernel-only     search from kernel area (available in qemu-system).
  -u, --user-only       search from user area (available in qemu-system).
  -v, --verbose         show the section currently being searched.
  -q, --quiet           suppress warnings.
  -Q, --quiet-region    suppress region information.
  -S, --quiet-symbol    do not show symbols even if they exist.
```

### Examples

```gdb
search-pattern ABCD                        # search for 'ABCD' from whole memory
search-pattern "\\x41\\x42\\x43\\x44"      # double-escaped string is also valid
search-pattern --hex "41 42 43 44"         # another valid format
search-pattern --hex-regex "4[0-9]424344"  # hex regex search
search-pattern 0x44434241                  # search for 0x44434241 (='ABCD') from whole memory
search-pattern 0x555555554000 stack        # search for 0x555555554000 (6-byte value) from stack
search-pattern 0x0000555555554000 stack    # search for 0x0000555555554000 (8-byte value) from stack
search-pattern AAAA binary                 # 'binary' means the area of the executable itself (usermode only)
search-pattern AAAA 0x400000-0x404000      # search for 'AAAA' from specific range
search-pattern AAAA 0x400000 0x4000        # another valid format
search-pattern AAAA heap --aligned 16      # search for 'AAAA' with 16-byte alignment
search-pattern AAAA -p r?-                 # search for 'AAAA' from r-- or rw-, but not from r-x or rwx
```

### Notes

```text
To efficiently search large memory regions, the search is usually performed internally by dividing
the region into chunks. The chunk size is 0x10 pages for qemu-system, and 0x400 pages for others.

However, when the --hex-regex option is enabled, this chunked search is disabled,
because it is difficult to implement regular expression searches that span multiple chunks.
A match of --hex-regex runs over the end of a region into the adjacent ones by up to 64 KiB.
```

## `strings`

Search ASCII strings recursively from a location or all userland regions.

### Syntax

```text
usage: strings [-h] [-f FILTER] [-e EXCLUDE] [-d DEPTH] [-r RANGE] [-s] [-m MINLEN] [--region-size-threshold REGION_SIZE_THRESHOLD] [-n] [-q] [LOCATION] [END_LOCATION]

positional arguments:
  LOCATION              the start location of the search. (default: all userland regions)
  END_LOCATION          the end location of the search. (default: end of region or LOCATION+pagesize)

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   REGEXP include filter.
  -e, --exclude EXCLUDE
                        REGEXP exclude filter.
  -d, --depth DEPTH     recursive depth. (default: 0)
  -r, --range RANGE     search range for the recursive search. (default: 64)
  -s, --skip-save       do not save the output.
  -m, --minlen MINLEN   minimum string length. (default: 7)
  --region-size-threshold REGION_SIZE_THRESHOLD
                        threshold for the size of anonymous maps to skip searching (0: no skip). (default: 0x40000000)
  -n, --no-pager        do not use the pager.
  -q, --quiet           disable the progress bar.
```

### Examples

```gdb
strings                                                   # search all userland regions
strings 0x00007ffffffde000 0x00007ffffffff000             # exact specification
strings 0x00007ffffffde000                                # guess the search end location
strings -m 10 0x00007ffffffde000 0x00007ffffffff000       # filter by length
strings -d 1 0x00007ffffffde000 0x00007ffffffff000        # if an address is found, it will be followed up
strings -f "GLIBC" 0x00007ffffffde000 0x00007ffffffff000  # filter by REGEXP (-f, -e); double each backslash
```

## `value-scan`

The base command to narrow down the addresses by the value.

### Syntax

```text
usage: value-scan [-h] {new,next,undo,list,reset} ...

options:
  -h, --help            show this help message and exit

command:
  {new,next,undo,list,reset}
```

### Examples

```gdb
value-scan new 100          # search writable memory for the dword value 100
value-scan next 99          # keep only the candidates that became 99
value-scan next changed     # keep only the candidates changed since the last scan
value-scan next increased   # keep only the candidates that increased since the last scan
value-scan new -u           # take all the dword values in writable memory, for a value not shown anywhere
value-scan next decreased 5 # keep only the candidates that decreased by 5 since the last scan
value-scan undo             # cancel the last `next`
value-scan list             # show the remaining candidates
value-scan reset            # discard the candidates
```

### Notes

```text
The candidates are of the process where `new` ran, and `new` in another inferior replaces them.
The candidates are discarded when the process exits or is restarted.
```

## `value-scan list`

Display the remaining candidates.

### Syntax

```text
usage: value-scan list [-h] [-l LIMIT] [-n]

options:
  -h, --help         show this help message and exit
  -l, --limit LIMIT  the limit of the displayed candidates. (default: 0x40; 0: infinity)
  -n, --no-pager     do not use the pager.
```

### Examples

```gdb
value-scan list         # show the first 0x40 candidates
value-scan list -l 0    # show all candidates
```

### Notes

```text
The candidates are of the process where `new` ran, and `new` in another inferior replaces them.
The candidates are discarded when the process exits or is restarted.
```

## `value-scan new`

Search writable memory for the value to start a new scan.

### Syntax

```text
usage: value-scan new [-h] [-t {byte,word,dword,qword,float,double}] [--signed] [-a ALIGNED] [-s MAX_REGION_SIZE] [-e EPSILON] [-u] [VALUE]

positional arguments:
  VALUE                 the value to search for.

options:
  -h, --help            show this help message and exit
  -t, --type {byte,word,dword,qword,float,double}
                        the type of the value. (default: dword)
  --signed              treat the integer as signed for increased, decreased and display.
  -a, --aligned ALIGNED
                        alignment unit. (default: the ABI alignment of the type)
  -s, --max-region-size MAX_REGION_SIZE
                        maximum search region size. (default: 0x10000000; 0: infinity)
  -e, --epsilon EPSILON
                        compare float and double values within this tolerance, also VALUE and the amount of increased and decreased of `next`, but not changed and unchanged. (default: exact match)
  -u, --unknown         take all the values in writable memory as candidates, instead of VALUE.
```

### Examples

```gdb
value-scan new 100                   # search for the dword value 100
value-scan new -t byte -1            # search for the byte value 0xff
value-scan new -t float 1.5          # search for the float value 1.5
value-scan new -t double -e 1e-9 0.3 # search for the double value 0.3 within 1e-9 (e.g., 0.1 + 0.2)
value-scan new -a 1 0x1234           # search for the dword value 0x1234 at any alignment
value-scan new -t word -- -0x10      # `--` is needed for a negative value other than decimal
value-scan new -u                    # take all the dword values, for a value not shown anywhere
```

### Notes

```text
The candidates are of the process where `new` ran, and `new` in another inferior replaces them.
The candidates are discarded when the process exits or is restarted.
```

## `value-scan next`

Narrow down the candidates by the current value.

### Syntax

```text
usage: value-scan next [-h] CONDITION [VALUE ...]

positional arguments:
  CONDITION   the value to keep, or "changed", "unchanged", "increased", "decreased" or "between".
  VALUE       the amount of increased and decreased (default: any), or LOW and HIGH of between.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
value-scan next 99           # keep only the candidates that became 99
value-scan next changed      # keep only the candidates changed since the last scan
value-scan next unchanged    # keep only the candidates not changed since the last scan
value-scan next increased    # keep only the candidates that increased since the last scan
value-scan next decreased    # keep only the candidates that decreased since the last scan
value-scan next decreased 5  # keep only the candidates that decreased by 5 since the last scan
value-scan next between 1 9  # keep only the candidates from 1 to 9
value-scan next -- -0x10     # `--` is needed for a negative value other than decimal
```

### Notes

```text
The tolerance of `value-scan new -e` is used for VALUE and the amount of increased and decreased.
changed and unchanged compare the bytes (e.g., 1.0 to 1.001 is changed, and -0.0 to 0.0 is also changed).
```

## `value-scan reset`

Discard the candidates.

### Syntax

```text
usage: value-scan reset [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The candidates are of the process where `new` ran, and `new` in another inferior replaces them.
The candidates are discarded when the process exits or is restarted.
```

## `value-scan undo`

Undo the last `value-scan next`.

### Syntax

```text
usage: value-scan undo [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The candidates are of the process where `new` ran, and `new` in another inferior replaces them.
The candidates are discarded when the process exits or is restarted.
```

## `xref-telescope`

Recursively search for cross-references to a pattern in memory.

### Syntax

```text
usage: xref-telescope [-h] [-l LIMIT] [-s MAX_REGION_SIZE] [-v] [-n] PATTERN [DEPTH]

positional arguments:
  PATTERN               search pattern.
  DEPTH                 max recursive depth, up to 100. (default: 1)

options:
  -h, --help            show this help message and exit
  -l, --limit LIMIT     the limit of the matches in all depths.
  -s, --max-region-size MAX_REGION_SIZE
                        maximum search region size. (default: 0x10000000; 0: infinity)
  -v, --verbose         show the progress of the search in each section.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
xref-telescope AAAA 2                    # search string with depth level 2
xref-telescope "\\x41\\x41\\x41\\x41" 2  # use double-escape string
xref-telescope 0x555555554000 2          # search value
```

### Notes

```text
To efficiently search large memory regions, the search is usually performed internally by dividing
the region into chunks. The chunk size is 0x10 pages for qemu-system, and 0x400 pages for others.

However, when the --hex-regex option is enabled, this chunked search is disabled,
because it is difficult to implement regular expression searches that span multiple chunks.
A match of --hex-regex runs over the end of a region into the adjacent ones by up to 64 KiB.
```

## `xref-to-string`

Find xref to specified string (shortcut for `xref-telescope STRING 2`).

### Syntax

```text
usage: xref-to-string [-h] [-n] STRING

positional arguments:
  STRING          search string.

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

# 03-b. Memory - View

## `hexdump`

Display the hexdump from the memory location specified.

- Alias: `hd`

### Syntax

```text
usage: hexdump [-h] [--phys] [-r] [-f] [-s] [-n] [{byte,word,dword,qword}] LOCATION [COUNT]

positional arguments:
  {byte,word,dword,qword}
                        dump mode. It also works if you specify the first character. (default: byte)
  LOCATION              the memory address to dump.
  COUNT                 the number of bytes to dump, regardless of the display unit. (default: 256)

options:
  -h, --help            show this help message and exit
  --phys                treat LOCATION as a physical address (qemu-system, vmware and kgdb only).
  -r, --reverse         display in reverse order line by line.
  -f, --full            display repeated lines without collapsing them.
  -s, --symbol          display the symbol.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
hexdump $sp
hexdump qword $sp 0x40
hexdump byte q          # a symbol named like a format (e.g., `q`) needs the format before it
```

### Notes

```text
-r also goes to lower addresses by Enter, and shows the readable part at the end of the range first
(the start of it is shown only if the end is unreadable).
```

## `hexdump-flexible`

Display the hexdump with user-defined format.

### Syntax

```text
usage: hexdump-flexible [-h] [--phys] [-t IDX TAG] [-n] FORMAT LOCATION [COUNT]

positional arguments:
  FORMAT             dump format of a line: B/H/I/L/Q (unsigned, 1/2/4/4/8 bytes), b/h/i/l/q (signed) and f/d (float, 4/8 bytes) with counts, `-` to skip the next one, and the leading `<` or `>` for the endian.
  LOCATION           the memory address to dump.
  COUNT              the count of displayed lines, each of which is FORMAT. (default: 1)

options:
  -h, --help         show this help message and exit
  --phys             treat LOCATION as a physical address (qemu-system, vmware and kgdb only).
  -t, --tag IDX TAG  display TAG at the line of IDX (0-origin). It can be specified multiple times.
  -n, --no-pager     do not use the pager.
```

### Examples

```gdb
hexdump-flexible "2Q2I2H2B" $rsp 4  # "Show qword*2, dword*2, short*2, byte*2" from $rsp and repeat 4 times
hexdump-flexible "4Q-2Q" $rsp 4     # "Show qword*4 and skip qword*2" from $rsp and repeat 4 times
hexdump-flexible -- "-2Q4Q" $rsp 4  # "Skip qword*2 and show qword*4"; `--` is needed for FORMAT starting with `-`
hexdump-flexible 2Q $sp 4 -t 1 ret  # with the tag "ret" at the line of +001
```

## `jmpbuf`

Display the registers saved in a jmp_buf or sigjmp_buf of glibc, musl or uClibc-ng, with PTR_MANGLE decoded.

### Syntax

```text
usage: jmpbuf [-h] [-f] LOCATION

positional arguments:
  LOCATION              the address of jmp_buf or sigjmp_buf.

options:
  -h, --help            show this help message and exit
  -f, --force-heuristic
                        do not use symbols to detect PTR_MANGLE.
```

### Examples

```gdb
jmpbuf &env                 # jmp_buf env; or sigjmp_buf env;
jmpbuf $rdi                 # the 1st argument of setjmp, longjmp, siglongjmp, etc.
```

## `json`

The base command to pretty print JSON.

### Syntax

```text
usage: json [-h] {memory,value} ...

options:
  -h, --help      show this help message and exit

command:
  {memory,value}
```

## `json memory`

Pretty print JSON from memory values.

### Syntax

```text
usage: json memory [-h] [-r MAX_READ] [-n] LOCATION

positional arguments:
  LOCATION              start address for JSON.

options:
  -h, --help            show this help message and exit
  -r, --max-read MAX_READ
                        maximum bytes to inspect, including the NUL terminator. (default: 0x100000)
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
json memory $rdi
json memory $rdi --max-read 0x20_0000
```

## `json value`

Pretty print JSON from specified value.

### Syntax

```text
usage: json value [-h] [-n] VALUE

positional arguments:
  VALUE           the string of JSON. Enclose it in single quotes, unless it is an object or an array.

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
json value '["foo", {"bar": ["baz", null, 1.0, 2]}]'
json value {"foo": [1, "bar"]}
```

## `sigreturn`

Display stack values for sigreturn syscall.

### Syntax

```text
usage: sigreturn [-h] [-r | -N] [-n] [LOCATION]

positional arguments:
  LOCATION        the address interpreted as the beginning of a sigframe, or the ucontext_t on architectures other than x86/arm/SPARC without -N. (default: from current_arch.sp in the handler or at the sigreturn syscall)

options:
  -h, --help      show this help message and exit
  -r, --rt        interpret the frame as a realtime (SA_SIGINFO) frame on i386/ARM32/MIPS o32/PPC32/s390x/SH4/m68k/Alpha. (default: detect it in the handler or at the sigreturn syscall; if LOCATION is given, a non-realtime frame on i386/ARM32 and a realtime one on the others)
  -N, --non-rt    interpret the frame as a non-realtime frame on the architectures of -r.
  -n, --no-pager  do not use the pager.
```

## `ucontext`

Display the register state saved in a ucontext_t or mcontext_t.

### Syntax

```text
usage: ucontext [-h] [-m] [-n] LOCATION

positional arguments:
  LOCATION        the address of ucontext_t (or mcontext_t if -m is specified).

options:
  -h, --help      show this help message and exit
  -m, --mcontext  interpret LOCATION as mcontext_t (e.g., &uc->uc_mcontext).
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
ucontext $rdx                 # the 3rd argument of a SA_SIGINFO handler
ucontext $rdi                 # the 1st argument of getcontext, setcontext, makecontext and swapcontext
ucontext -m 0x7fffffffd9e8    # struct sigcontext of x86-64, which is the same as mcontext_t
```

### Notes

```text
struct sigcontext is not mcontext_t on PPC32, s390x, m68k and SPARC, and -m cannot read it there.
uc_mcontext of PPC32 is a union of pointers, so give its uc_regs, which points to mcontext_t, to -m.
SPARC64 passes &sf->info and SPARC32 passes &sf->regs to the 3rd argument of a SA_SIGINFO handler, which are
not ucontext_t, so show the frame by sigreturn instead.
On QEMU-user of SH4 on a 64-bit host, give the 3rd argument of a SA_SIGINFO handler + 8, since uc_stack and
the later fields are 8 bytes behind in its frame, where uc_flags and uc_link are not shown correctly.
QEMU-user of Nios II on a 64-bit host has gregs of 8 bytes each in the frame of a signal handler, so show it by
sigreturn instead.
On ARC, getcontext of the glibc by Synopsys (arc32-snps-linux-gnu) writes uc_sigmask at +320 instead of +192, so
it is not shown correctly.
```

## `xc`

Dump address like x/x command, but with coloring at some intervals.

### Syntax

```text
usage: xc [-h] [--phys] [-i INTERVAL] [-c COLOR_NUM] [-n] [-q] [FMT] ADDRESS

positional arguments:
  FMT                   the format of `x` like /16gx, whose `/` may be omitted.
  ADDRESS               dump address.

options:
  -h, --help            show this help message and exit
  --phys                treat ADDRESS as a physical address (qemu-system and vmware only).
  -i, --interval INTERVAL
                        change the color every INTERVAL lines. (default: not changed)
  -c, --color-num COLOR_NUM
                        the number of colors used by -i (1-5). (default: 4)
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet mode.
```

### Examples

```gdb
xc /32gx -i 2 $rsp  # x/32gx $rsp, changing the color every 2 lines
```

### Notes

```text
Memory is read by `x` of GDB, so the address that GEF reads in other ways is not readable
(e.g., a module of MIPS out of the TLB under qemu-system). Use `hexdump` or `xs` for it.
```

## `xs`

Dump string like x/s command, but with hex-string style.

### Syntax

```text
usage: xs [-h] [--phys] [-w {1,2,4}] [-u] [-l MAX_LENGTH] [-r MAX_READ] [-H] [-n] [-q] [COUNT] ADDRESS

positional arguments:
  COUNT                 the number of strings to display, also as /Ns or Ns like x/s. (default: 1)
  ADDRESS               dump target address.

options:
  -h, --help            show this help message and exit
  --phys                treat ADDRESS as a physical address (qemu-system, vmware and kgdb only).
  -w, --width {1,2,4}   the size of a character. 2 and 4 are UTF-16 and UTF-32 in the target endianness. (default: 1)
  -u, --utf8            decode the string as UTF-8.
  -l, --max-length MAX_LENGTH
                        maximum number of characters to display. 0 means unlimited. (default: context.nb_max_string_length)
  -r, --max-read MAX_READ
                        maximum bytes to inspect per string (up to 16 MiB). 0 means 16 MiB. (default: 0)
  -H, --hex             show in hex style.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet mode.
```

### Examples

```gdb
xs $rdi       # like x/s $rdi
xs 4 $rdi     # like x/4s $rdi
xs -u $rdi    # show the characters of UTF-8
xs -w 4 $rdi  # like x/ws $rdi for wchar_t on Linux
```

## `xxd`

Display the hexdump from the memory location specified (shortcut for `hexdump byte`).

### Syntax

```text
usage: xxd [-h] [--phys] [-r] [-f] [-s] [-n] LOCATION [COUNT]

positional arguments:
  LOCATION        the memory address to dump.
  COUNT           the number of bytes to dump. (default: 256)

options:
  -h, --help      show this help message and exit
  --phys          treat LOCATION as a physical address (qemu-system, vmware and kgdb only).
  -r, --reverse   display in reverse order line by line.
  -f, --full      display repeated lines without collapsing them.
  -s, --symbol    display the symbol.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
xxd $sp
xxd $sp 0x40
```

### Notes

```text
-r also goes to lower addresses by Enter, and shows the readable part at the end of the range first
(the start of it is shown only if the end is unreadable).
```

# 03-c. Memory - Compare

## `bincompare`

Compare a binary file with memory to look for badchars.

### Syntax

```text
usage: bincompare [-h] [--file-offset FILE_OFFSET] [-f] [-n] FILENAME ADDRESS [SIZE]

positional arguments:
  FILENAME              specifies the binary file to be compared.
  ADDRESS               specifies the memory address.
  SIZE                  specifies the size.

options:
  -h, --help            show this help message and exit
  --file-offset FILE_OFFSET
                        specifies the file offset.
  -f, --full            also display the lines that are the same on both sides.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
The differing bytes are shown in bold, and with -f, the differing lines start with `!`.
Without the colors, the differing bytes are marked by `^` under them.
```

## `memcmp`

Compare the memory contents of two locations.

### Syntax

```text
usage: memcmp [-h] [--phys1] [--phys2] [-f] [-t] [-n] LOCATION1 LOCATION2 SIZE

positional arguments:
  LOCATION1             first address for comparison.
  LOCATION2             second address for comparison.
  SIZE                  the size for comparison.

options:
  -h, --help            show this help message and exit
  --phys1               treat LOCATION1 as a physical address (qemu-system, vmware and kgdb only).
  --phys2               treat LOCATION2 as a physical address (qemu-system, vmware and kgdb only).
  -f, --full            also display the lines that are the same on both sides.
  -t, --telescope-like  compare the output like telescope.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
memcmp $rdi $rsi 0x40
memcmp -t $rdi $rsi 0x40  # compare pointer-sized values
```

### Notes

```text
`*` stands for the omitted lines that are the same on both sides (shown with -f).
Each line of -t is `ADDRESS|OFFSET|INDEX: VALUE` of both sides, compared in units of the pointer size.
The differing bytes, or OFFSET|INDEX of the differing values with -t, are shown in bold.
With -f, the differing lines start with `!`. Without the colors, the differing bytes are marked by `^` under them.
```

# 03-d. Memory - Patch

## `memcpy`

Copy the contents of one memory to another.

### Syntax

```text
usage: memcpy [-h] [--phys1] [--phys2] TO_ADDRESS FROM_ADDRESS SIZE

positional arguments:
  TO_ADDRESS    destination of memcpy.
  FROM_ADDRESS  source of memcpy.
  SIZE          the size for memcpy.

options:
  -h, --help    show this help message and exit
  --phys1       treat TO_ADDRESS as a physical address (qemu-system and vmware only).
  --phys2       treat FROM_ADDRESS as a physical address (qemu-system, vmware and kgdb only).
```

### Examples

```gdb
memcpy $rdi $rsi 0x20  # copy 0x20 bytes from [rsi] to [rdi]
```

### Notes

```text
memcpy dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | CCCCCCCC ]

memswap dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | AAAAAAAA ]

meminsert dst src 16 8
           <-------size1-------> <--size2->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | AAAAAAAA | BBBBBBBB ]
  It writes size1+size2 bytes from dst, so the size2 bytes at dst+size1 are lost unless src is there.
```

## `meminsert`

Insert the contents of one memory into another.

### Syntax

```text
usage: meminsert [-h] [--phys1] [--phys2] TO_ADDRESS FROM_ADDRESS SIZE1 SIZE2

positional arguments:
  TO_ADDRESS    destination of meminsert.
  FROM_ADDRESS  source of meminsert.
  SIZE1         the pushed back size for meminsert.
  SIZE2         the inserted (slid) size for meminsert.

options:
  -h, --help    show this help message and exit
  --phys1       treat TO_ADDRESS as a physical address (qemu-system and vmware only).
  --phys2       treat FROM_ADDRESS as a physical address (qemu-system, vmware and kgdb only).
```

### Examples

```gdb
meminsert $rdi $rdi+0x10 0x10 8
```

### Notes

```text
memcpy dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | CCCCCCCC ]

memswap dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | AAAAAAAA ]

meminsert dst src 16 8
           <-------size1-------> <--size2->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | AAAAAAAA | BBBBBBBB ]
  It writes size1+size2 bytes from dst, so the size2 bytes at dst+size1 are lost unless src is there.
```

## `memset`

Set the value to the memory range.

### Syntax

```text
usage: memset [-h] [--phys] TO_ADDRESS VALUE SIZE

positional arguments:
  TO_ADDRESS  destination of memset.
  VALUE       the value to write.
  SIZE        the size for memset.

options:
  -h, --help  show this help message and exit
  --phys      treat TO_ADDRESS as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
memset $rsp 0xff 0x20
```

### Notes

```text
If you want to specify a large value for `VALUE`, use the `patch string` command.
```

## `memswap`

Swap the contents of one memory with another.

### Syntax

```text
usage: memswap [-h] [--phys1] [--phys2] SWAP_ADDRESS1 SWAP_ADDRESS2 SIZE

positional arguments:
  SWAP_ADDRESS1  swap target address.
  SWAP_ADDRESS2  another swap target address.
  SIZE           the size for memory swap.

options:
  -h, --help     show this help message and exit
  --phys1        treat SWAP_ADDRESS1 as a physical address (qemu-system and vmware only).
  --phys2        treat SWAP_ADDRESS2 as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
memswap $rdi $rsi 0x20
```

### Notes

```text
memcpy dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | CCCCCCCC ]

memswap dst src 8
                                 <--size-->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | BBBBBBBB | AAAAAAAA ]

meminsert dst src 16 8
           <-------size1-------> <--size2->
            dst                   src
  Before: [ AAAAAAAA | BBBBBBBB | CCCCCCCC ]
  After : [ CCCCCCCC | AAAAAAAA | BBBBBBBB ]
  It writes size1+size2 bytes from dst, so the size2 bytes at dst+size1 are lost unless src is there.
```

## `patch`

The base command to write specified values to the specified address.

### Syntax

```text
usage: patch [-h] {byte,word,dword,qword,string,hex,pattern,nop,inf,trap,ret,syscall,range-replace,history,revert,undo,redo} ...

options:
  -h, --help            show this help message and exit

command:
  {byte,word,dword,qword,string,hex,pattern,nop,inf,trap,ret,syscall,range-replace,history,revert,undo,redo}
```

## `patch byte`

Write the specified BYTE to the specified address.

- Alias: `patch b`

### Syntax

```text
usage: patch byte [-h] [-e] [--phys] LOCATION BYTE [BYTE ...]

positional arguments:
  LOCATION    the memory address to patch.
  BYTE        the values to patch, written in order (1 byte each).

options:
  -h, --help  show this help message and exit
  -e          reverse endian (no effect for BYTE).
  --phys      treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch byte    $rip 0x41 0x41 0x41 0x41 0x41
patch byte -e $rip 0x41 0x41 0x41 0x41 0x41  # -e is ignored
```

## `patch dword`

Write the specified DWORD to the specified address.

- Alias: `patch d`

### Syntax

```text
usage: patch dword [-h] [-e] [--phys] LOCATION DWORD [DWORD ...]

positional arguments:
  LOCATION    the memory address to patch.
  DWORD       the values to patch, written in order (4 bytes each).

options:
  -h, --help  show this help message and exit
  -e          reverse endian.
  --phys      treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch dword    $rip 0x41424344  # write `DCBA` to [rip]
patch dword -e $rip 0x41424344  # write `ABCD` to [rip]
```

## `patch hex`

Write the specified hex string to the specified address.

### Syntax

```text
usage: patch hex [-h] [--phys] LOCATION "hex-string" [LENGTH]

positional arguments:
  LOCATION      the memory address to patch.
  "hex-string"  the string to write to memory.
  LENGTH        the number of bytes to patch, repeating or truncating the input. (default: the input length)

options:
  -h, --help    show this help message and exit
  --phys        treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch hex $sp "4141414142424242"
```

## `patch history`

Display the patch history stack.

- Alias: `patch list`

### Syntax

```text
usage: patch history [-h] [-n] [-v] [--redo]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
  -v, --verbose   display all patches of each group and all bytes without truncation.
  --redo          display patches available to redo.
```

## `patch inf`

Patch the instruction(s) at the given address with an infinite loop.

### Syntax

```text
usage: patch inf [-h] [--mode {arm,thumb}] [--phys] [LOCATION]

positional arguments:
  LOCATION            the memory address to patch. An odd one selects Thumb on ARM32, and MIPS16e or microMIPS on MIPS. (default: current_arch.pc)

options:
  -h, --help          show this help message and exit
  --mode {arm,thumb}  select the instruction mode at LOCATION (ARM32 only).
  --phys              treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch inf $pc
```

## `patch nop`

Patch the instruction(s) at the given address with NOP.

- Alias: `nop`

### Syntax

```text
usage: patch nop [-h] [--mode {arm,thumb}] [--phys] [-b BYTE_LENGTH | -i INST_COUNT] [LOCATION]

positional arguments:
  LOCATION            the memory address to patch. An odd one selects Thumb on ARM32, and MIPS16e or microMIPS on MIPS. (default: current_arch.pc)

options:
  -h, --help          show this help message and exit
  --mode {arm,thumb}  select the instruction mode at LOCATION (ARM32 only).
  --phys              treat LOCATION as a physical address (qemu-system and vmware only). -i disassembles it, which needs QEMU 4.1 or later, but -b does not.
  -b BYTE_LENGTH      the patch length in bytes (up to 1 MiB) instead of -i.
  -i INST_COUNT       the number of instructions to patch (up to 0x10000). (default: 1)
```

### Examples

```gdb
patch nop $pc -i 2
```

## `patch pattern`

Write a pattern string to the specified memory address.

### Syntax

```text
usage: patch pattern [-h] [--phys] [-c CHARSET] [-n PERIOD] [-d] [LOCATION] LENGTH

positional arguments:
  LOCATION              the memory address to patch. (not required with -d)
  LENGTH                the number of bytes to patch (up to 16 MiB).

options:
  -h, --help            show this help message and exit
  --phys                treat LOCATION as a physical address (qemu-system and vmware only).
  -c, --charset CHARSET
                        the charset of the pattern. (default: abc..z)
  -n, --period PERIOD   the length of each unique subsequence. (default: target pointer size)
  -d, --dry-run         only generate patterns (do not patch memory).
```

### Examples

```gdb
patch pattern $sp 128
patch pattern -d 128
patch pattern -n 4 $sp 128  # the pattern of pwntools, which `pattern search -n 4` finds
```

## `patch qword`

Write the specified QWORD to the specified address.

- Alias: `patch q`

### Syntax

```text
usage: patch qword [-h] [-e] [--phys] LOCATION QWORD [QWORD ...]

positional arguments:
  LOCATION    the memory address to patch.
  QWORD       the values to patch, written in order (8 bytes each).

options:
  -h, --help  show this help message and exit
  -e          reverse endian.
  --phys      treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch qword    $rip 0x4142434445464748  # write `HGFEDCBA` to [rip]
patch qword -e $rip 0x4142434445464748  # write `ABCDEFGH` to [rip]
```

## `patch range-replace`

Replace all occurrences of a specific byte sequence in the specified range with another byte sequence.

### Syntax

```text
usage: patch range-replace [-h] [--phys] [-v] START_ADDR END_ADDR HEX_STR_FROM HEX_STR_TO

positional arguments:
  START_ADDR     start address to search.
  END_ADDR       exclusive end address for searching and writing.
  HEX_STR_FROM   the hex string to search for (source pattern).
  HEX_STR_TO     the replacement bytes; all writes must fit in the range and must not overlap.

options:
  -h, --help     show this help message and exit
  --phys         treat START_ADDR and END_ADDR as physical addresses (qemu-system and vmware only).
  -v, --verbose  display each replacement.
```

### Examples

```gdb
patch range-replace 0x400000 0x401000 "ebfe" "9090"
```

### Notes

```text
HEX_STR_TO overwrites each occurrence from its start, so a shorter one leaves the rest of the occurrence.
```

## `patch redo`

Reapply the most recently undone patch groups.

### Syntax

```text
usage: patch redo [-h] [--drop] [--all | COUNT]

positional arguments:
  COUNT       the number of patch groups to redo. (default: 1)

options:
  -h, --help  show this help message and exit
  --all       redo all undone patch groups.
  --drop      discard the undone patch groups without redoing them.
```

### Examples

```gdb
patch redo        # redo the last undone patch command.
patch redo 2      # redo the next two undone patch commands.
patch redo --all  # redo all undone patch commands.
patch redo --drop # discard the last undone patch command that cannot be redone.
```

### Notes

```text
A new patch or a successful patch revert discards the redo history for the current target.
```

## `patch ret`

Patch the instruction(s) at the given address with a return instruction.

### Syntax

```text
usage: patch ret [-h] [--mode {arm,thumb}] [--phys] [--return-mode {leaf,windowed,call0,far}] [--pop BYTES] [--interworking | --no-interworking] [LOCATION]

positional arguments:
  LOCATION              the memory address to patch. An odd one selects Thumb on ARM32, and MIPS16e or microMIPS on MIPS. (default: current_arch.pc)

options:
  -h, --help            show this help message and exit
  --mode {arm,thumb}    select the instruction mode at LOCATION (ARM32 only).
  --phys                treat LOCATION as a physical address (qemu-system and vmware only).
  --return-mode {leaf,windowed,call0,far}
                        select the return form: retl/nop (leaf) or ret/restore (windowed) of SPARC, retw (windowed) or ret (call0) of Xtensa, retf (far) of x86_16.
  --pop BYTES           the bytes of the arguments that `ret imm16` or `retf imm16` pops (x86 only, e.g., stdcall).
  --interworking        use BX LR when ARM interworking support cannot be detected.
  --no-interworking     use MOV PC, LR for ARM CPUs without interworking support.
```

### Examples

```gdb
patch ret $pc
```

## `patch revert`

Revert patches recorded in the patch history stack.

### Syntax

```text
usage: patch revert [-h] (--all | TARGET_STATE)

positional arguments:
  TARGET_STATE  the history state index number to revert to. All the patches newer than it are reverted.

options:
  -h, --help    show this help message and exit
  --all         revert all patches.
```

### Examples

```gdb
patch revert 0  # do nothing (keep the current state).
patch revert 2  # roll back to history state [2].
```

## `patch string`

Write the specified string to the specified memory address.

### Syntax

```text
usage: patch string [-h] [--phys] LOCATION "double backslash-escaped string" [LENGTH]

positional arguments:
  LOCATION              the memory address to patch.
  "double backslash-escaped string"
                        the string to write to memory.
  LENGTH                the number of bytes to patch, repeating or truncating the input. (default: the input length)

options:
  -h, --help            show this help message and exit
  --phys                treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch string $sp "AAAABBBB"
patch string $sp "\\x41\\x41\\x41\\x41\\x42\\x42\\x42\\x42"
```

## `patch syscall`

Patch the instruction(s) at the given address with a syscall instruction.

### Syntax

```text
usage: patch syscall [-h] [--mode {arm,thumb}] [--phys] [LOCATION]

positional arguments:
  LOCATION            the memory address to patch. An odd one selects Thumb on ARM32, and MIPS16e or microMIPS on MIPS. (default: current_arch.pc)

options:
  -h, --help          show this help message and exit
  --mode {arm,thumb}  select the instruction mode at LOCATION (ARM32 only).
  --phys              treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch syscall $pc
```

## `patch trap`

Patch the instruction(s) at the given address with a breakpoint or trap instruction (if available).

### Syntax

```text
usage: patch trap [-h] [--mode {arm,thumb}] [--phys] [LOCATION]

positional arguments:
  LOCATION            the memory address to patch. An odd one selects Thumb on ARM32, and MIPS16e or microMIPS on MIPS. (default: current_arch.pc)

options:
  -h, --help          show this help message and exit
  --mode {arm,thumb}  select the instruction mode at LOCATION (ARM32 only).
  --phys              treat LOCATION as a physical address (qemu-system and vmware only). The instruction is disassembled, which needs QEMU 4.1 or later.
```

### Examples

```gdb
patch trap $pc
```

## `patch undo`

Undo the most recent patch groups.

### Syntax

```text
usage: patch undo [-h] [--drop] [--all | COUNT]

positional arguments:
  COUNT       the number of patch groups to undo. (default: 1)

options:
  -h, --help  show this help message and exit
  --all       undo all patch groups.
  --drop      discard the patch groups without undoing them.
```

### Examples

```gdb
patch undo        # undo the last patch command.
patch undo 2      # undo the last two patch commands.
patch undo --all  # undo all patch commands.
patch undo --drop # discard the last patch command that cannot be undone (e.g., unmapped memory).
```

### Notes

```text
A new patch or a successful patch revert discards the redo history for the current target.
```

## `patch word`

Write the specified WORD to the specified address.

- Alias: `patch w`

### Syntax

```text
usage: patch word [-h] [-e] [--phys] LOCATION WORD [WORD ...]

positional arguments:
  LOCATION    the memory address to patch.
  WORD        the values to patch, written in order (2 bytes each).

options:
  -h, --help  show this help message and exit
  -e          reverse endian.
  --phys      treat LOCATION as a physical address (qemu-system and vmware only).
```

### Examples

```gdb
patch word    $rip 0x4142  # write `BA` to [rip]
patch word -e $rip 0x4142  # write `AB` to [rip]
```

## `stub`

Stub out the specified function to skip it. (e.g., fork)

- Alias: `deactivate`

### Syntax

```text
usage: stub [-h] [-r RETVAL] LOCATION

positional arguments:
  LOCATION             address/symbol to stub out.

options:
  -h, --help           show this help message and exit
  -r, --retval RETVAL  the return value from stub. (default: 0)
```

### Examples

```gdb
stub -r 0 fork
stub -r 0 ptrace  # also before `run` (e.g., for the call from a constructor)
```

# 03-e. Memory - Calculation

## `base-n-decode`

The base command to decode baseN.

### Syntax

```text
usage: base-n-decode [-h] {memory,file,value} ...

options:
  -h, --help           show this help message and exit

command:
  {memory,file,value}
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-decode file`

Decode baseN from file.

### Syntax

```text
usage: base-n-decode file [-h] [-n] FILE [START_POS] [SIZE]

positional arguments:
  FILE            the filepath for baseN decoding.
  START_POS       the start position for baseN decoding.
  SIZE            the size for baseN decoding (up to 1 MiB).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-decode file /tmp/data.bin
base-n-decode file /tmp/data.bin 0x10 0x20
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-decode memory`

Decode baseN from memory values.

### Syntax

```text
usage: base-n-decode memory [-h] [-n] LOCATION SIZE

positional arguments:
  LOCATION        start address for baseN decoding.
  SIZE            the size for baseN decoding (up to 1 MiB), which stops at the first NUL.

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-decode memory $rsp 0x20
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-decode value`

Decode baseN from specified values.

### Syntax

```text
usage: base-n-decode value [-h] [--hex] [-n] VALUE

positional arguments:
  VALUE           the string for baseN decoding, whose escapes (e.g., `\x41`) are decoded. Use --hex to keep `\`.

options:
  -h, --help      show this help message and exit
  --hex           interpret VALUE as hex. Invalid characters are ignored.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-decode value "\\x51\\x55\\x46\\x42"
base-n-decode value --hex "51 55 46 42"
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-encode`

The base command to encode baseN.

### Syntax

```text
usage: base-n-encode [-h] {memory,file,value} ...

options:
  -h, --help           show this help message and exit

command:
  {memory,file,value}
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-encode file`

Encode file to baseN.

### Syntax

```text
usage: base-n-encode file [-h] [-n] FILE [START_POS] [SIZE]

positional arguments:
  FILE            the filepath for baseN encoding.
  START_POS       the start position for baseN encoding.
  SIZE            the size for baseN encoding (up to 1 MiB).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-encode file /tmp/data.bin
base-n-encode file /tmp/data.bin 0x10 0x20
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-encode memory`

Encode memory values to baseN.

### Syntax

```text
usage: base-n-encode memory [-h] [-n] LOCATION SIZE

positional arguments:
  LOCATION        start address for baseN encoding.
  SIZE            the size for baseN encoding (up to 1 MiB).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-encode memory $rsp 0x20
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `base-n-encode value`

Encode specified values to baseN.

### Syntax

```text
usage: base-n-encode value [-h] [--hex] [-n] VALUE

positional arguments:
  VALUE           the string for baseN encoding, whose escapes (e.g., `\x41`) are decoded. Use --hex to keep `\`.

options:
  -h, --help      show this help message and exit
  --hex           interpret VALUE as hex. Invalid characters are ignored.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
base-n-encode value "\\x41\\x42\\x43\\x44"
base-n-encode value --hex "41 42 43 44"
```

### Notes

```text
For integer bases other than base1, each leading zero symbol represents one zero byte.
base1 loses the leading zero bytes (e.g., `0001` and `01` in hex have the same symbols).
base3, base4 and base8 use `123`, `1234` and `abcdefgh`, not the digits from 0.
```

## `crc`

The base command to calculate crc.

### Syntax

```text
usage: crc [-h] {memory,file,value} ...

options:
  -h, --help           show this help message and exit

command:
  {memory,file,value}
```

### Notes

```text
[32b/ 4B] means 32 bits (4 bytes).
The names in () are the aliases with the same parameters.
```

## `crc file`

Calculate crc from file.

### Syntax

```text
usage: crc file [-h] [-f REGEX] [-r] [-n] [-q] FILE [START_POS] [SIZE]

positional arguments:
  FILE                the filepath for crc calculation on the GDB host (or on the target by -r).
  START_POS           the start position for crc calculation.
  SIZE                the size for crc calculation.

options:
  -h, --help          show this help message and exit
  -f, --filter REGEX  filter by REGEX pattern. The case and separators (-, /) are ignored, and the aliases also match.
  -r, --remote        read FILE on the target (e.g., gdbserver, qemu-user and the container attached).
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
crc file /bin/ls -f ^crc32$
crc file /bin/ls 0x1000 0x20 -f crc32
crc file -r /etc/passwd
```

### Notes

```text
[32b/ 4B] means 32 bits (4 bytes).
The names in () are the aliases with the same parameters.
```

## `crc memory`

Calculate crc from memory values.

### Syntax

```text
usage: crc memory [-h] [-f REGEX] [-n] [-q] LOCATION SIZE

positional arguments:
  LOCATION            start address for crc calculation.
  SIZE                the size for crc calculation.

options:
  -h, --help          show this help message and exit
  -f, --filter REGEX  filter by REGEX pattern. The case and separators (-, /) are ignored, and the aliases also match.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
crc memory $rsp 0x20
```

### Notes

```text
[32b/ 4B] means 32 bits (4 bytes).
The names in () are the aliases with the same parameters.
```

## `crc value`

Calculate crc from specified values.

### Syntax

```text
usage: crc value [-h] [--hex] [-f REGEX] [-n] VALUE

positional arguments:
  VALUE               the string for crc calculation, whose escapes (e.g., `\x41`) are decoded. Use --hex to keep `\`.

options:
  -h, --help          show this help message and exit
  --hex               interpret VALUE as hex. Invalid characters are ignored.
  -f, --filter REGEX  filter by REGEX pattern. The case and separators (-, /) are ignored, and the aliases also match.
  -n, --no-pager      do not use the pager.
```

### Examples

```gdb
crc value "\\x41\\x42\\x43\\x44"
crc value --hex "41 42 43 44"
```

### Notes

```text
[32b/ 4B] means 32 bits (4 bytes).
The names in () are the aliases with the same parameters.
```

## `hash`

The base command to calculate hash.

### Syntax

```text
usage: hash [-h] {memory,file,value,list,test,known-collision} ...

options:
  -h, --help            show this help message and exit

command:
  {memory,file,value,list,test,known-collision}
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `hash file`

Calculate hash from file.

### Syntax

```text
usage: hash file [-h] [-f REGEX] [-l LENGTH_FILTER] [-s] [-r] [-n] [-q] FILE [START_POS] [SIZE]

positional arguments:
  FILE                  the filepath for hash calculation on the GDB host (or on the target by -r).
  START_POS             the start position for hash calculation.
  SIZE                  the size for hash calculation.

options:
  -h, --help            show this help message and exit
  -f, --filter REGEX    filter by REGEX pattern. The case and separators (-, /) are also ignored.
  -l, --length-filter LENGTH_FILTER
                        filter by hash byte length.
  -s, --smart           increase output smart level. (-s: hashlib only, -ss: MD5, SHA1 and SHA-256 only)
  -r, --remote          read FILE on the target (e.g., gdbserver, qemu-user and the container attached).
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
hash file /bin/ls
hash file /bin/ls 0x1000 0x100 -s
hash file -r /etc/passwd
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `hash known-collision`

Show known hash collision examples.

### Syntax

```text
usage: hash known-collision [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `hash list`

List hashes supported by GEF.

### Syntax

```text
usage: hash list [-h] [-f REGEX] [-l LENGTH_FILTER] [-s] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter REGEX    filter by REGEX pattern. The case and separators (-, /) are also ignored.
  -l, --length-filter LENGTH_FILTER
                        filter by hash byte length.
  -s, --smart           increase output smart level. (-s: hashlib only, -ss: MD5, SHA1 and SHA-256 only)
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
hash list -f sha3
hash list -l 32
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `hash memory`

Calculate hash from memory values.

### Syntax

```text
usage: hash memory [-h] [-f REGEX] [-l LENGTH_FILTER] [-s] [-n] [-q] LOCATION SIZE

positional arguments:
  LOCATION              start address for hash calculation.
  SIZE                  the size for hash calculation.

options:
  -h, --help            show this help message and exit
  -f, --filter REGEX    filter by REGEX pattern. The case and separators (-, /) are also ignored.
  -l, --length-filter LENGTH_FILTER
                        filter by hash byte length.
  -s, --smart           increase output smart level. (-s: hashlib only, -ss: MD5, SHA1 and SHA-256 only)
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
hash memory $rsp 0x20
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `hash test`

Calculate and check hash from constant inputs.

### Syntax

```text
usage: hash test [-h] [-f REGEX] [-l LENGTH_FILTER] [-s] [--extended | -t | -T] [--size SIZE] [--no-cffi] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter REGEX    filter by REGEX pattern. The case and separators (-, /) are also ignored.
  -l, --length-filter LENGTH_FILTER
                        filter by hash byte length.
  -s, --smart, --failed-only
                        show only the failures, the errors and the hashes without the expected value. ignored with -t and -T.
  --extended            also check the long inputs, repeated digests, split input, independent states, update after digest and interleaved updates. it may take a minute or more.
  -t, --time            measure the time taken to compute the hash using the data of --size bytes.
  -T, --time-with-sort  measure and sort the time taken to compute the hash using the data of --size bytes.
  --size SIZE           the data size of 'AAAA...' to measure the time taken to compute the hash with -t and -T (default: 0x1000, max: 0x40000000 = 1 GiB).
  --no-cffi             disable CFFI accelerated hash implementations during this test.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `hash value`

Calculate hash from specified values.

### Syntax

```text
usage: hash value [-h] [--hex] [-f REGEX] [-l LENGTH_FILTER] [-s] [-n] [-q] VALUE

positional arguments:
  VALUE                 the string for hash calculation, whose escapes (e.g., `\x41`) are decoded. Use --hex to keep `\`.

options:
  -h, --help            show this help message and exit
  --hex                 interpret VALUE as hex. Invalid characters are ignored.
  -f, --filter REGEX    filter by REGEX pattern. The case and separators (-, /) are also ignored.
  -l, --length-filter LENGTH_FILTER
                        filter by hash byte length.
  -s, --smart           increase output smart level. (-s: hashlib only, -ss: MD5, SHA1 and SHA-256 only)
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
hash value "\\x41\\x42\\x43\\x44"
hash value --hex "41 42 43 44"
```

### Notes

```text
[ 128b/ 16B] means 128 bits (16 bytes), and [  variable] means the length depends on the input.
The salt for BLAKE2s and BLAKE2b is blank.
The key for KMAC128 and KMAC256 is blank.
The key for SipHash is "\0" * 16.
The key for HalfSipHash is "\0" * 8.
The key for HighwayHash is "\0" * 32.
The block size of ParallelHash is 8 bytes, and the window of BuzHash is 64 bytes.
The following are shown as little-endian bytes (each integer of the reference code is in the reverse order).
  Beamsplitter, Bebb4185, BuzHash, FastHash, GxHash, HalfSipHash, HighwayHash, MetroHash, Murmur,
  SipHash, SpookyHash and SuperFastHash
CityHash-128 is shown from the lower 64 bits, and FarmHash-128 is shown from the upper 64 bits.
The entropy for HalfTimeHash is of std::mt19937_64 with the default seed.
CityHash is v1.1, GxHash is 3.x, SpookyHash is V2, WYHash-64 is final version 3, and Bebb4185 is of the 512-bit state.
(fp) means Fingerprint32/64/128 of FarmHash.
Blender-384 and SHAvite3 follow the reference code, where it differs from the specification.
Blender-384Spec and SpectralHash-160/192 follow the specification, where the reference code differs from it.
MD6-*Spec is the output of the NIST SHA-3 API.
Vortex uses 10 rounds and the integer multiplication (the default of the reference code).
To calculate FSB hash, install `gmpy2` into the Python environment used by GEF.
```

## `is-mem-zero`

Check if all the memory in the specified range is 0x00 or 0xff.

### Syntax

```text
usage: is-mem-zero [-h] [--phys] ADDRESS SIZE

positional arguments:
  ADDRESS     target address for checking.
  SIZE        the size for checking.

options:
  -h, --help  show this help message and exit
  --phys      treat ADDRESS as a physical address (qemu-system, vmware and kgdb only).
```

### Examples

```gdb
is-mem-zero $rsp 0x100
```

## `morse-decode`

The base command to decode Morse code.

### Syntax

```text
usage: morse-decode [-h] {memory,value} ...

options:
  -h, --help      show this help message and exit

command:
  {memory,value}
```

### Notes

```text
Uses one space between letters and three spaces between words.
A slash (e.g., `.- / -...`) also separates words, and line breaks are kept.
```

## `morse-decode memory`

Decode Morse code from memory values.

### Syntax

```text
usage: morse-decode memory [-h] LOCATION SIZE

positional arguments:
  LOCATION    start address for Morse code decoding.
  SIZE        the size for Morse code decoding (up to 16 MiB), which stops at the first NUL.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
morse-decode memory $rsp 0x20
```

### Notes

```text
Uses one space between letters and three spaces between words.
A slash (e.g., `.- / -...`) also separates words, and line breaks are kept.
```

## `morse-decode value`

Decode Morse code from specified values.

### Syntax

```text
usage: morse-decode value [-h] VALUE

positional arguments:
  VALUE       the string for Morse code decoding.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
morse-decode value -- ".- -... -.-. -.."
```

### Notes

```text
Uses one space between letters and three spaces between words.
A slash (e.g., `.- / -...`) also separates words, and line breaks are kept.
```

## `morse-encode`

The base command to encode Morse code.

### Syntax

```text
usage: morse-encode [-h] {memory,value} ...

options:
  -h, --help      show this help message and exit

command:
  {memory,value}
```

### Notes

```text
Uses one space between letters and three spaces between words, and keeps line breaks.
A byte without a code (e.g., `!` or non-ASCII) is kept as is, and morse-decode shows it in brackets.
A tab is also kept, but morse-decode takes it as a space between letters.
```

## `morse-encode memory`

Encode memory values to Morse code.

### Syntax

```text
usage: morse-encode memory [-h] LOCATION SIZE

positional arguments:
  LOCATION    start address for Morse code encoding.
  SIZE        the size for Morse code encoding (up to 1 MiB), which stops at the first NUL.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
morse-encode memory $rsp 0x20
```

### Notes

```text
Uses one space between letters and three spaces between words, and keeps line breaks.
A byte without a code (e.g., `!` or non-ASCII) is kept as is, and morse-decode shows it in brackets.
A tab is also kept, but morse-decode takes it as a space between letters.
```

## `morse-encode value`

Encode specified values to Morse code.

### Syntax

```text
usage: morse-encode value [-h] VALUE

positional arguments:
  VALUE       the string for Morse code encoding.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
morse-encode value AAAA
```

### Notes

```text
Uses one space between letters and three spaces between words, and keeps line breaks.
A byte without a code (e.g., `!` or non-ASCII) is kept as is, and morse-decode shows it in brackets.
A tab is also kept, but morse-decode takes it as a space between letters.
```

## `seq-length`

Detect the length of the same values repeated from the address.

### Syntax

```text
usage: seq-length [-h] [--phys] ADDRESS [UNIT]

positional arguments:
  ADDRESS     target address for checking.
  UNIT        the size for a target value (default: 1).

options:
  -h, --help  show this help message and exit
  --phys      treat ADDRESS as a physical address (qemu-system, vmware and kgdb only).
```

### Examples

```gdb
seq-length $rsp
seq-length $rsp 8
```

## `strlen`

Detect the length of the string.

### Syntax

```text
usage: strlen [-h] [--phys] [--unit UNIT] ADDRESS

positional arguments:
  ADDRESS      target address for checking.

options:
  -h, --help   show this help message and exit
  --phys       treat ADDRESS as a physical address (qemu-system, vmware and kgdb only).
  --unit UNIT  the size of a character (default: 1).
```

### Examples

```gdb
strlen $rdi
strlen --unit 4 $rdi  # wchar_t on Linux
strlen --unit 2 $rcx  # UTF-16 on Windows
```

## `xor`

Apply XOR to memory or a file.

### Syntax

```text
usage: xor [-h] {memory,file} ...

options:
  -h, --help     show this help message and exit

command:
  {memory,file}
```

## `xor file`

Display or save the result of applying XOR to a file with a repeating key.

### Syntax

```text
usage: xor file [-h] [-o OUTPUT] [-n] FILE KEY [START_POS] [SIZE]

positional arguments:
  FILE                 the file to XOR.
  KEY                  the XOR key as hexadecimal bytes.
  START_POS            the start position to XOR. (default: 0)
  SIZE                 the size to XOR (up to 16 MiB for display). (default: until EOF, or up to 0x10000 for display)

options:
  -h, --help           show this help message and exit
  -o, --output OUTPUT  save the result to a new file.
  -n, --no-pager       do not use the pager.
```

### Examples

```gdb
xor file /tmp/data.bin 41414141
xor file /tmp/data.bin 41414141 0x100 0x40
xor file /tmp/data.bin 41414141 -o /tmp/xored.bin
```

## `xor memory`

Display or patch a block of memory by applying XOR with a repeating key.

### Syntax

```text
usage: xor memory [-h] [--patch] [-n] LOCATION SIZE KEY

positional arguments:
  LOCATION        the address of data to XOR.
  SIZE            the size of data to XOR (up to 16 MiB).
  KEY             the XOR key as hexadecimal bytes.

options:
  -h, --help      show this help message and exit
  --patch         write the result to memory and record it in patch history.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
xor memory $sp 16 41414141
xor memory $sp 16 41414141 --patch
```

# 03-f. Memory - Dump/Load

## `load-file`

Load the file into memory.

### Syntax

```text
usage: load-file [-h] LOCATION FILE_PATH [FILE_OFFSET] [LOAD_SIZE]

positional arguments:
  LOCATION     the memory address to load into.
  FILE_PATH    the filepath to load on the GDB host.
  FILE_OFFSET  the offset of the file to load. (default: 0)
  LOAD_SIZE    the size of the data to load. (default: up to the end of the file)

options:
  -h, --help   show this help message and exit
```

### Examples

```gdb
load-file $sp /tmp/payload.bin
load-file 0x404000 /tmp/payload.bin 0x100 0x20  # load 0x20 bytes from the offset 0x100 of the file
```

### Notes

```text
+-memory------+
|             |             +-file_start--+
|             |             | ^           |
|             |             | |           |
|             |             | v           |
| LOCATION <----------------- FILE_OFFSET |
| ...         | ^           | ...         |
|             | | LOAD_SIZE |             |
| ...         | v           | ...         |
| end <---------------------- end         |
|             |             |             |
|             |             |             |
|             |             +-file_end----+
|             |
+-------------+
If there is not enough space, the load will fail halfway.
```

## `load-file-mmap`

Load the file into memory that is allocated by `mmap`.

### Syntax

```text
usage: load-file-mmap [-h] [-p PERMISSION] LOCATION FILE_PATH [FILE_OFFSET] [LOAD_SIZE]

positional arguments:
  LOCATION              the memory address to load into.
  FILE_PATH             the filepath to load on the GDB host.
  FILE_OFFSET           the offset of the file to load. (default: 0)
  LOAD_SIZE             the size of the data to load. (default: up to the end of the file)

options:
  -h, --help            show this help message and exit
  -p, --permission PERMISSION
                        the permission to allocate. `_` is interpreted as `-`. (default: rwx)
```

### Examples

```gdb
load-file-mmap 0x10000 /tmp/shellcode.bin
load-file-mmap -p r-x 0x10000 /tmp/shellcode.bin
load-file-mmap -p __x 0x10000 /tmp/shellcode.bin  # a leading '-' must be '_'
```

### Notes

```text
+-mmap_start--+
|             |             +-file_start--+
|             |             | ^           |
|             |             | |           |
|             |             | v           |
| LOCATION <----------------- FILE_OFFSET |
| ...         | ^           | ...         |
|             | | LOAD_SIZE |             |
| ...         | v           | ...         |
| end <---------------------- end         |
|             |             |             |
|             |             |             |
|             |             +-file_end----+
|             |
+-mmap_end----+
```

## `smart-memory-dump`

Dump the memory of the entire process smartly.

### Syntax

```text
usage: smart-memory-dump [-h] [-p PREFIX] [-s SUFFIX] [-f FILTER] [-e EXCLUDE] [-o DIR] [-c] [-m MAX_REGION_SIZE]

options:
  -h, --help            show this help message and exit
  -p, --prefix PREFIX   use this name for the dump destination file prefix. (default: '')
  -s, --suffix SUFFIX   use this name for the dump destination file suffix. (default: '')
  -f, --filter FILTER   REGEXP include filter of the file name.
  -e, --exclude EXCLUDE
                        REGEXP exclude filter of the file name.
  -o, --output-dir DIR  the directory to make the dump directory in. (default: /tmp/gef)
  -c, --commit          actually perform the dump.
  -m, --max-region-size MAX_REGION_SIZE
                        maximum size of dump region. (default: 0x10000000; 0: infinity)
```

### Notes

```text
The file name is `PREFIX_START-END_PERM_NAME_SUFFIX.raw`, where NAME is the basename of the mapped file
(e.g., `0000555555554000-0000555555555000_r--_a.out.raw`). -f and -e match it.
Under qemu-system and VMware, the kernel mappings of the page tables are dumped instead, without NAME.
Unreadable pages and the I/O regions of QEMU (e.g., UART) in a mapping are filled with zeros without reading them,
but a mapping that is wholly unreadable or I/O is skipped without the file.
```

# 03-g. Memory - Investigation

## `binwalk-memory`

Scan memory with binwalk.

### Syntax

```text
usage: binwalk-memory [-h] [-f FILTER] [-e EXCLUDE] [-m MAXSIZE] [-c]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   REGEXP include filter.
  -e, --exclude EXCLUDE
                        REGEXP exclude filter.
  -m, --maxsize MAXSIZE
                        maximum size of a section to be scanned. (default: 0x10000000 = 256 MiB; 0: infinity)
  -c, --commit          actually perform binwalk.
```

## `filetype-memory`

Scan memory with file and magika.

### Syntax

```text
usage: filetype-memory [-h] ADDRESS [END_ADDRESS]

positional arguments:
  ADDRESS      target address.
  END_ADDRESS  target end address, up to 16 MiB from ADDRESS. (default: the end of section of ADDRESS, up to 16 MiB)

options:
  -h, --help   show this help message and exit
```

## `freq-analysis`

Visualize the frequency of occurrence of each byte.

### Syntax

```text
usage: freq-analysis [-h] [-e EXCLUDE] [-a] [-t TOPN] [-n] LOCATION [SIZE]

positional arguments:
  LOCATION              start address to analyze.
  SIZE                  the size to analyze; if omitted, calculated from the end of the area.

options:
  -h, --help            show this help message and exit
  -e, --exclude EXCLUDE
                        exclude character in hex.
  -a, --ascii-gradation
                        use ASCII characters for the heatmap.
  -t, --topn TOPN       show the top N frequent bytes. (default: 16)
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
freq-analysis $rax 0x1000               # range: $rax ~ $rax + 0x1000
freq-analysis $rax                      # range: $rax ~ end of the region to which $rax belongs
freq-analysis $rax 0x1000 -a            # use ascii compatible result
freq-analysis $rax 0x1000 -e 00 -e 01   # exclude some characters
```

## `lsix`

Show images from memory or files in the terminal using imagemagick.

### Syntax

```text
usage: lsix [-h] {memory,file} ...

options:
  -h, --help     show this help message and exit

command:
  {memory,file}
```

## `lsix file`

Show an image file in the terminal using imagemagick.

### Syntax

```text
usage: lsix file [-h] [-b] FILE

positional arguments:
  FILE                  the image file path.

options:
  -h, --help            show this help message and exit
  -b, --decode-barcode  decode barcode if found.
```

## `lsix memory`

Show an image from memory in the terminal using imagemagick.

### Syntax

```text
usage: lsix memory [-h] [-b] LOCATION [SIZE]

positional arguments:
  LOCATION              start address of the image.
  SIZE                  the size of the image (up to 16 MiB). It can be omitted for BMP, JPG and PNG.

options:
  -h, --help            show this help message and exit
  -b, --decode-barcode  decode barcode if found.
```

## `peek-pageflags`

Read the local host's page flags of a page frame (needs root).

- Alias: `ppfl`

### Syntax

```text
usage: peek-pageflags [-h] [-n] PFN

positional arguments:
  PFN             pfn of which to read flags.

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
peek-pageflags 0x6b2ae3
```

### Notes

```text
PFNs always refer to the local host, including during remote debugging.
Reads /proc/kpagecount and /proc/kpageflags on the machine running GDB.
The mapping count can be an average for pages in a large allocation, depending on the kernel configuration.
Bit 23 is BALLOON before Linux 5.1 and OFFLINE since Linux 5.1.
Bit 34 is MAPPEDTODISK before Linux 6.12 and OWNER_2 since Linux 6.12.
```

## `peek-pageframe`

Read page frame data from a single address or an address range.

- Alias: `ppf`

### Syntax

```text
usage: peek-pageframe [-h] [-f FROM_ADDR] [-t TO_ADDR] [-i] [-n] [ADDRESS]

positional arguments:
  ADDRESS               address for which the pfn is read.

options:
  -h, --help            show this help message and exit
  -f, --from-addr FROM_ADDR
                        start of range.
  -t, --to-addr TO_ADDR
                        end of range (exclusive).
  -i, --ignore-non-present
                        ignore non-present pages in the output.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
peek-pageframe 0x555555555060                       # read pagemap of single address
peek-pageframe -f 0x7ffffffdd000 -t 0x7ffffffff000  # read pagemap of an address range
peek-pageframe -i -f 0 -t 0x800000000000            # read present pages of the mapped parts
```

### Notes

```text
Reads the local host's /proc/PID/pagemap; qemu-user is not supported.
Range flags: P=present, S=swapped, F=file/shared-anon, D=soft-dirty, E=exclusive, U=uffd-wp, G=guard-region.
Unknown or unavailable flags are shown as '?' (or 'unknown' for a single address).
Without CAP_SYS_ADMIN, a swapped page with uffd-wp cannot be told from an unpopulated one (Linux 5.19+).
On Linux 3.11-4.1, bits 55-60 are decoded only when the entry identifies the format.
```

## `stack-recover`

Heuristically recover the call chain from the stack when `bt` is unusable.

### Syntax

```text
usage: stack-recover [-h] [-l LENGTH] [-v] [-n] [ADDRESS]

positional arguments:
  ADDRESS              the stack address to start scanning from. (default: current_arch.sp, plus the bias on SPARC64)

options:
  -h, --help           show this help message and exit
  -l, --length LENGTH  the number of bytes to scan, up to 16 MiB. (default: up to the end of the stack)
  -v, --verbose        also show the code pointers that are not adopted.
  -n, --no-pager       do not use the pager.
```

### Examples

```gdb
stack-recover                         # scan from $sp to the end of the stack
stack-recover 0x7fffffffe000 -l 0x800 # scan 0x800 bytes from the specified address
stack-recover -v                      # also show rejected candidates
```

### Notes

```text
The link register and each code pointer on the stack are candidates only if the instruction
before it is a call. Among them, the most consistent chain is selected by scoring:
  - the direct call target matches the function of the callee frame, or jumps to it as a tail call (strong).
  - the direct call target is the nearest one before the callee, and no symbol tells their functions (near).
  - the call target is unknown (indirect call, PLT, thunk) (weak).
  - the direct call target differs, i.e., some frames may be missing (penalty).
  - a saved frame pointer links to the frame (bonus; x86, ARM, RISC-V, LoongArch, m68k, Nios II, ARC).
  - the frame is inside the callee frame (or an older one) according to its frame pointer (penalty),
    or is not at the end of the callee frame (or inside an older one) according to its size (stronger penalty).
  - the same function appears again across an unconfirmed link (penalty; stale sub-chain).
If the frame pointer or the frame size tells where the caller of a frame is, and a candidate is there, no other is
taken as its caller. The frame size is supported on x86, ARM, RISC-V, LoongArch, m68k, MIPS, Alpha, OR1K,
MicroBlaze, Nios II, ARC, PPC, SH4, s390x, HPPA, C-SKY, and SPARC and Xtensa (by the register windows).
The chain ends at the entry point of the program, and at the bottom of the stack of a thread, a goroutine (Go) or
a coroutine (makecontext).
The frame of a signal handler leads to the context interrupted by the signal (except SPARC64).
In the kernel (x86_64 and ARM64), the entry code of an exception or an interrupt leads to the function interrupted
there, and the stack of the CPU for the interrupts leads to the previous one.
To scan the stack of another task, specify its saved sp, since the frames near ADDRESS are taken as the newest.
confidence=high:   the call target matches the callee, or a frame pointer links to it.
confidence=medium: the call target is near or unknown, or the caller is confirmed by the next frame.
confidence=low:    only the preceding call instruction supports it.
On SPARC, frames still held in the register windows are not found.
```

## `vdump`

Visualize memory data like an image.

### Syntax

```text
usage: vdump [-h] [-d] [-w WIDTH] [-c {r,g,b}] [-n] [-A] [-Ab AUTO_INCREMENT_BEGIN_WIDTH] [-Ae AUTO_INCREMENT_END_WIDTH] [-As AUTO_INCREMENT_STEP_WIDTH] LOCATION [SIZE]

positional arguments:
  LOCATION              start address to dump.
  SIZE                  the size to dump (up to 16 MiB); if omitted, calculated from the end of the area.

options:
  -h, --help            show this help message and exit
  -d, --disable-autoscale
                        disable autoscaling to fit the terminal.
  -w, --width WIDTH     the number of wrap bytes. (default: sqrt(len(content)))
  -c, --color {r,g,b}   convert the grayscale tone to either r,g,b.
  -n, --negate          negate the grayscale tone.
  -A, --auto-width-increment
                        repeat the display while shifting the interpretation of the width.
  -Ab, --auto-increment-begin-width AUTO_INCREMENT_BEGIN_WIDTH
                        auto increment begin width (implies -A). (default: 16)
  -Ae, --auto-increment-end-width AUTO_INCREMENT_END_WIDTH
                        auto increment end width (implies -A). (default: max(begin_width, min(len(data) // begin_width, 512)))
  -As, --auto-increment-step-width AUTO_INCREMENT_STEP_WIDTH
                        auto increment step width (implies -A). (default: 2)
```

### Examples

```gdb
vdump $rsp 0x1000                                 # width =~ sqrt(len(content))
vdump -w 0x100 $rsp 0x1000                        # use fixed width
vdump -c r $rsp 0x1000                            # change color: gray -> red
vdump -c r -n $rsp 0x1000                         # change color: gray -> red and negate
vdump -A $rsp 0x1000                              # bruteforce the width
vdump -A -Ab 0x100 -Ae 0x200 -As 0x10 $rsp 0x1000 # bruteforce the width (w=0x100; w<=0x200; w+=0x10)
```

### Notes

```text
A terminal that supports sixel is needed to show the image.
```

# 04-a. Register - View

## `avx`

Display AVX registers.

- Alias: `ymm`

### Syntax

```text
usage: avx [-h] [-f] [-d]

options:
  -h, --help    show this help message and exit
  -f, --float   also display the elements as float.
  -d, --double  also display the elements as double.
```

## `avx512`

Display AVX512 registers.

- Alias: `zmm`

### Syntax

```text
usage: avx512 [-h] [-f] [-d]

options:
  -h, --help    show this help message and exit
  -f, --float   also display the elements as float.
  -d, --double  also display the elements as double.
```

## `cpuid`

Get cpuid result.

### Syntax

```text
usage: cpuid [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
cpuid
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system.
```

## `fpu`

Display fpu registers (x86: x87 FPU, ARM/ARM64: VFP/NEON, others: float registers of gdb).

### Syntax

```text
usage: fpu [-h] [-v | --vector]

options:
  -h, --help     show this help message and exit
  -v, --verbose  also display bit information of fpu control registers.
  --vector       display the vector registers instead (e.g., VSX of PPC, SVE of ARM64, V of RISC-V).
```

## `mmx`

Display MMX registers.

### Syntax

```text
usage: mmx [-h]

options:
  -h, --help  show this help message and exit
```

## `pac-keys`

Pretty-print PAC keys from qemu registers (ARM64 only).

### Syntax

```text
usage: pac-keys [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
The keys of the current user task are in current->thread.keys_user.
In the Linux kernel with in-kernel PAC (e.g., CONFIG_ARM64_PTR_AUTH_KERNEL=y), APIAKEY is the key of the kernel, and
the other keys are of the user task whose keys were installed last on the CPU, which may not be the current one.
```

## `sse`

Display SSE registers.

- Alias: `xmm`

### Syntax

```text
usage: sse [-h] [-v] [-f] [-d]

options:
  -h, --help     show this help message and exit
  -v, --verbose  also display bit information of the mxcsr register.
  -f, --float    also display the elements as float.
  -d, --double   also display the elements as double.
```

## `sysreg`

Pretty-print system registers (not general purpose) from `info registers`.

### Syntax

```text
usage: sysreg [-h] [--exact] [FILTER ...]

positional arguments:
  FILTER      filter string.

options:
  -h, --help  show this help message and exit
  --exact     use exact match.
```

# 04-b. Register - Modify

## `edit-flags`

Edit flags in a human friendly way.

### Syntax

```text
usage: edit-flags [-h] [-v] [FLAGNAME(+|-|~) ...]

positional arguments:
  FLAGNAME(+|-|~)  the flag name to edit.

options:
  -h, --help       show this help message and exit
  -v, --verbose    show the bit information of the flag register.
```

### Examples

```gdb
edit-flags             # show the flag register
edit-flags zero+       # set ZERO flag
edit-flags direction-  # unset DIRECTION flag
edit-flags sign~       # toggle SIGN flag
edit-flags z+ c-       # a unique prefix of the flag name is also accepted
edit-flags -v          # verbose output
```

### Notes

```text
Place -v before or after all flag names; it cannot appear between flag names.
```

## `mmxset`

Set the value of an MMX register.

### Syntax

```text
usage: mmxset [-h] REG=VALUE

positional arguments:
  REG=VALUE   MMX register and value to set.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
mmxset $mm0=0x1122334455667788
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system.
```

## `xmmset`

Set the value of an XMM, YMM, ZMM or k (AVX-512 opmask) register.

### Syntax

```text
usage: xmmset [-h] REG=VALUE

positional arguments:
  REG=VALUE   XMM/YMM/ZMM/K register and value to set.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
xmmset $ymm0=0x11223344556677889900aabbccddeeff9876543210
xmmset $k1=0xff
```

# 05-a. Heap - Glibc

## `heap`

The base command to get information about the Glibc heap structure.

### Syntax

```text
usage: heap [-h] {arena,arenas,bins,bins-simple,chunk,chunks,top,try-free,try-malloc,try-realloc,try-calloc,tcache-index-helper,find-fake-fast,extract-heap-addr,calc-protected-fd,visual-heap,dump-image,tracer,parse,snapshot,snapshot-compare,timeline} ...

options:
  -h, --help            show this help message and exit

command:
  {arena,arenas,bins,bins-simple,chunk,chunks,top,try-free,try-malloc,try-realloc,try-calloc,tcache-index-helper,find-fake-fast,extract-heap-addr,calc-protected-fd,visual-heap,dump-image,tracer,parse,snapshot,snapshot-compare,timeline}
```

### Notes

```text
Supports up to glibc 2.44.
- 2.24+: MALLOC_ALIGNMENT changes for ppc32/mipsn32/riscv32 affect NFASTBINS and bin-size tables.
- 2.26: tcache is introduced.
- 2.26+: MALLOC_ALIGNMENT changes for x86_32 affect NFASTBINS and bin-size tables.
- 2.30: tcache_perthread_struct.counts element size changes 1->2 bytes.
- 2.32: Safe-Linking (pointer mangling) for tcache/fastbins fd is supported.
- 2.42: TCACHE_MAX_BINS 64->76 (+12 large bins, arch-dependent size ranges).
- 2.42: tcache_perthread_struct.counts changes to num_slots.
- 2.43: fastbins are removed.
- 2.43: TCACHE_FILL_COUNT 7->16.
The glibc version of the host is assumed for a static binary. If it differs, specify the right one with
`gef config libc.assume_version (2,39)`.

Under qemu-user, multi-threaded mips/mipsn32/mips64/m68k targets may produce unreliable TLS/heap results
because ExecAsm/ExecSyscall can fail after thread switches.
```

## `heap arena`

Display information on a heap arena.

- Alias: `arena`

### Syntax

```text
usage: heap arena [-h] [-a ARENA_ADDR] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -n, --no-pager        do not use the pager.
```

## `heap arenas`

List heap arenas.

- Alias: `arenas`

### Syntax

```text
usage: heap arenas [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `heap bins`

Display information about the bins of an arena.

- Alias: `bins`

### Syntax

```text
usage: heap bins [-h] [-a ARENA_ADDR | --all] [-v] [-n] {tcache,fast,unsorted,small,large} ...

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.

command:
  {tcache,fast,unsorted,small,large}
```

### Examples

```gdb
heap bins
heap bins -a 0x7ffff0000020 -v
heap bins -a 1 -v
```

## `heap bins fast`

Display information about the fastbinsY of an arena.

- Alias: `fastbins`

### Syntax

```text
usage: heap bins fast [-h] [-a ARENA_ADDR | --all] [-i INDEX_FILTER] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -i, --index-filter INDEX_FILTER
                        filter by fastbins index 0 to NFASTBINS - 1 (`i` means `fastbinsY[i]`).
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.
```

## `heap bins large`

Display information about the Large Bins of an arena.

- Alias: `largebins`

### Syntax

```text
usage: heap bins large [-h] [-a ARENA_ADDR | --all] [-i INDEX_FILTER] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -i, --index-filter INDEX_FILTER
                        filter by largebins index 63-125 (`i` means `bins[i*2 : (i+1)*2]`, glibc's bin_index - 1).
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.
```

## `heap bins small`

Display information about the Small Bins of an arena.

- Alias: `smallbins`

### Syntax

```text
usage: heap bins small [-h] [-a ARENA_ADDR | --all] [-i INDEX_FILTER] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -i, --index-filter INDEX_FILTER
                        filter by smallbins index 1-62 (`i` means `bins[i*2 : (i+1)*2]`, glibc's bin_index - 1).
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.
```

## `heap bins tcache`

Display information about the Tcache of an arena.

- Alias: `tcachebins`

### Syntax

```text
usage: heap bins tcache [-h] [-a ARENA_ADDR | --all] [-i INDEX_FILTER] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -i, --index-filter INDEX_FILTER
                        filter by tcache index 0 to TCACHE_MAX_BINS - 1 (`i` means `entries[i]`).
  -v, --verbose         display empty bins.
  --all                 dump the tcaches of all threads.
  -n, --no-pager        do not use the pager.
```

## `heap bins unsorted`

Display information about the Unsorted Bins of an arena.

- Alias: `unsortedbin`

### Syntax

```text
usage: heap bins unsorted [-h] [-a ARENA_ADDR | --all] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.
```

## `heap bins-simple`

Simply display information on the bins of an arena.

- Alias: `bs`, `heapinfo`

### Syntax

```text
usage: heap bins-simple [-h] [-a ARENA_ADDR | --all] [-s] [-v] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -s, --skip-size       skip size information.
  -v, --verbose         display empty bins.
  --all                 dump all arenas.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
heap bins-simple
heap bins-simple -a 0x7ffff0000020 -v
heap bins-simple -a 1 -v
```

### Notes

```text
The meaning of the tcache expression:
  e.g.: 0x70 [5] (7/7): 0x55555557e480
    0x70: size; [5]: tcache index;
    (7/7): tcache_perthread_struct.counts[i] / mp_.tcache_count (2.42+: mp_.tcache_count - num_slots[i])

The addresses in tcache are the user addresses (as tcache_entry points to), and the others are the chunk bases.
```

## `heap calc-protected-fd`

Calculate a valid value as protected `fd` pointer of a singly linked list (glibc 2.32~).

### Syntax

```text
usage: heap calc-protected-fd [-h] [-b] FD LOCATION

positional arguments:
  FD             the pointer to protect (the next tcache entry, or the base of the next fastbin chunk).
  LOCATION       the address to interpret as a chunk.

options:
  -h, --help     show this help message and exit
  -b, --as-base  use LOCATION as chunk base address (chunk_address = LOCATION + ptrsize * 2).
```

### Examples

```gdb
heap calc-protected-fd 0 0x5555555594e0
heap calc-protected-fd 0 0x5555555594e0 -b
```

## `heap chunk`

Display information on a heap chunk.

- Alias: `chunk`

### Syntax

```text
usage: heap chunk [-h] [-a ARENA_ADDR] [-b] LOCATION

positional arguments:
  LOCATION              the address to interpret as a chunk.

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: the arena of LOCATION or main_arena)
  -b, --as-base         use LOCATION as chunk base address (chunk_address = LOCATION + ptrsize * 2).
```

## `heap chunks`

Display information on all heap chunks.

- Alias: `chunks`

### Syntax

```text
usage: heap chunks [-h] [-a ARENA_ADDR] [-b NB_BYTE] [-o PEEK_OFFSET] [-n] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: arena.heap_base)

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: the arena of LOCATION or main_arena)
  -b, --nb-byte NB_BYTE
                        temporarily override `heap_chunks.peek_nb_byte`.
  -o, --peek-offset PEEK_OFFSET
                        temporarily override `heap_chunks.peek_offset`.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
heap chunks
heap chunks -a 0x7ffff0000020
heap chunks -a 1
```

### Notes

```text
About the annotations:
  - "tcache[idx=7,sz=0x90][1/2]"
    - idx: zero-based index.
    - sz : the size of the chunk including metadata.
    - 1/ : a position in the free-list.
    -  /2: parsed free-list length including corrupted chunks.
           NOT the value of tcache_perthread_struct.counts[idx] (2.42+: num_slots[idx]), be careful!
  - "largebins[idx=98,sz=0x1000-0x1200][8/8]"
    - idx: zero-based index, where the i-th idx means `bins[i*2 : (i+1)*2]`.
    - sz : the size range of the chunk including metadata.
    - 8/ : a position in the free-list. largebins are sorted in descending order of size,
           and malloc takes the smallest chunk that fits (the second one if there are several of the size).
    -  /8: parsed free-list length including corrupted chunks.
```

## `heap dump-image`

Visualize chunks on a heap as a composition image.

- Alias: `dump-image`

### Syntax

```text
usage: heap dump-image [-h] [-a ARENA_ADDR] [-c MAX_COUNT] [-t] [-s] [-S SCALE] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: arena.heap_base)

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -c MAX_COUNT          maximum number of chunks to parse; use when the number of chunks is very large.
  -t, --include-top     include the top chunk.
  -s, --save-as-png     save as png.
  -S, --scale SCALE     magnification to enlarge or reduce the image.
```

### Examples

```gdb
heap dump-image
heap dump-image -a 1 -t
heap dump-image -s -S 2
```

### Notes

```text
In-use chunks are displayed alternately in dark gray and light gray.
Freed chunks are displayed alternately in muted red and muted yellow.
In both cases, the color is determined by whether the chunk's position from the beginning
is odd-numbered or even-numbered.
The top chunk (-t) is displayed in muted blue.
Corrupted chunks are displayed in red.

Small chunks may disappear; narrow the range by LOCATION and -c.
A terminal that supports sixel is needed to show the image; otherwise, use --save-as-png.
```

## `heap extract-heap-addr`

Extract heap address from protected `fd` pointer of a singly linked list (glibc 2.32~).

### Syntax

```text
usage: heap extract-heap-addr [-h] (--source | VALUE)

positional arguments:
  VALUE       the value to extract.

options:
  -h, --help  show this help message and exit
  --source    show the source instead of the extracted value.
```

### Examples

```gdb
heap extract-heap-addr 0x000055500000C7F9
```

### Notes

```text
The protected fd is `(pos >> 12) ^ ptr`, where pos is the address of the fd itself.
VALUE is decoded on the assumption that pos and ptr are in the same 16 MiB-aligned area.
Otherwise, the result is wrong even if it is mapped (e.g., a link across a 16 MiB boundary or between two heaps).
If pos is known, `heap calc-protected-fd VALUE POS` gives ptr exactly.
The last chunk of a list has `pos >> 12`, so `VALUE << 12` is its page. Both are shown without a process.
```

## `heap find-fake-fast`

Find candidate fake fast chunks from RW memory.

### Syntax

```text
usage: heap find-fake-fast [-h] [--include-heap] [--aligned] [--region-size-threshold REGION_SIZE_THRESHOLD] [-n] SIZE

positional arguments:
  SIZE                  search target size.

options:
  -h, --help            show this help message and exit
  --include-heap        the heaps of the arenas are also included in the search target.
  --aligned             search only aligned chunks.
  --region-size-threshold REGION_SIZE_THRESHOLD
                        threshold for region size to skip search. (default: 0x2000000)
  -n, --no-pager        do not use the pager.
```

### Notes

```text
It is not possible to find candidates that straddle adjacent memory regions.
[Misaligned] and [Incorrect arena] mark the candidates that malloc rejects in the selected thread.
```

## `heap parse`

Display information on all heap chunks in Pwngdb style.

- Alias: `parseheap`

### Syntax

```text
usage: heap parse [-h] [-a ARENA_ADDR] [-n]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
heap parse
heap parse -a 0x7ffff0000020
heap parse -a 1
```

### Notes

```text
About the annotations:
  - "tcache[idx=7,sz=0x90][1/2]"
    - idx: zero-based index.
    - sz : the size of the chunk including metadata.
    - 1/ : a position in the free-list.
    -  /2: parsed free-list length including corrupted chunks.
           NOT the value of tcache_perthread_struct.counts[idx] (2.42+: num_slots[idx]), be careful!
  - "largebins[idx=98,sz=0x1000-0x1200][8/8]"
    - idx: zero-based index, where the i-th idx means `bins[i*2 : (i+1)*2]`.
    - sz : the size range of the chunk including metadata.
    - 8/ : a position in the free-list. largebins are sorted in descending order of size,
           and malloc takes the smallest chunk that fits (the second one if there are several of the size).
    -  /8: parsed free-list length including corrupted chunks.
```

## `heap snapshot`

Take a snapshot of the heap.

### Syntax

```text
usage: heap snapshot [-h] [-a ARENA_ADDR] [--all]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  --all                 dump all arenas.
```

### Examples

```gdb
heap snapshot
heap snapshot -a 1
heap snapshot --all
```

### Notes

```text
The snapshot is saved in /tmp/gef as heap-ss-arenaN-HHMMSS-*.raw and .json,
where N is the number of the arena (as -a takes). It can be compared by `heap snapshot-compare`.
A thread arena with several heaps is saved as a snapshot for each heap.
A heap over 64 MiB is not saved, since it is too large to compare.
```

## `heap snapshot-compare`

Compare current heap with a previously saved heap-snapshot.

### Syntax

```text
usage: heap snapshot-compare [-h] [-a ARENA_ADDR] [-e] [-f] [-n] [-q] [FILE_PATH] [FILE_PATH2]

positional arguments:
  FILE_PATH             the filepath to compare (default: last dumped file of the arena).
  FILE_PATH2            the filepath to compare.

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -e, --extra           display extra chunk info.
  -f, --full            display after `top` chunk.
  -n, --no-pager        do not use the pager.
  -q, --quiet           disable the progress bar.
```

### Examples

```gdb
heap snapshot-compare                                        # compare the current memory and the last snapshot
heap snapshot-compare -a 1                                   # the same for the arena 1
heap snapshot-compare /path/to/snapshot1                     # compare the current memory and file1
heap snapshot-compare /path/to/snapshot1 /path/to/snapshot2  # compare file1 and file2
```

### Notes

```text
Please specify the file obtained by the `heap snapshot` command.
Usually, it is saved in /tmp/gef/heap-ss-arenaN-...
A file name without a directory is looked up there, so use ./NAME for the current directory.
The snapshot of each heap of a thread arena with several heaps is compared with the heap at the same address.

A line starting with `+` has a difference, and the different words are bold.
The size of a chunk is magenta, the last line of a chunk is underlined, and in-use chunks are graphite.
```

## `heap tcache-index-helper`

Helper for calculating tcache index etc.

### Syntax

```text
usage: heap tcache-index-helper [-h] [-a ARENA_ADDR] [-i INDEX] [-c COUNT_ADDR] [-e ENTRY_ADDR] [-s SIZE]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -i, --index INDEX     the index of tcache entry (0-63 through glibc 2.41, 0-75 from glibc 2.42).
  -c, --count-addr COUNT_ADDR
                        the address of &tcache.counts[i] or &tcache.num_slots[i].
  -e, --entry-addr ENTRY_ADDR
                        the address of &tcache.entries[i].
  -s, --size SIZE       the chunk size of tcache entry.
```

### Notes

```text
A range of chunk sizes `MIN-MAX` includes MIN but not MAX, which is the start of the next entry.
```

## `heap timeline`

Record and inspect glibc heap states and emulated allocator calls.

### Syntax

```text
usage: heap timeline [-h] [--skip N] [--malloc-addr MALLOC_ADDR] [--free-addr FREE_ADDR] [--calloc-addr CALLOC_ADDR] [--realloc-addr REALLOC_ADDR] [{start,stop,clear,status,mark}] [LABEL ...]

positional arguments:
  {start,stop,clear,status,mark}
                        start recording, stop recording (the viewer is kept), clear the states and the viewer, show the status, or record the current state. (default: start)
  LABEL                 the label of the state that mark records.

options:
  -h, --help            show this help message and exit
  --skip N              skip the first N allocator returns after the baseline.
  --malloc-addr MALLOC_ADDR
                        the memory address of malloc() for start.
  --free-addr FREE_ADDR
                        the memory address of free() for start.
  --calloc-addr CALLOC_ADDR
                        the memory address of calloc() for start.
  --realloc-addr REALLOC_ADDR
                        the memory address of realloc() for start.
```

### Examples

```gdb
heap timeline
heap timeline start --skip 100
heap timeline start --malloc-addr 0x4123a0 --free-addr 0x412b70 --calloc-addr 0x413300 --realloc-addr 0x4136e0
heap timeline mark before-overflow
heap timeline status
heap timeline stop
heap timeline clear
```

### Notes

```text
Start the web viewer when recording begins. Emulate from a selected state in the browser.
malloc, free, calloc and realloc are recorded and can be emulated. memalign, aligned_alloc, posix_memalign,
valloc and pvalloc are also recorded if their symbols are found.
Without the symbols (e.g., a stripped static binary), specify the addresses as heap try-* does.
The states are kept until `clear`, so `gef config heap_timeline.max_events N` stops a long recording at N events.
The reverse execution (e.g., `record full` and rr) is not recorded.
```

## `heap top`

Display heap top chunk.

- Alias: `top-chunk`

### Syntax

```text
usage: heap top [-h] [-a ARENA_ADDR]

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
```

## `heap tracer`

Trace malloc/free to check heap integrity for double free etc.

- Alias: `heap-analysis-helper`

### Syntax

```text
usage: heap tracer [-h] [-d | -r] [-o] [-q] [--malloc-addr MALLOC_ADDR] [--free-addr FREE_ADDR] [--calloc-addr CALLOC_ADDR] [--realloc-addr REALLOC_ADDR] [--reallocarray-addr REALLOCARRAY_ADDR] [--aligned-alloc-addr ALIGNED_ALLOC_ADDR] [--memalign-addr MEMALIGN_ADDR] [--posix-memalign-addr POSIX_MEMALIGN_ADDR] [--valloc-addr VALLOC_ADDR] [--pvalloc-addr PVALLOC_ADDR]

options:
  -h, --help            show this help message and exit
  -d, --dump-current-list
                        show the tracked allocations.
  -o, --output          also dump to file.
  -q, --quiet           show only the detections.
  -r, --reset           remove breakpoints etc.
  --malloc-addr MALLOC_ADDR
                        the memory address of malloc().
  --free-addr FREE_ADDR
                        the memory address of free().
  --calloc-addr CALLOC_ADDR
                        the memory address of calloc().
  --realloc-addr REALLOC_ADDR
                        the memory address of realloc().
  --reallocarray-addr REALLOCARRAY_ADDR
                        the memory address of reallocarray().
  --aligned-alloc-addr ALIGNED_ALLOC_ADDR
                        the memory address of aligned_alloc().
  --memalign-addr MEMALIGN_ADDR
                        the memory address of memalign().
  --posix-memalign-addr POSIX_MEMALIGN_ADDR
                        the memory address of posix_memalign().
  --valloc-addr VALLOC_ADDR
                        the memory address of valloc().
  --pvalloc-addr PVALLOC_ADDR
                        the memory address of pvalloc().
```

### Examples

```gdb
heap tracer
heap tracer --malloc-addr 0x4123a0 --free-addr 0x412b70 --calloc-addr 0x413300 --realloc-addr 0x4136e0
heap tracer -d
```

### Notes

```text
Traced functions: malloc, calloc, realloc, reallocarray, aligned_alloc, memalign, posix_memalign, valloc,
pvalloc and free.
Without the symbols (e.g., a stripped static binary), specify the addresses by --malloc-addr and others.

It stops the process when it detects one of the following, and shows the reason in `context extra`
(and in the log with -o). With `heap_tracer.stop_on_*` set to False, it shows the reason without stopping.
  - double free
  - free of an address that is not tracked as in-use
  - allocation of an address that is tracked as in-use
The chunks allocated before the tracing starts are not tracked, so it also stops when they are freed.
Use-after-free is not detected.
The reverse execution (e.g., `record full` and rr) is not traced, and the tracked chunks are not rewound.

Note that splits and consolidates (which are performed inside `malloc` and `free`) are not tracked.
So this is not a strict trace.
```

## `heap try-calloc`

Emulate with unicorn to check errors when allocating a zero-initialized chunk.

- Alias: `try-calloc`

### Syntax

```text
usage: heap try-calloc [-h] [-a CALLER_ADDRESS] [-c COMMAND] [-B INITIAL_BRK] [-v] SIZE NMEMB

positional arguments:
  SIZE                  the size of each element (the total is SIZE * NMEMB).
  NMEMB                 the number of elements.

options:
  -h, --help            show this help message and exit
  -a, --calloc-addr CALLER_ADDRESS
                        the memory address of calloc().
  -c, --command COMMAND
                        command to be executed after emulation succeeds, with the memory state temporarily reflected.
  -B, --initial-brk INITIAL_BRK
                        [FOR DEVELOPER] used internally in gef, please don't use it.
  -v, --verbose         show internal state.
```

### Examples

```gdb
heap try-calloc 0x10 1
heap try-calloc -a 0x7ffff7cae7a0 0x10 1    # need calloc address when no symbol
heap try-calloc -c "visual-heap" 0x10 1     # execute visual-heap
```

### Notes

```text
It may work even if not glibc (untested).
It may be detected as a failure even though it actually succeeded.
  - A system call that is not emulated was called
  - Any interrupt was raised
  - An instruction that Unicorn does not support was executed
  - The number of the emulated instructions reached the limit
They are emulated to the best extent possible, but the emulation may be incomplete.
  - Only mmap, munmap, mremap, brk, mprotect, madvise, getrandom and the read of
    /proc/sys/vm/overcommit_memory are emulated among system calls, and the first one is shown as
    `System call emulated` on success.
  - The address returned by mmap or mremap can differ from the actual one; this is an emulation limitation.
The failure message may not be detected because it is searched for heuristically.
The changes reflected for -c are kept if a command resumes the process (e.g., `continue`).
```

## `heap try-free`

Emulate with unicorn to check errors when freeing a chunk.

- Alias: `try-free`

### Syntax

```text
usage: heap try-free [-h] [-a CALLER_ADDRESS] [-c COMMAND] [-B INITIAL_BRK] [-v] ADDRESS

positional arguments:
  ADDRESS               the memory address to be freed.

options:
  -h, --help            show this help message and exit
  -a, --free-addr CALLER_ADDRESS
                        the memory address of free().
  -c, --command COMMAND
                        command to be executed after emulation succeeds, with the memory state temporarily reflected.
  -B, --initial-brk INITIAL_BRK
                        [FOR DEVELOPER] used internally in gef, please don't use it.
  -v, --verbose         show internal state.
```

### Examples

```gdb
heap try-free 0x555555579930
heap try-free -a 0x7ffff7cadd30 0x555555579930    # need free address when no symbol
heap try-free -c "visual-heap" 0x555555579930     # execute visual-heap
```

### Notes

```text
It may work even if not glibc (untested).
It may be detected as a failure even though it actually succeeded.
  - A system call that is not emulated was called
  - Any interrupt was raised
  - An instruction that Unicorn does not support was executed
  - The number of the emulated instructions reached the limit
They are emulated to the best extent possible, but the emulation may be incomplete.
  - Only mmap, munmap, mremap, brk, mprotect, madvise, getrandom and the read of
    /proc/sys/vm/overcommit_memory are emulated among system calls, and the first one is shown as
    `System call emulated` on success.
  - The address returned by mmap or mremap can differ from the actual one; this is an emulation limitation.
The failure message may not be detected because it is searched for heuristically.
The changes reflected for -c are kept if a command resumes the process (e.g., `continue`).
```

## `heap try-malloc`

Emulate with unicorn to check errors when allocating a chunk.

- Alias: `try-malloc`

### Syntax

```text
usage: heap try-malloc [-h] [-a CALLER_ADDRESS] [-c COMMAND] [-B INITIAL_BRK] [-v] SIZE

positional arguments:
  SIZE                  the size to be allocated.

options:
  -h, --help            show this help message and exit
  -a, --malloc-addr CALLER_ADDRESS
                        the memory address of malloc().
  -c, --command COMMAND
                        command to be executed after emulation succeeds, with the memory state temporarily reflected.
  -B, --initial-brk INITIAL_BRK
                        [FOR DEVELOPER] used internally in gef, please don't use it.
  -v, --verbose         show internal state.
```

### Examples

```gdb
heap try-malloc 0x120
heap try-malloc -a 0x7ffff7cad650 0x120    # need malloc address when no symbol
heap try-malloc -c "visual-heap" 0x120     # execute visual-heap
```

### Notes

```text
It may work even if not glibc (untested).
It may be detected as a failure even though it actually succeeded.
  - A system call that is not emulated was called
  - Any interrupt was raised
  - An instruction that Unicorn does not support was executed
  - The number of the emulated instructions reached the limit
They are emulated to the best extent possible, but the emulation may be incomplete.
  - Only mmap, munmap, mremap, brk, mprotect, madvise, getrandom and the read of
    /proc/sys/vm/overcommit_memory are emulated among system calls, and the first one is shown as
    `System call emulated` on success.
  - The address returned by mmap or mremap can differ from the actual one; this is an emulation limitation.
The failure message may not be detected because it is searched for heuristically.
The changes reflected for -c are kept if a command resumes the process (e.g., `continue`).
```

## `heap try-realloc`

Emulate with unicorn to check errors when re-allocating a chunk.

- Alias: `try-realloc`

### Syntax

```text
usage: heap try-realloc [-h] [-a CALLER_ADDRESS] [-c COMMAND] [-B INITIAL_BRK] [-v] ADDRESS SIZE

positional arguments:
  ADDRESS               the memory address to be re-allocated.
  SIZE                  the size to be re-allocated.

options:
  -h, --help            show this help message and exit
  -a, --realloc-addr CALLER_ADDRESS
                        the memory address of realloc().
  -c, --command COMMAND
                        command to be executed after emulation succeeds, with the memory state temporarily reflected.
  -B, --initial-brk INITIAL_BRK
                        [FOR DEVELOPER] used internally in gef, please don't use it.
  -v, --verbose         show internal state.
```

### Examples

```gdb
heap try-realloc 0x555555579930 0x120
heap try-realloc -a 0x7ffff7cae0a0 0x555555579930 0x120    # need realloc address when no symbol
heap try-realloc -c "visual-heap" 0x555555579930 0x120     # execute visual-heap
```

### Notes

```text
It may work even if not glibc (untested).
It may be detected as a failure even though it actually succeeded.
  - A system call that is not emulated was called
  - Any interrupt was raised
  - An instruction that Unicorn does not support was executed
  - The number of the emulated instructions reached the limit
They are emulated to the best extent possible, but the emulation may be incomplete.
  - Only mmap, munmap, mremap, brk, mprotect, madvise, getrandom and the read of
    /proc/sys/vm/overcommit_memory are emulated among system calls, and the first one is shown as
    `System call emulated` on success.
  - The address returned by mmap or mremap can differ from the actual one; this is an emulation limitation.
The failure message may not be detected because it is searched for heuristically.
The changes reflected for -c are kept if a command resumes the process (e.g., `continue`).
```

## `heap visual-heap`

Visualize chunks on a heap.

- Alias: `visual-heap`

### Syntax

```text
usage: heap visual-heap [-h] [-a ARENA_ADDR] [-c MAX_COUNT] [-f] [-d] [-s] [-n] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: arena.heap_base)

options:
  -h, --help            show this help message and exit
  -a, --arena-addr ARENA_ADDR
                        the address or number to interpret as an arena. (default: main_arena)
  -c MAX_COUNT          maximum number of chunks to parse; use when the number of chunks is very large.
  -f, --full            display repeated lines without collapsing them.
  -d, --dark-color      use the dark color if chunk is allocated.
  -s, --safe-linking-decode
                        decode safe-linking encoded pointer if tcache or fastbins.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
heap visual-heap
heap visual-heap -a 1
heap visual-heap -c 10 0x555555559290
```

### Notes

```text
Each line shows the address, the offset from the chunk, the offset from arena.heap_base and the data.
Only the first 3 lines of the top chunk and the first 16 MiB of another chunk are shown,
and `...` follows if it continues.
```

# 05-b. Heap - uClibc-ng

## `uclibc-ng-arena`

Display information on the malloc_state for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-arena [-h] [--malloc_state MALLOC_STATE] [-n]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
uclibc-ng-arena
uclibc-ng-arena --malloc_state 0x418b80
```

## `uclibc-ng-bins-simple`

Simply display information on the bins for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-bins-simple [-h] [--malloc_state MALLOC_STATE] [--skip-size] [-s] [-v] [-n]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  --skip-size           skip size information.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
  -v, --verbose         display empty bins.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
uclibc-ng-bins-simple -s
uclibc-ng-bins-simple -s --skip-size -v
uclibc-ng-bins-simple -s --malloc_state 0x418b80
```

## `uclibc-ng-chunk`

Display information on a heap chunk for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-chunk [-h] [--malloc_state MALLOC_STATE] [-b] [-s] LOCATION

positional arguments:
  LOCATION              the address to interpret as a chunk.

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -b, --as-base         use LOCATION as chunk base address (chunk_address = LOCATION + ptrsize * 2).
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
```

## `uclibc-ng-chunks`

Display information on all heap chunks for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-chunks [-h] [--malloc_state MALLOC_STATE] [-b NB_BYTE] [-o PEEK_OFFSET] [-s] [-n] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: heap base)

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -b, --nb-byte NB_BYTE
                        hexdump N first byte(s) from the chunk base.
  -o, --peek-offset PEEK_OFFSET
                        the offset to start dumping from when using --nb-byte.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
  -n, --no-pager        do not use the pager.
```

### Notes

```text
About the annotations:
  - "fastbins[idx=2,sz=0x20][1/2]"
    - idx: zero-based index.
    - sz : the size of the chunk including metadata.
    - 1/ : a position in the free-list.
    -  /2: parsed free-list length up to a corrupted link.
  - "largebins[idx=32,sz=0x100-0x140][1/1]"
    - idx: zero-based index, where the i-th idx means `bins[i*2 : (i+1)*2]`.
    - sz : the size range of the chunk including metadata.
```

## `uclibc-ng-dump-image`

Visualize chunks on a heap as a composition image for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-dump-image [-h] [--malloc_state MALLOC_STATE] [-c MAX_COUNT] [-t] [-p] [-S SCALE] [-s] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: heap base)

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -c MAX_COUNT          maximum number of chunks to parse; use when the number of chunks is very large.
  -t, --include-top     include the top chunk.
  -p, --save-as-png     save as png.
  -S, --scale SCALE     magnification to enlarge or reduce the image.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
```

### Examples

```gdb
uclibc-ng-dump-image
uclibc-ng-dump-image -s -t
uclibc-ng-dump-image -s -p -S 2
```

### Notes

```text
In-use chunks are displayed alternately in dark gray and light gray.
Freed chunks are displayed alternately in muted red and muted yellow.
In both cases, the color is determined by whether the chunk's position from the beginning
is odd-numbered or even-numbered.
The top chunk (-t) is displayed in muted blue.
Corrupted chunks are displayed in red.

Small chunks may disappear; narrow the range by LOCATION and -c.
A terminal that supports sixel is needed to show the image; otherwise, use --save-as-png.
```

## `uclibc-ng-heap-dump`

uclibc-ng (libc/stdlib/malloc-standard) heap reusable chunks viewer.

### Syntax

```text
usage: uclibc-ng-heap-dump [-h] [--malloc_state MALLOC_STATE] [-n] [-v] [-s]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -n, --no-pager        do not use the pager.
  -v, --verbose         also dump empty bins and malloc_state fields.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
```

### Notes

```text
The main structural differences between uclibc-ng (malloc-standard) and glibc are:
- No tcache. There are fastbins, an unsorted bin, small bins, and large bins.
- No thread arena. Therefore, chunks do not have the NON_MAIN_ARENA flag.
The structure of malloc-standard has remained largely unchanged from version 1.0 to the latest.
Only libc/stdlib/malloc-standard is supported, not malloc or malloc-simple.
Without the __malloc_state symbol, it is searched in the writable segments of libuClibc or the static binary.
If it is not found, specify --malloc_state.
Links are plain by default. Use -s for uClibc-ng 1.0.33 or later, which always uses Safe-Linking.
Safe-Linking shifts by PAGE_SHIFT of the libc build: 13 on alpha/cris/or1k/sparc64 (and riscv64 before 1.0.47),
usually the page size on aarch64/arc, 12 otherwise.
Since the final version of uclibc (not uclibc-ng) uses the same structure,
this command should also be usable with uclibc.
```

## `uclibc-ng-parse`

Display information on all heap chunks in Pwngdb style for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-parse [-h] [--malloc_state MALLOC_STATE] [-s] [-n]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
uclibc-ng-parse -s
uclibc-ng-parse -s --malloc_state 0x418b80
```

### Notes

```text
About the annotations:
  - "fastbins[idx=2,sz=0x20][1/2]"
    - idx: zero-based index.
    - sz : the size of the chunk including metadata.
    - 1/ : a position in the free-list.
    -  /2: parsed free-list length up to a corrupted link.
  - "largebins[idx=32,sz=0x100-0x140][1/1]"
    - idx: zero-based index, where the i-th idx means `bins[i*2 : (i+1)*2]`.
    - sz : the size range of the chunk including metadata.
```

## `uclibc-ng-snapshot`

Take a snapshot of the heap for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-snapshot [-h] [--malloc_state MALLOC_STATE] [-s]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links to mark freed chunks (default: plain links).
```

### Examples

```gdb
uclibc-ng-snapshot -s
uclibc-ng-snapshot -s --malloc_state 0x418b80
```

### Notes

```text
The snapshot can be compared by `uclibc-ng-snapshot-compare`, or by `heap snapshot-compare` with 2 files.
A heap over 64 MiB is not saved, since it is too large to compare.
```

## `uclibc-ng-snapshot-compare`

Compare current heap with a previously saved uclibc-ng-snapshot.

### Syntax

```text
usage: uclibc-ng-snapshot-compare [-h] [--malloc_state MALLOC_STATE] [-e] [-f] [-s] [-n] [-q] [FILE_PATH] [FILE_PATH2]

positional arguments:
  FILE_PATH             the filepath to compare (default: last dumped file).
  FILE_PATH2            the filepath to compare.

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -e, --extra           display extra chunk info.
  -f, --full            display after `top` chunk.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
  -n, --no-pager        do not use the pager.
  -q, --quiet           disable the progress bar.
```

### Examples

```gdb
uclibc-ng-snapshot-compare                                        # compare the current memory and the last snapshot
uclibc-ng-snapshot-compare /path/to/snapshot1                     # compare the current memory and file1
uclibc-ng-snapshot-compare /path/to/snapshot1 /path/to/snapshot2  # compare file1 and file2
```

### Notes

```text
Please specify the file obtained by the `uclibc-ng-snapshot` command.
Usually, it is saved in /tmp/gef/uclibc-ng-heap-ss-...
A file name without a directory is looked up there, so use ./NAME for the current directory.

A line starting with `+` has a difference, and the different words are bold.
The size of a chunk is magenta, the last line of a chunk is underlined, and in-use chunks are graphite.
```

## `uclibc-ng-top`

Display heap top chunk for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-top [-h] [--malloc_state MALLOC_STATE]

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
```

## `uclibc-ng-visual-heap`

Visualize chunks on a heap for uClibc-ng.

### Syntax

```text
usage: uclibc-ng-visual-heap [-h] [--malloc_state MALLOC_STATE] [-c MAX_COUNT] [-f] [-d] [-s] [-n] [LOCATION]

positional arguments:
  LOCATION              the address interpreted as the beginning of contiguous chunks. (default: heap base)

options:
  -h, --help            show this help message and exit
  --malloc_state MALLOC_STATE
                        use a specific address for malloc_state.
  -c MAX_COUNT          maximum number of chunks to parse; use when the number of chunks is very large.
  -f, --full            display repeated lines without collapsing them.
  -d, --dark-color      use the dark color if chunk is allocated.
  -s, --safe-linking-decode
                        decode Safe-Linking fastbin links during traversal and display (default: plain links).
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Each line shows the address, the offset from the chunk, the offset from the heap base and the data.
If the heap base is unknown (e.g., the heap is not contiguous), the offset from LOCATION is shown instead.
Only the first 2 lines of the top chunk and the first 16 MiB of another chunk are shown,
and `...` follows if it continues.
```

# 05-c. Heap - Chromium/V8

## `cage`

Display V8 (Chromium and d8) ubercage area.

### Syntax

```text
usage: cage [-h] [-f] [-v] [-vv] [-vvv] [-n] [LOCATION]

positional arguments:
  LOCATION              the address for filtering (implies -vv).

options:
  -h, --help            show this help message and exit
  -f, --force-heuristic
                        use heuristic detection.
  -v, --verbose         also show zero-filled maps of 1 MiB or less (larger ones are always shown).
  -vv, --vverbose       also show maps with no permission (implies -v).
  -vvv, --vvverbose     show all maps (=~ vmmap, implies -vv).
  -n, --no-pager        do not use the pager.
```

## `partition-alloc-dump`

PartitionAlloc free-list viewer for Chromium v150 ~ v160.

### Syntax

```text
usage: partition-alloc-dump [-h] [-hh] [-f] [-r ROOT] [-n] [-v] [--debug] [{fast_malloc,array_buffer,buffer,malloc,fm,ab,b,m}]

positional arguments:
  {fast_malloc,array_buffer,buffer,malloc,fm,ab,b,m}
                        the target buffer_root, or malloc for allocator_shim. The last four are abbreviated forms.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -f, --force-heuristic
                        use heuristic roots detection.
  -r, --root ROOT       the address of target {buffer,array_buffer,fast_malloc}_root_ or g_roots, or of the root itself.
  -n, --no-pager        do not use the pager.
  -v, --verbose         display also empty buckets, empty/decommitted slot spans, the sentinel bucket and the ring.
  --debug               [FOR DEVELOPER] enable debug print.
```

### Examples

```gdb
partition-alloc-dump array_buffer  # walk from array_buffer_root_
partition-alloc-dump ab            # same as above
partition-alloc-dump malloc        # walk from the root of malloc, and the ThreadCaches of all threads
```

### Notes

```text
Simplified partition alloc structure:

+-root-----------------+
| ...                  |    +---->+-extent------------+  +-->+-extent------------+  +-> ...
| next_super_page_     |    |     | next              |--+   | next              |--+
| next_partition_page_ |    |     +-------------------+      +-------------------+
| ...                  |    |
| first_extent_        |----+
| direct_map_list_     |--------->+-direct_map_extent-+  +-->+-direct_map_extent-+  +-> ...
| ...                  |          | bucket            |  |   | bucket            |  |
|                      |          | next_extent       |--+   | next_extent       |--+
|                      |          +-------------------+      +-------------------+
|                      |
+-bucket[0]------------+
| head                 |--------->+-slot_span---------+  +-->+-slot_span---------+  +-> ...
| slot_size            |<---------| bucket            |  |   | bucket            |  |
| ...                  |    +-----| freelist_head     |  |   | freelist_head     |  |
+-bucket[1]------------+    |     | next_slot_span    |--+   | next_slot_span    |--+
| head                 |    |     +-------------------+      +-------------------+
| slot_size            |    |
| ...                  |    |
+----------------------+    +---->+-slot--------------+
| ...                  |          | next              |---+
|                      |          | (freed)           |   |
+----------------------+          +-slot--------------+   |
                                  |                   |   |
                                  | (used)            |   |
                                  +-slot--------------+<--+
                              +---| next              |
                              |   | (freed)           |
                              |   +-slot--------------+
                              |   |                   |
                              |   | (used)            |
                              +-->+-slot--------------+
                                  | next              |---> NULL
                                  | (freed)           |
                                  +-slot--------------+
                                  |                   |
                                  |                   |
                                  +-------------------+

`extent`, `slot_span` and `slot` are in super_page.

     [inline layout]              [PA_CONFIG(MOVE_METADATA_OUT_OF_GIGACAGE)=y]
     +-super_page-(2MB)-----+      +-super_page(for meta)-+ +-super_page(for chunk)+
4KB  | Guard Page           |      | Guard Page           | | Guard Page           |
     +----------------------+      +----------------------+ +----------------------+
4KB  | extent * 1           |      | extent * 1           | | Unused               |
     | slot_span * 126      |      | slot_span * 126      | |                      |
     | unused * 1           |      | unused * 1           | |                      |
     +----------------------+      +----------------------+ +----------------------+
8KB  | Guard Page           |      | Guard Page           | | Guard Page           |
     +----------------------+      +----------------------+ +----------------------+
16KB | Partition Page #1    |      | ...                  | | Partition Page #1    |
     |   slot               |      |                      | |   slot               |
     |   slot               |      |                      | |   slot               |
     |   ...                |      |                      | |   ...                |
     +----------------------+      |                      | +----------------------+
     | ...                  |      |                      | | ...                  |
     +----------------------+      |                      | +----------------------+
16KB | Partition Page #126  |      |                      | | Partition Page #126  |
     |   slot               |      |                      | |   slot               |
     |   slot               |      |                      | |   slot               |
     |   ...                |      |                      | |   ...                |
     +----------------------+      +----------------------+ +----------------------+
12KB | Unused               |      | Unused               | | Unused               |
     +----------------------+      +----------------------+ +----------------------+
 4KB | Guard Page           |      | Guard Page           | | Guard Page           |
     +----------------------+      +----------------------+ +----------------------+

                                   * &extent - metadata_offset_ == super_page(for chunk)

Version numbers do not identify the build layout; the fixed layout is checked against the heap.
Requires 4 KiB system pages, 2 MiB super pages and 32-byte metadata entries.
Settings must occupy 0x80 or 0xc0 bytes; metadata placement is checked against the extents.
```

## `v8`

Print V8 tagged object, or load more commands from the Internet.

### Syntax

```text
usage: v8 [-h] [--revision REVISION] (-l | -L | ADDRESS)

positional arguments:
  ADDRESS               the tagged value to print (HeapObject, Smi or compressed pointer).

options:
  -h, --help            show this help message and exit
  -l, --load-v8-gdbinit
                        load gdbinit for V8 from the Internet.
  -L, --list-command    show newly added commands from V8 gdbinit.
  --revision REVISION   V8 revision or tag for the external gdbinit (e.g., `14.2.231.1` for 14.2.231). (default: main, or the last loaded one for -L)
```

### Notes

```text
For Chromium: `v8 ADDRESS` needs `--no-sandbox` to bypass `seccomp`.
Also, since it uses V8 commands internally, `_v8_internal_Print_Object` must be resolvable.
```

## `v8-dump-space`

Dump V8 (Chromium and d8) heap objects in each space.

### Syntax

```text
usage: v8-dump-space [-h] [-m MAX_COUNT] [-n] [-v] [-vv] [TARGET_SPACE]

positional arguments:
  TARGET_SPACE          the space name to dump: old_space, new_space, ro_space, trusted_space, lo_space, new_lo_space, code_space or all. o, n, r, t, l, nl, c and a are abbreviated forms. (default: all)

options:
  -h, --help            show this help message and exit
  -m, --max-count MAX_COUNT
                        max count for each space (0: unlimited).
  -n, --no-pager        do not use the pager.
  -v, --verbose         display also object details for string like objects (slow!).
  -vv, --vverbose       display also object details for all objects (very slow!).
```

### Examples

```gdb
v8-dump-space                  # dump all spaces
v8-dump-space old_space -m 10  # dump the first 10 objects of old_space
v8-dump-space o -m 10          # same above
```

### Notes

```text
It only works with the debug build of d8 or Chromium.
Since many parts are detected heuristically and testing is insufficient,
it is highly likely that it will not work depending on the version of V8.

For Chromium: this command needs `--no-sandbox` to bypass `seccomp`.
Also, since it uses V8 commands internally, `_v8_internal_Print_Object` must be resolvable.
```

## `v8-list-maps`

List V8 (Chromium and d8) built-in maps.

### Syntax

```text
usage: v8-list-maps [-h] [-hh] [-r] [-n]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -r, --rescan        do not use map cache.
  -n, --no-pager      do not use the pager.
```

### Notes

```text
Simplified built-in maps structure:

                             +-cage-------------+
chromium: partition-alloc    | +-ro_space-----+ |
+-d8: glibc-heap-+           | | ...          | |
| ...            |           | | ...          | |
| *map           |------------>| map          | |
| *map           |------------>| map          | |
| *meta map      |------------>| meta map     |<----+
|                |           | |   +0x00: map |-----+ cage_base
| *map           |------------>| map          | |
| *map           |------------>| map          | |
| ...            |           | | ...          | |
+----------------+           | | ...          | |
                             | +--------------+ |
                             | | ...          | |
                             | +--------------+ |
                             | | ...          | |
                             | +--------------+ |
                             | ...              |
                             +------------------+

For Chromium: this command needs `--no-sandbox` to bypass `seccomp`.
Also, since it uses V8 commands internally, `_v8_internal_Print_Object` must be resolvable.
```

# 05-d. Heap - Other

## `bmalloc-heap-dump`

bmalloc (the old WebKit allocator, before it was replaced by mimalloc) heap viewer.

### Syntax

```text
usage: bmalloc-heap-dump [-h] [-hh] [-c CACHE | -a] [-l] [-n] [-v] [--meta]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -c, --cache CACHE   use this address as the per-thread Cache.
  -a, --all           dump the Cache of all threads.
  -l, --log           also dump the deallocation log of each Cache.
  -n, --no-pager      do not use the pager.
  -v, --verbose       also dump empty free lists and the free line cache.
  --meta              display offset information.
```

### Examples

```gdb
bmalloc-heap-dump         # dump the free lists of the heaps and the Cache of the current thread
bmalloc-heap-dump -a -l   # dump the Cache and deallocation log of all threads
bmalloc-heap-dump -v      # also dump empty lists and the per-size-class free line cache
```

### Notes

```text
Simplified bmalloc structure:

+-Cache (per thread, per HeapKind)-+       +-Heap (per HeapKind)------------------+
| Deallocator                      |       | m_lineCache[sizeClass]               |-> SmallPage <-> ... (free lines)
|  m_heap                          |-----> | m_freePages[pageClass]               |-> Chunk <-> ... (free page spans)
|  m_objectLog[] (pending frees)   |       | m_chunkCache[pageClass]              |-> Chunk <-> ...
|  m_lineCache[sizeClass]          |       | m_largeAllocated (Map ptr->size)     |-> live large objects and chunks
| Allocator                        |       | m_largeFree (Vector<LargeRange>)     |-> free large ranges
|  m_bumpAllocators[sizeClass]     |       +--------------------------------------+
|   m_ptr, m_remaining, m_size     |
|  m_bumpRangeCaches[sizeClass]    |       +-Chunk (1MiB aligned)-----------------+
|   {begin, objectCount}           |       | m_refCount, m_freePages              |-> SmallPage <-> ... (free pages)
|  m_heap                          |       | m_lines[chunkSize/256]               |
+----------------------------------+       | m_pages[chunkSize/4096] (SmallPage)  |
                                           +--------------------------------------+

* Small objects (<=32KiB) are carved from the lines of chunks, and large ones and chunks from the large heap.
* Allocation takes m_remaining objects from m_ptr, then refills from m_bumpRangeCaches and the Heap.

* Debug symbols are not needed. Use -c if the Cache of the thread is not found.
* Supported versions are 0954a8e7ad (2019/02, WebKitGTK 2.24) - 0a23246677 (2026/01), the last one before bmalloc
  was replaced by mimalloc (305908@main).
* WebKitGTK 2.38~ on x86_64 and ARM64 uses libpas instead, which is dumped by libpas-heap-dump.
* IsoHeap (IsoTLS and IsoPage), which allocates many WebCore objects with USE_ISO_MALLOC, is not covered.
* No architecture is excluded, as upstream.
```

## `dlmalloc-heap-dump`

dlmalloc heap free-list viewer.

### Syntax

```text
usage: dlmalloc-heap-dump [-h] [-hh] [--mstate MSTATE] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --mstate MSTATE     use a specific address for malloc_state (e.g. the return value of create_mspace()).
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty bins, trim_check and release_checks.
```

### Notes

```text
Simplified dlmalloc structure:

+-malloc_state (_gm_ or mspace)-+         +-chunk-----+   +-chunk-----+
| smallmap, treemap             |         | prev_foot |   | prev_foot |
| dvsize, topsize               |         | head      |   | head      |
| least_addr, dv, top           |    +--->| fd        |-->| fd        |-->smallbins[i]
| magic                         |    |    | bk        |<--| bk        |
| smallbins[i] (fd, bk)         |----+    +-----------+   +-----------+
| treebins[i]                   |----+
| footprint, max_footprint      |    |    +-tree chunk-+   +-tree chunk-+
| mflags                        |    +--->| prev_foot  |   | prev_foot  |
| seg                           |         | head       |   | head       |
|   base, size, next, sflags    |         | fd, bk     |<->| fd, bk     |<->... (same size)
+-------------------------------+         | child[0]   |-->tree chunk (next bit is 0)
                                          | child[1]   |-->tree chunk (next bit is 1)
                                          | parent     |
                                          | index      |
                                          +------------+

* Free chunks smaller than 0x100 bytes are in smallbins by exact size, and the others are in treebins.
* An emptied smallbin keeps stale fd and bk; smallmap tells the non-empty ones.
* dv is the remainder of the last chunk split for a small request, and is used before top.

* Chunks larger than the mmap threshold (0x40000 by default) are mmapped directly and are not listed.
* Addresses are of chunks. malloc() returns the chunk + sizeof(size_t) * 2.
* Use `--mstate` if the malloc_state is not found, e.g., when it is corrupted.
* Without symbols, the malloc_state of the largest footprint is displayed, and the others (e.g., the one of libffi
  for closures) are listed for `--mstate`.
* Supported versions are 2.8.0 to 2.8.6 (the latest).
```

## `go-heap-dump`

Go mheap dumper.

### Syntax

```text
usage: go-heap-dump [-h] [-hh] [--mheap MHEAP | --mspan MSPAN] [-d] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --mheap MHEAP       the address of runtime.mheap_.
  --mspan MSPAN       the address of the target mspan.
  -d, --dump          with hexdump.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also spans not in use (dead, stack, etc.).
```

### Notes

```text
Simplified Go heap structure:

+-runtime.mheap_-+
| ...            |
| allspans       |
|  array         |--->+-mspan*[]--+
|  len           |    | [0]       |----+
|  cap           |    | [1]       |----|----+
| ...            |    | ...       |    |    |
| arenas         |    +-----------+    |    |
| ...            |                     |    |
| central        |                     |    |
| ...            |                     |    |
+----------------+                     |    |
                                       |    v
 +-------------------------------------+   ...
 |
 v
+-mspan-------+         +-mspan-------+
| next        |-------->| next        |-------->...
| prev        |<--------| prev        |<--------...
| startAddr   |---+     | startAddr   |---+
| npages      |   |     | npages      |   |
| nelems      |   |     | nelems      |   |
| allocBits   |---|--+  | allocBits   |---|--+
| elemsize    |   |  |  | elemsize    |   |  |
+-------------+   |  |  +-------------+   |  |
                  |  v                    |  v
                  | +-gcBits------+       | +-gcBits------+
                  | | bit[0]      |       | | bit[0]      |
                  | | bit[1]      |       | | bit[1]      |
                  | | ...         |       | | ...         |
                  | +-------------+       | +-------------+
                  v                       v
                +-object-+ +-object-+   +-object-+ +-object-+
                | chunk  | | chunk  |   | chunk  | | chunk  |
                +--------+ +--------+   +--------+ +--------+

* `freeindex` and `allocBits` distinguish allocated/free objects in an in-use span.

* Go 1.7 or later is supported.
* If runtime.mheap_ is stripped and not found, specify its address with `--mheap`.
* `arenas` and `central` are not displayed.
```

## `hoard-heap-dump`

Hoard v3.10 (2013/10/18) ~ v3.2 (2025/12/31) heap free-list viewer.

### Syntax

```text
usage: hoard-heap-dump [-h] [-hh] [-b SUPERBLOCK] [-n]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -b, --superblock SUPERBLOCK
                        dump only the superblock at this address, without the TLABs (repeatable).
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Simplified Hoard structure:

                       +-SmallHeap-+
                       | ...       |
                       +-----------+
                             ^
      +-superblock-------+   |
      | vtable           |   |
      | magic            |   |
      | objectSize       |   |      +-superblock--+   +-superblock--+
      | totalObjects     |   |      |             |   |             |
      | owner            |---+      | ...         |   | ...         |
...<--| prev             |<---------| prev        |<--| prev        |<--...
...-->| next             |--------->| next        |-->| next        |-->...
      | reapableObjects  |          | ...         |   | ...         |
      | objectsFree      |          |             |   |             |
      | start            |--+       +-------------+   +-------------+
      | position         |--|--+
      | freeList         |--|--|--+   [free object freelist]
      | delayedFreeList  |  |  |  |   +-object--+   +-object--+
      +------------------+  |  |  +-->| next    |-->| next    |-->NULL
                            |  |      +---------+   +---------+
                            |  |
                            |  |      [used or freed objects]
                            +-------->+---------+
                               |      | ...     |
                               |      +---------+
                               |      [unused objects]
                               +----->+---------+
                                      | ...     |
                                      +---------+

      +-TLS---------+   +-ThreadLocalAllocationBuffer-+
      | theTLAB     |-->| _pad[] (v3.11~)             |
      | ...         |   | _parentHeap                 |
      +-------------+   | _localHeapBytes             |   +-object--+   +-object--+
                        | _localHeap[i]               |-->| next    |-->| next    |-->NULL
                        +-----------------------------+   +---------+   +---------+

* A freed object goes to `_localHeap[]` of the TLAB of the thread first.
* The TLAB passes the frees over its limit, and all of them at the thread exit, to `_freeList`.
* `_delayedFreeList` (v3.2 only) holds the frees that do not go to the TLAB, from any thread.
* Before allocating from the freelist, Hoard consumes unused objects from `position`.
* `reapableObjects` is the number of unused objects left.
```

## `jemalloc-heap-dump`

jemalloc (v3.0~) arena/bin/slab(run)/large/tcache viewer.

### Syntax

```text
usage: jemalloc-heap-dump [-h] [-hh] [-A ARENAS] [-V JEMALLOC_VERSION] [-i ARENA_INDEX] [-b BIN_INDEX] [-x ADDRESS] [-t] [-n] [-q] [-v] [--meta]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -A, --arenas ARENAS   the address of je_arenas (the arena pointer array; v5.x only).
  -V, --jemalloc-version JEMALLOC_VERSION
                        the jemalloc version (e.g. 5.3.0) if the embedded version string is not found.
  -i, --arena-index ARENA_INDEX
                        dump only the specified arena and the tcaches bound to it.
  -b, --bin-index BIN_INDEX
                        dump only the specified size class index (small or large).
  -x, --address ADDRESS
                        show the arena, size class, slab region and state of this address.
  -t, --tcache          also dump the tcache of each thread.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet mode.
  -v, --verbose         also dump the state of each region.
  --meta                display offset information.
```

### Examples

```gdb
jemalloc-heap-dump                    # dump small and large allocations of all arenas
jemalloc-heap-dump -t -i 0            # dump arena[0] and the tcaches bound to it
jemalloc-heap-dump -t -b 1            # dump bin[1] (size=0x10) of all arenas and tcaches
jemalloc-heap-dump -x 0x7ffff701d008  # show which region the address belongs to
```

### Notes

```text
Simplified jemalloc (v5.x) structure:

+-je_arenas[]-+    +-arena_t-----------------+
| arena[0]    |--->| ...                     |
| arena[1]    |    | bins[] (v5.2: bins_t)   |
| ...         |    |  bin_t                  |
+-------------+    |   slabcur               |---------------------------+
                   |   slabs_nonfull         |--> pairing heap of slabs  |
                   |   slabs_full            |--> list of slabs          |
                   |  ...                    |                           |
                   +-------------------------+                           |
                                                                         |
  +----------------------------------------------------------------------+
  |
  v
+-extent_t (v5.0~v5.2) / edata_t (v5.3~)-+       +-slab------+
| e_bits (arena, slab, szind, nfree)     |       | region[0] |
| e_addr                                 |------>| region[1] |
| e_size_esn                             |       | ...       |
| ...                                    |       +-----------+
| slab_data.bitmap[] (bit=1 means free)  |
+----------------------------------------+

+-tsd (TLS)-------------------------------------+
| tcache.bins_small[] (~v5.2) / bins[] (v5.3~)  |
|  v5.0~v5.2: avail      -> objs[-ncached..-1]  |
|  v5.3~    : stack_head -> objs[0..ncached-1]  |
+-----------------------------------------------+

Simplified jemalloc (v3.x/v4.x) structure:

+-arena_t-------------+    +-chunk (v3.x: 4MB, v4.x: 2MB)-----------------+
| ind                 |<---| arena_chunk_t                                |
| ...                 |    |  arena                                       |
| bins[]              |    |  map[] / map_bits[] (page state, bin index)  |
|  arena_bin_t        |    |  map_misc[] (v4.x)                           |
|   runcur            |--->|   arena_run_t (v4.x: binind, nfree, bitmap)  |
|   runs (nonfull)    |    |  ...                                         |
+---------------------+    | run pages                                    |
                           |  arena_run_t (v3.x: bin, nextind, nfree)     |
                           |  bitmap (v3.x)                               |
                           |  region[0], region[1], ...                   |
                           +----------------------------------------------+

+-TLS--------------------------------------------------------+
| tcache_tls (v3.x) / tsd.tcache (v4.x) --> tcache_t.tbins[] |
|  v3.x~v4.0: avail[0..ncached-1]                            |
|  v4.1~    : avail -> objs[-ncached..-1]                    |
+------------------------------------------------------------+

* Full slabs/runs are not linked from the bin.

* Objects cached in tcache are marked as used in the slab/run bitmap.
* Full slabs/runs are also displayed (as `unlinked` on v5.x).
* `sampled` (v5.x) is a small allocation in its own extent, which the heap profiler (prof:true) selected.
* Debug types and symbols are not needed.
* If the process has 2 or more jemalloc (v5.x), --arenas selects the one to dump.
* v4.x shows the run range of a large allocation, as cache-oblivious addresses are randomized in its first page.
* v3.x/v4.x huge allocations (outside arena chunks) and jemalloc v2.x or older are not supported.
```

## `libpas-heap-dump`

libpas (the WebKit allocator, a.k.a. bmalloc/fastMalloc since 2.38) heap viewer.

### Syntax

```text
usage: libpas-heap-dump [-h] [-hh] [-c CACHE | -a] [-l] [-n] [-v] [--meta]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -c, --cache CACHE   use this address as the thread_local_cache.
  -a, --all           dump the thread_local_cache of all threads.
  -l, --log           also dump the deallocation log of each cache.
  -n, --no-pager      do not use the pager.
  -v, --verbose       also dump empty size classes and fully used pages.
  --meta              display offset information.
```

### Examples

```gdb
libpas-heap-dump        # dump the heaps and the thread_local_cache of the current thread
libpas-heap-dump -a -l  # dump the cache and deallocation log of all threads
libpas-heap-dump -v     # also dump empty size classes and fully allocated pages
```

### Notes

```text
Simplified libpas structure:

+-thread_local_cache (per thread)--+     +-pas_heap (per heap)-----------------+
| deallocation_log[] (pending free)|     | segregated_heap                     |
| local_allocators[] (by index)    |     |   basic_size_directory_and_head     |--+
|   payload_end, remaining (bump)  |     | large_heap                          |  |
|   current_word, bits[] (1: free) |     |   free_heap (cartesian tree)        |--|-> free large ranges
|   object_size, page_ish          |     +-------------------------------------+  |
+----------------------------------+                                              |
                                                                                  v
+-pas_segregated_page--------------+  +-pas_segregated_size_directory (size class)-+
| object_size                      |  | first_view (inline view[0])                |--> exclusive_view -> page
| alloc_bits[] (1: used)           |<-| data -> full_alloc_bits (1: valid object)  |
+----------------------------------+  | base.data -> views[] (view[1], ...)        |--> exclusive_view -> page
                                      | next_for_heap                              |--> ...
                                      +--------------------------------------------+

* A free object of a size class is a bit set in full_alloc_bits but clear in the page alloc_bits.
* Large objects live in the large heap; its free ranges are kept in a cartesian tree.
* The local allocator bump region (payload_end-remaining .. payload_end) is memory not yet handed out.
* In the free bits mode, the free objects of the page of a local allocator are in current_word and bits[].

* Debug symbols are not needed. Use -c if the cache of the thread is not found.
* Walking all the caches and heaps, and the medium and JIT pages, needs the exported symbols of libpas,
  which remain in .dynsym even if stripped.
* Small and medium segregated pages are enumerated, but bitfit pages are not.
* Supported versions are WebKitGTK 2.50 - 2.54 and main (not 2.38 - 2.48).
* Supported on x86_64 and ARM64 only, as upstream (64-bit Linux uses libpas only on these).
```

## `mesh-heap-dump`

Mesh (as of November 2026) heap free-list viewer.

### Syntax

```text
usage: mesh-heap-dump [-h] [-hh] [--heap HEAP | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --heap HEAP         use a specific address for ThreadLocalHeap.
  -a, --all           dump ThreadLocalHeap of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists and free objects of empty miniheaps.
```

### Notes

```text
Simplified Mesh structure:

+-ThreadLocalHeap--------------+
| _shuffleVector[cl]           |    +-MiniHeap----+
|   _start[i]                  |    | _span       |---> span (objects of the size class)
|   _maxCount                  |    | _freelist   |---> MiniHeap <-> MiniHeap <-> ... (by MiniHeapID)
|   _off                       |    | _current    |
|   _objectSize                |    | _flags      |
|   _attachedMiniheaps[i]      |--->| _nextMeshed |
|   _list[_off:_maxCount]      |    | _bitmap     | (bit 0: free and not in _list)
|     {i, bit}                 |    +-------------+
| _current                     |
| _global                      |--+
| _next, _prev                 |  |
+------------------------------+  |
                                  v
+-GlobalHeap-------------------------+
| _arenaBegin                        |
| _mhAllocator._arena                |---> MiniHeap[0], MiniHeap[1], ... (indexed by MiniHeapID)
| _clean[span_class]                 |---> Span, Span, ... (free spans)
| _dirty[span_class]                 |---> Span, Span, ... (free spans not yet returned to the OS)
| _emptyFreelist[cl]                 |---> MiniHeap <-> MiniHeap <-> ... (no object is used)
| _partialFreelist[cl]               |---> MiniHeap <-> MiniHeap <-> ... (partly used, less than 80% since 158afda)
| _pendingPartialHead[cl]            |---> MiniHeap --> MiniHeap --> ... (by _pendingNext, 2025/12-)
| _fullList[cl]                      |---> MiniHeap <-> MiniHeap <-> ... (no object is free, -2024/07)
+------------------------------------+

* Allocation pops `_list[_off]` and the object is `_start[i] + bit * _objectSize`.
* When `_list` is exhausted, the free bits of the attached miniheaps are moved to `_list`.
* Since 6e3a6ec (2026/11/23), `_clean` and `_dirty` are indexed by [zone][span_class] (zone for THP mode).

* Supported versions are Mesh 07b83f6 (2020/03/11) - d2bed33 (2024/07/06) with 4KB pages,
  and cb40600 (2025/12/01) - 3957e05 (2026/11/23) with 4KB or 16KB pages. Mesh does not support 32-bit.
* `_fullList` (-2024/07) is displayed only with `-v`.
* Since 158afda (after cb40600), a detached miniheap 80% or more used is on no list, so it is not displayed.
* `--heap` selects only ThreadLocalHeap; GlobalHeap, which all threads share, is displayed entirely.
```

## `mimalloc-heap-dump`

mimalloc v1.6.1~ heap free-list viewer.

### Syntax

```text
usage: mimalloc-heap-dump [-h] [-hh] [-m MI_HEAP_MAIN] [-f] [-D] [--meta] [-n]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -m, --mi-heap-main MI_HEAP_MAIN
                        address of a mi_heap_t (default: the default heap of the thread, or the main heap).
  -f, --force-heuristic
                        use heuristic detection.
  -D, --dump-chunk      dump each block.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Simplified mimalloc structure:

+-mi_heap_t(_mi_heap_main / heap_main)-+
| ...                                  |
| next                                 |----> mi_heap_t --> ...
| pages_free_direct[] (~v3.1.x)        |------+
| pages[] (~v3.1.x)                    |------+
| theaps (v3.2.x~)                     |---+  |
+--------------------------------------+   |  |
                                           |  |
  +----------------------------------------+  |
  |                                           |
  v                                           |
+-mi_theap_t(v3.2.x~)------------------+      |
| heap                                 |      |
| ...                                  |      |
| tnext / hnext                        |      |
| pages_free_direct[]                  |------+
| pages[]                              |      |
+--------------------------------------+      |
                                              |
  +-------------------------------------------+
  |
  v
+-mi_page_t-------------+               +-block-+  +-block-+
| capacity              |       +------>| next  |->| next  |->...
| used                  |       |       +-------+  +-------+
| block_size/xblock_size|       |
| page_start (*)        |---+   |       [page blocks]
| keys[0]               |   |   |       +-block-+  +-block-+
| keys[1]               |   +---------->|       |  |       | ...
| free                  |-------+       +-------+  +-------+
| local_free            |-------+
| xthread_free          |       |       +-block-+  +-block-+
| xheap / theap / heap  |       +------>| next  |->| next  |->...
| next                  |               +-------+  +-------+
| prev                  |
+-----------------------+

* `page_start` exists since v1.8.4 and v2.1.4, except v3.4.0~v3.6.0.

* In a stripped binary, use `-m` if the heap is not found.
* Abandoned pages are not displayed: the pages of exited threads, most of the full pages (v3.x),
  and the pages of huge blocks (~v1.7.7, ~v2.0.7).
```

## `mozjemalloc-heap-dump`

mozjemalloc (Firefox 58~) arena/bin/run/large/huge viewer.

### Syntax

```text
usage: mozjemalloc-heap-dump [-h] [-hh] [-a ARENA] [-b BIN_INDEX] [-x ADDRESS] [-n] [-q] [-v] [--meta]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -a, --arena ARENA     dump only the specified arena_t.
  -b, --bin-index BIN_INDEX
                        dump only the specified bin (small size class).
  -x, --address ADDRESS
                        show the arena, run, region and state of this address.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet mode.
  -v, --verbose         also dump the state of each region and free runs.
  --meta                display offset information.
```

### Examples

```gdb
mozjemalloc-heap-dump                    # dump the bins, large and huge allocations of all arenas
mozjemalloc-heap-dump -b 3 -v            # dump bin[3] of all arenas with the state of each region
mozjemalloc-heap-dump -x 0x7ffff7615480  # show which region the address belongs to
```

### Notes

```text
Simplified mozjemalloc structure:

+-arena_t---------------------+       +-chunk (1MiB aligned)---------------------------+
| mBins[]                     |<------| arena_chunk_t                                  |
|  arena_bin_t                |       |  mArena                                        |
|   mCurrentRun (~Firefox133) |---+   |  mPageMap[] (bits of each page)                |
|   mNonFullRuns              |---+   |   small: run address | ALLOCATED               |
|   mSizeClass                |   |   |   large: size | LARGE | ALLOCATED (1st page)   |
|   mRunNumRegions            |   |   |   free : size (1st and last page)              |
|   mRunFirstRegionOffset     |   |   | run                                            |
| ...                         |   +-->|  arena_run_t                                   |
+-----------------------------+       |   mRunListElem (Firefox134~)                   |
                                      |   mBin, mNumFree, mRegionsMask[] (bit=1: free) |
                                      |  region[0], region[1], ...                     |
                                      | large allocation                               |
                                      | free pages                                     |
                                      +------------------------------------------------+

+-huge (static)-+    +-extent_node_t-+
| mRoot         |--->| mLinkByAddr   |--> extent_node_t, ...
+---------------+    | mAddr         |--> huge allocation (chunks)
                     | mSize         |
                     | mArena        |
                     +---------------+

* Firefox 58~133: mNonFullRuns is a tree of mPageMap[] entries in address order, and mCurrentRun is used first.
  Firefox 134~: mNonFullRuns is a list of arena_run_t, and its head is used first.
* Full runs are not linked from the bin.
* The region in a run is picked randomly since Firefox 78, so the next region is not predictable.
  In a content process, this is only for the arenas of ArrayBuffer and string buffers of JS, and the other arenas
  use the first free region.

* Full runs are also displayed as `full run`.
* Debug symbols are not needed. Arenas without chunks or huge allocations are not displayed.
* PHC may take its pages as a huge allocation; allocations of PHC in them are not displayed.
* Firefox 57 and older are not supported.
```

## `musl-heap-dump`

musl heap reusable chunks viewer (mallocng and the legacy malloc).

### Syntax

```text
usage: musl-heap-dump [-h] [-hh] [--malloc-context MALLOC_CONTEXT | --mal MAL] [-i IDX] [-n] [-v] [{ctx,unused,find}] [address]

positional arguments:
  {ctx,unused,find}     dump mode (default: unused).
  address               an address inside the mallocng slot to find.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --malloc-context MALLOC_CONTEXT
                        use a specific mallocng context address.
  --mal MAL             use a specific address of mal (the legacy malloc).
  -i, --active-idx IDX  the active index (mallocng, 0-47) or the bin index (the legacy malloc, 0-63) of dump target.
  -n, --no-pager        do not use the pager.
  -v, --verbose         also dump slots in groups with a single freed slot, or empty bins (the legacy malloc).
```

### Notes

```text
Supports mallocng (1.2.1~) and the legacy malloc (0.5.0~1.2.0, or 1.2.1~ built with --with-malloc=oldmalloc).
Without the symbols, __malloc_context and mal are searched for in .data and .bss of the modules.
Specify --malloc-context or --mal if they are not found.
By default, the unused mode lists only the groups on active[0..47]; individually mapped large allocations
are not enumerated.
find ADDRESS shows the innermost slot containing ADDRESS (the start, the user address, or any address inside).
Find can also locate full groups and individually mapped large allocations.
Only free chunks on bins[0..63] of the legacy malloc are listed.
A static binary that does not use free() has only __simple_malloc of musl, which has no free-list to dump.

Simplified musl mallocng structure:

+-malloc_context------+
| ...                 |
| active[0] ----------|----+
| active[1]           |    |
| ...                 |    |
| active[47]          |    |
| free_meta_head      |    |
| avail_meta          |    |
| meta_area_head      |    |
| meta_area_tail      |    |
+---------------------+    |
                           v
                 +-meta-------------+      +-meta-------------+
                 | avail_mask       |      | avail_mask       |
                 | freed_mask       |      | freed_mask       |
                 | sizeclass        |      | sizeclass        |
                 | last_idx         |      | last_idx         |
                 | freeable         |      | freeable         |
                 | maplen           |      | maplen           |
        ...<---->| prev / next      |<---->| prev / next      |<---->...
                 | mem              |--+   | mem              |--+
                 +------------------+  |   +------------------+  |
                                       v                         v
                              +-group-------------+      +-group-------------+
                              | meta              |      | meta              |
                              | active_idx        |      | active_idx        |
                              | pad               |      | pad               |
                              | storage[]         |      | storage[]         |
                              |  chunk[0]         |      |  chunk[0]         |
                              |  chunk[1]         |      |  chunk[1]         |
                              |  chunk[2]         |      |  chunk[2]         |
                              |  ...              |      |  ...              |
                              +-------------------+      +-------------------+

Simplified musl legacy malloc structure:

+-mal---------------+
| brk (~1.1.10)     |
| heap (~1.1.10)    |    +-chunk--------------+      +-chunk--------------+
| binmap            |    | psize (0.7.11~)    |      | psize (0.7.11~)    |
| bins[0]           |    | csize              |      | csize              |
|   lock[2]         |    | next (user memory) |----->| next (user memory) |----> fake chunk of bins[0]
|   head            |--->| prev               |<-----| prev               |
|   tail            |    +--------------------+      +--------------------+
| bins[1]           |
| ...               |
| bins[63]          |
+-------------------+

* A chunk pointer is &psize, or &csize until 0.7.10. The fake chunk of a bin overlaps the bin so that
  fake->next is head and fake->prev is tail, and a chunk in a bin links to it at both ends of the list.
```

## `newlib-heap-dump`

newlib heap free-list viewer (the default malloc and the nano malloc).

### Syntax

```text
usage: newlib-heap-dump [-h] [-hh] [--av AV | --free-list FREE_LIST] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --av AV               use a specific address for __malloc_av_.
  --free-list FREE_LIST
                        use a specific address for __malloc_free_list (the nano malloc).
  -n, --no-pager        do not use the pager.
  -v, --verbose         display also empty bins.
```

### Notes

```text
Simplified newlib malloc structure:

+-__malloc_av_------------------+         +-chunk-----+   +-chunk-----+
| [0]            (unused)       |         | prev_size |   | prev_size |
| [1]            binblocks      |         | size      |   | size      |
| [2]            top            |    +--->| fd        |-->| fd        |-->bins[i]
| [3]            (unused)       |    |    | bk        |<--| bk        |
| [2*i+2,2*i+3]  bins[i] fd, bk |----+    +-----------+   +-----------+
+-------------------------------+

Simplified newlib-nano malloc structure:

+-__malloc_free_list-+     +-chunk-+   +-chunk-+
| head               |---->| size  |   | size  |
+--------------------+     | next  |-->| next  |--> NULL
                           +-------+   +-------+

* bins[i] is the fake chunk at &__malloc_av_[2*i], and an empty bin points to itself.
  bins[1] is last_remainder, which holds the remainder of the last split. top is the last chunk of the heap.
* Free chunks smaller than 0x200 bytes are in bins by exact size, and the larger ones are sorted by size.
* The free list of the nano malloc is sorted by address, and adjacent free chunks are merged.

* newlib uses a malloc based on dlmalloc 2.6.4, or the nano malloc if built with --enable-newlib-nano-malloc.
* Addresses are of chunks. malloc() returns the chunk + 2 words, or the chunk + 1 word (8-byte aligned) on nano.
* Symbols and the ELF are not needed (also bare-metal). If `__malloc_av_` or `__malloc_free_list` is not found,
  use `--av` or `--free-list`.
```

## `obmalloc-heap-dump`

obmalloc (pymalloc, the small object allocator of CPython) heap viewer.

### Syntax

```text
usage: obmalloc-heap-dump [-h] [-hh] [--usedpools USEDPOOLS] [-n] [-v] [--meta]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --usedpools USEDPOOLS
                        dump only the specified usedpools (e.g. interp->obmalloc->pools.used, or &interp->obmalloc.pools.used on 3.12).
  -n, --no-pager        do not use the pager.
  -v, --verbose         also dump empty size classes and the carved pools of each arena.
  --meta                display offset information.
```

### Examples

```gdb
obmalloc-heap-dump                             # dump the arenas and the used pools with their free blocks
obmalloc-heap-dump -v                          # also dump the carved pools of each arena
obmalloc-heap-dump --usedpools 0x5555559e64e0  # dump only the specified usedpools
```

### Notes

```text
Simplified obmalloc structure:

+-usedpools[2*classes]-+     +-pool_header (POOL_SIZE aligned)-+
| [2*i]   nextpool     |---->| ref.count (allocated blocks)    |     +-block-+   +-block-+
| [2*i+1] prevpool     |     | freeblock                       |---->| next  |-->| next  |--> NULL
+----------------------+     | nextpool                        |--+  +-------+   +-------+
                             | prevpool                        |  |
                             | arenaindex, szidx               |  |  +-pool_header-+
                             | nextoffset, maxnextoffset       |  +->| nextpool    |--> ... --> the fake pool
                             | blocks of the size class        |     | ...         |
                             +---------------------------------+     +-------------+

+-arenas[maxarenas]----+
| address              |
| pool_address         |
| nfreepools           |
| ntotalpools          |     +-pool_header-+   +-pool_header-+
| freepools            |---->| nextpool    |-->| nextpool    |--> NULL
| nextarena, prevarena |     | ...         |   | ...         |
+----------------------+     +-------------+   +-------------+

* A small request (up to 512 bytes, 256 bytes in old versions) is a block of a size class, ALIGNMENT bytes apart.
* A pool (4KiB, 16KiB on 64-bit 3.10~) has blocks of a class, and an arena (256KiB, 1MiB on 64-bit 3.10~,
  2MiB with PYMALLOC_USE_HUGEPAGES) has pools. Pools are carved from the arena in order up to pool_address.
* usedpools[2*i] links the pools of class i with free blocks, circularly through the fake pool 2 words before it.
  A full pool is unlinked from it, and an empty pool is linked to freepools of its arena.
* The blocks from nextoffset to maxnextoffset have never been used, and are not linked to freeblock.

* Debug symbols are not needed.
* Isolated subinterpreters (3.12~) have their own obmalloc on the heap. Use --usedpools for them.
* An `unlinked` pool of -v has free blocks, but is in no list (e.g., after a corrupted entry).
* The free-threaded build (3.13~), PYTHONMALLOC=malloc, PYTHONMALLOC=mimalloc (3.13~) and --without-pymalloc
  do not use obmalloc.
```

## `rpmalloc-heap-dump`

rpmalloc heap free-list viewer.

### Syntax

```text
usage: rpmalloc-heap-dump [-h] [-hh] [--heap HEAP | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --heap HEAP         use a specific address for heap_t.
  -a, --all           dump heap_t of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists.
```

### Notes

```text
Simplified rpmalloc v1.4.x structure:

+-heap_t(_memory_thread_heap)-+         +-block-+   +-block-+
| owner_thread                |    +--->| next  |-->| next  |-->NULL
| size_class[cl]              |    |    +-------+   +-------+
|   free_list                 |----+
|   partial_span              |-------->span_t <-> span_t <-> ...
|   cache                     |-------->span_t (free span)
| span_cache.span[]           |-------->span_t, span_t, ... (free spans)
| span_free_deferred          |-------->span_t --> span_t --> ... (freed by other threads)
| span_reserve                |-------->span_t (mapped but unused spans)
| span_large_cache[i].span[]  |-------->span_t, span_t, ... (free spans of i+2 spans)
+-----------------------------+

+-span_t (64KiB aligned)-+         +-block-+   +-block-+
| free_list              |-------->| next  |-->| next  |-->NULL
| block_count            |         +-------+   +-------+
| size_class             |
| free_list_limit        |         +-block-+   +-block-+
| used_count             |    +--->| next  |-->| next  |-->NULL
| free_list_deferred     |----+    +-------+   +-------+
| list_size              |
| block_size             |
| span_count             |
| heap, next, prev       |
+------------------------+
| blocks                 |
+------------------------+

Simplified rpmalloc v2.0.x structure:

+-heap_t(global_thread_heap)-+         +-block-+   +-block-+
| owner_thread               |    +--->| next  |-->| next  |-->NULL
| local_free[cl]             |----+    +-------+   +-------+
| page_available[cl]         |-------->page_t <-> page_t <-> ...
| page_free[type]            |-------->page_t --> page_t --> ... (free pages)
| thread_free[type]          |-------->block --> block --> ... (freed by other threads)
| span_partial[type]         |-------->span_t (has uninitialized pages)
| span_used[type]            |-------->span_t --> span_t --> ...
+----------------------------+

+-span_t (256MiB aligned)-+    +-page_t------------+         +-block-+   +-block-+
| page_t (page 0)         |    | size_class        |    +--->| next  |-->| next  |-->NULL
| heap                    |    | block_size        |    |    +-------+   +-------+
| page_address_mask       |    | block_count       |    |
| page_initialized        |    | block_initialized |    |    +-block-+   +-block-+
| page_count              |    | block_used        |    | +->| next  |-->| next  |-->NULL
| page_size               |    | local_free_count  |    | |  +-------+   +-------+
| next                    |    | local_free        |----+ |
+-------------------------+    | heap, next, prev  |      |
| page 1                  |    | thread_free       |------+ (block index | count << 32)
| ...                     |    +-------------------+
+-------------------------+    | blocks            |
                               +-------------------+

* v1: allocation pops `size_class[cl].free_list`, then takes the free list of the first partial span.
* v1: `free_list_deferred` holds blocks freed by other threads, and `list_size` is its length.
* v2: allocation pops `local_free[cl]`, then takes `local_free` of the first available page.
* v2: blocks freed by other threads go to `thread_free` of the page, or of the heap if the page is full.

* Use `--heap` if `heap_t` of the thread is not found, e.g., when it is corrupted.
* Heaps of exited threads are not displayed.
* v1: `heap_t` does not link a span whose blocks are all allocated (only counted in `full_span_count`),
  so the blocks in it freed by other threads are not displayed.
* The global caches (`_memory_span_cache` and `_memory_global_reserve` of v1, `global_huge_cache` of v2)
  are displayed only with symbols.
* Supported versions are v1.4.1-v1.4.5 and v2.0.0-v2.0.1 with the default build configuration.
```

## `scalloc-heap-dump`

scalloc heap free-list viewer (x64 only).

### Syntax

```text
usage: scalloc-heap-dump [-h] [-hh] [--object_space OBJECT_SPACE] [-n]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --object_space OBJECT_SPACE
                        use a specific address for object_space.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Simplified scalloc structure:

+-Arena(object_space)-+
| name_               |--->"object"
| start_              |------+
| end_                |------|---->Span[N]
| len_                |      |
| current_            |------|---->Span[i]
+---------------------+      |
                             |
  +--------------------------+
  v
+-Span[0]-------------+  (+0x200000)   +-Span[1]-------------+  (+0x200000) ...
| span_link_          |                | span_link_          |
| owner_              |                | owner_              |
| epoch_              |                | epoch_              |
| size_class_         |                | size_class_         |
| local_free_list_    |-----+          | local_free_list_    |-----+
| remote_free_list_   |--+  |          | remote_free_list_   |--+  |
+---------------------+  |  |          +---------------------+  |  |
                         |  |                                   |  |
   +---------------------+  |             +---------------------+  |
   |                        |             |                        |
   |  +---------------------+             |  +---------------------+
   |  |                                   |  |
   |  |  +-object-+   +-object-+          |  |  +-object-+   +-object-+
   |  +->| next   |-->| next   |-->...    |  +->| next   |-->| next   |-->...
   |     +--------+   +--------+          |     +--------+   +--------+
   |                                      |
   |     +-object-+   +-object-+          |     +-object-+   +-object-+
   +---->| next   |-->| next   |-->...    +---->| next   |-->| next   |-->...
         +--------+   +--------+                +--------+   +--------+

* `local_free_list_.list_` points to the local free-list.
* `local_free_list_.bump_pointer_` points to the next unused object area (top).
* `remote_free_list_.top_` is a 48-bit pointer (bit 47 sign-extended) tagged with the length in the upper 16 bits.
* `owner_` is a 48-bit pointer to the owner's core tagged with the scalloc thread id in the upper 16 bits.
* `epoch_` has the hot, full (completely free) and reuse bits; a span without them is floating.

* Spans in `span_pool` (needs the symbol) are shown without their stale free-lists.
* `(object: A + N)` is a freed object of posix_memalign() etc., and a later malloc() returns the same address.
* Without debug types, the upstream x86-64 layout is assumed.
```

## `scudo-heap-dump`

Scudo (the standalone allocator of LLVM) heap free-list viewer.

### Syntax

```text
usage: scudo-heap-dump [-h] [-hh] [-a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -a, --all           dump the local caches of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists.
```

### Notes

```text
Simplified Scudo structure (64-bit):

+-TSD (thread_local or shared)-+
| Cache                        |
|   PerClassArray[ClassId]     |
|     Count, MaxCount          |
|     ClassSize                |
|     Chunks[Count]            |---> free block (the last one is used first)
|   Stats                      |
|   Allocator                  |--+
+------------------------------+  |
                                  |
+-Allocator (static)------------+ |
| Cookie                        | |
| Stats                         | |
| Primary                       |<+
|   RegionInfoArray[ClassId]    |   +-BatchGroup----------+   +-Batch---------+
|     RegionBeg                 |   | Next                |   | Next          |---> Batch ...
|     FreeList (BlockList)      |-->| CompactPtrGroupBase |   | Count         |
|     MappedUser, AllocatedUser |   | Batches             |-->| Blocks[Count] |---> free block
| Secondary                     |   +---------------------+   +---------------+
|   Cache.Entries[]             |---> cached large block (CommitBase, CommitSize, BlockBegin)
| Quarantine                    |
| TSDRegistry                   |
+-------------------------------+

* The blocks of each size class are carved from its region (64-bit), or from PossibleRegions (32-bit).
* When Count reaches MaxCount, half of Chunks are moved to the free list of the primary as a batch.
  Before LLVM 16, the free list is a list of TransferBatch.
* On 64-bit, a block in Chunks and Blocks is (block - RegionBeg) >> CompactPtrScale since LLVM 17,
  or since LLVM 13 with u32 CompactPtrT (e.g., AndroidConfig).

* malloc() returns the block + 0x10 (64-bit) or + 0x8 (32-bit), just after the chunk header.
* The quarantine (disabled by default) is not displayed.
* Symbols are not needed. -a also dumps TSDs[] that no thread uses now, and FallbackTSD, which has the blocks
  freed by the threads that never allocate.
* Supported versions are LLVM 11 to 23 and main (2026/12). Officially, Scudo supports x86 and x86_64,
  ARM32, ARM64, MIPS32, MIPS64 and PPC64 (LLVM 13~), LoongArch64 (LLVM 16~), RISC-V64 (LLVM 17~)
  and S390X (LLVM 22~).
```

## `sfmalloc-heap-dump`

SFMalloc heap free-list viewer (x64 only).

### Syntax

```text
usage: sfmalloc-heap-dump [-h] [-hh] [--tlh TLH | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --tlh TLH           use a specific address for l_tlh.
  -a, --all           dump l_tlh of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists.
```

### Notes

```text
Simplified SFMalloc structure:

+-tlh_t(l_tlh)-------------+         +-block-+   +-block-+
| blk_list[cl]             |    +--->| next  |-->| next  |-->NULL
|   free_blk_list          |----+    +-------+   +-------+
|   ptr_to_unused          |-------->[unused blocks]
|   cnt_free, cnt_unused   |
|   pbh_list               |-------->pbh_t <-> pbh_t <-> ...
| free_pb_list[pages-1]    |-------->pbh_t <-> pbh_t <-> ... (free page blocks)
| sp_list                  |-------->sph_t <-> sph_t <-> ...
| hazard_ptr               |
| pb_cache.block[way].data |-------->page block --> page block --> NULL
| thread_id                |
+--------------------------+

+-superpage------------------------------------------+
| page 0     : sph_t | pbh_t[1] | ... | pbh_t[63]    |
| page 1..63 : page blocks (pbh_t[i] covers page i~) |
+----------------------------------------------------+

+-sph_t--------------+       +-pbh_t--------------+        +-block-+   +-block-+
| next, prev         |       | next, prev         |   +--->| next  |-->| next  |-->NULL
| start_page         |       | start_page, length |   |    +-------+   +-------+
| omark.owner_id     |       | index, sizeclass   |   |
| remote_pb_list     |--+    | status             |   |    +-block-+   +-block-+
+--------------------+  |    | free_list          |---+ +->| next  |-->| next  |-->NULL
                        |    | unallocated        |     |  +-------+   +-------+
                        |    | remote_list.head   |-----+ (block index)
                        |    +--------------------+
                        |
                        +--->page block --> page block --> NULL

* `free_pb_list[i]` holds free page blocks of i+1 pages.
* Allocation pops `free_blk_list` first, then advances `ptr_to_unused`, then refills from `pbh_list`.
* For classes up to 0x20 bytes, advancing `ptr_to_unused` splits a whole cache line,
  so `free_blk_list` also has blocks that were never allocated.
* `remote_list` holds blocks freed by other threads if the page block is `AGAINST_FALSE_SHARING`
  (the size is not a multiple of 0x40); its head is a block index in the page block.
  Otherwise, blocks freed by other threads go to `free_blk_list` of the freeing thread, and they move to
  `remote_list` when `free_blk_list` is full (as many as the blocks of a page block) or the thread exits.
* `pb_cache` keeps up to two freed page blocks for each page count (larger than 0x8000 bytes).
* A freed page block goes to `pb_cache` of the freeing thread first. If the owner of the superpage is
  another thread, it is linked to `remote_pb_list` when it is evicted or its way is full.
* A superpage whose pages are all free moves from `sp_list` to the global `g_free_sp_list` (or is unmapped if the
  list has twice as many superpages as the threads), and a new superpage is taken from the head of the list.

* Use `--tlh` if `l_tlh` of the thread is not found, e.g., when it is corrupted.
* Superpages of exited threads are not displayed.
* `g_free_sp_list` is displayed only with symbols.
* Only the upstream x86_64 build with the default sf_malloc_ctrl.h is supported.
```

## `snmalloc-heap-dump`

snmalloc v0.7.2~ heap free-list viewer.

### Syntax

```text
usage: snmalloc-heap-dump [-h] [-hh] [-a] [-l] [-r] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -a, --all           dump all thread_allocs.
  -l, --laden         dump laden (large or inactive slabs).
  -r, --remote        dump remote_alloc message queue.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty freelists and the entries omitted as `...`.
```

### Notes

```text
Simplified snmalloc structure:

+-Alloc (ThreadAlloc::alloc)-+
| small_fast_free_lists[43]  |    +-free chunk-+   +-free chunk-+
|  [0]                       |--->| next       |-->| next       |-->NULL
|  [1]                       |    +------------+   +------------+
|  ...                       |
| ...                        |    +-SlabMetadataCache-+   +-SeqSet----+   +-BackendSlabMetadata-+
| alloc_classes[43]          | +->| available         |-->| head.next |-->| node.next           |-->...
|  [0]                       |-+  | unused            |   | head.prev |   | node.prev           |
|  [1]                       |    | length            |   +-----------+   | free_queue.head     |-+  +-free chunk-+
|  ...                       |    +-------------------+                   | free_queue.end      | +->| next       |-->NULL
| laden                      |-+                                          | ...                 |    +------------+
| ...                        | +->SeqSet (same structure as above)        +---------------------+
| remote_alloc               |
|   list                     |    +-RemoteMessage-+   +-RemoteMessage-+
|     front                  |--->| next          |-->| next          |-->...
| ...                        |    +---------------+   +---------------+
+----------------------------+

This command dumps the following four categories:
- small_fast_free_lists: Free list per small size class (fast path).
- alloc_classes: Per size class list of active slabs.
- laden: The set of all slabs and large allocations from this allocator that are full or almost full.
- remote_alloc: Message queue for allocations being returned to this allocator.
    - Entries are message links; batched objects are not expanded. The queue retains its tail.
```

## `ssmalloc-heap-dump`

SSMalloc heap free-list viewer (x64 only).

### Syntax

```text
usage: ssmalloc-heap-dump [-h] [-hh] [--local_heap LOCAL_HEAP | -a | --global-only] [--global_pool GLOBAL_POOL] [-g] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --local_heap LOCAL_HEAP
                        use a specific address for local_heap.
  --global_pool GLOBAL_POOL
                        use a specific address for global_pool (implies -g).
  -a, --all             dump all local_heaps.
  -g, --global          dump global_pool queues.
  --global-only         dump only global_pool queues without inspecting TLS.
  -n, --no-pager        do not use the pager.
  -v, --verbose         display also empty freelists and the entries omitted as `...`.
```

### Notes

```text
Simplified SSMalloc structure:

+-lheap_t(local heap)------------------+
| free_head (completely free dchunks)  |------> dchunk_t --> dchunk_t --> ...
| foreground[] (active dchunk)         |---+
| background[] (non-full dchunks)      |<--|--> dchunk_t <-> dchunk_t <-> ...
| block_bufs[] (remote-free buffer)    |   |
| need_gc[] (remote-free dchunks)      |   |
+--------------------------------------+   |
                                           |
  +----------------------------------------+
  |
  v                                    [local free objects]
+-dchunk_t-------------+               +-object-+  +-object-+
| ...                  |       +------>| next   |->| next   |->...
| size_cls             |       |       +--------+  +--------+
| ...                  |       |
| free_head            |-------+       [unused / bump area]
| block_size           |               +-object-+  +-object-+
| free_mem             |-------------->|        |  |        |...
| remote_free_head     |-------+       +--------+  +--------+
+----------------------+       |
                               |       [remote free objects]
                               |       +-object-+  +-object-+
                               +------>| next   |->| next   |->...
                                       +--------+  +--------+

* `local_heap` is the per-thread entry point.
* `lheap_t.free_head` is a list of completely free dchunks kept by the local heap.
* `lheap_t.foreground[size_cls]` points to the active `dchunk_t` for that size class.
* `lheap_t.background[size_cls]` is a doubly linked list of non-full dchunks.
* `dchunk_t.free_head` is a list of locally freed objects.
* An object freed by another thread is first kept in `lheap_t.block_bufs[]` of the freeing thread. It moves to
  `dchunk_t.remote_free_head` (the upper 16 bits are the count) later, e.g., when another dchunk takes the buffer,
  and the dchunk is linked to `lheap_t.need_gc[size_cls]` of its owner.
* Allocation from a `dchunk_t` pops `free_head` first; if it is empty, allocation advances `free_mem`.
```

## `streamflow-heap-dump`

StreamFlow heap free-list viewer (x64/x86/PPC64 only).

### Syntax

```text
usage: streamflow-heap-dump [-h] [-hh] [--heap HEAP | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --heap HEAP         use a specific address for local_heap.
  -a, --all           dump local_heap of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists.
```

### Notes

```text
Simplified StreamFlow structure:

+-local_heap[cl] (TLS)-----------+
| active_pageblocks (head, tail) |-------->pageblock <-> pageblock <-> ...
+--------------------------------+
+-local_inactive_pageblocks[i]---+
| queue, count (TLS)             |-------->pageblock --> pageblock --> ... (completely free)
+--------------------------------+
+-global_partial_pageblocks[cl]--+
| queue.both.top, count          |-------->pageblock --> pageblock --> ... (left by exited threads)
+--------------------------------+
+-superpage_list-----------------+
| head, tail                     |-------->superpage <-> superpage <-> ...
+--------------------------------+

+-pageblock (0x1000 aligned)-+         +-object-+   +-object-+
| sph                        |    +--->| next   |-->| next   |-->0
| next, prev                 |    |    +--------+   +--------+
| freed                      |----+ (1-based object index)
| unallocated                |-------->[unused objects]
| owning_heap                |
| object_size                |         +-object-+   +-object-+
| num_free_objects           |    +--->| next   |-->| next   |-->0
| mem_pool_size              |    |    +--------+   +--------+
| owning_thread              |    |
| garbage_head (next, count) |----+ (freed by other threads)
| mem_pool                   |
+----------------------------+
| objects                    |
+----------------------------+

+-superpage (0x400 aligned)-+         +-chunk-+   +-chunk-+
| page_pool                 |    +--->| next  |-->| next  |-->NULL
| next, prev                |    |    | prev  |<--| prev  |
| buddy[order].free_list    |----+    +-------+   +-------+
| largest_free_order        |
+---------------------------+

* Allocation pops `freed` of the first pageblock, then advances `unallocated`.
* `garbage_head` is moved to `freed` when no free object is left.
* Objects larger than 0x40c0 bytes come from the buddy system of superpages, or mmap if larger than a superpage.
* `queue.both.top` keeps only 46 bits, so StreamFlow itself truncates pageblocks above 0x400000000000.

* Use `--heap` if `local_heap` of the thread is not found.
* Full pageblocks of exited threads are not displayed.
* The NUMA build has superpage_list for each thread (`-a` shows all), and global_partial_pageblocks needs the symbol.
* The HEADERS build prepends a sizeof(void*) header to each object, and malloc() returns the address after it.
* Supported architectures are x86, x86_64 and PPC64, as upstream.
```

## `supermalloc-heap-dump`

SuperMalloc heap free-list viewer (x64 only).

### Syntax

```text
usage: supermalloc-heap-dump [-h] [-hh] [--cache CACHE | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --cache CACHE       use a specific address for cache_for_thread.
  -a, --all           dump cache_for_thread of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists, stale lists of global_cache, and full and uncommitted folios.
```

### Notes

```text
Simplified SuperMalloc structure:

+-cache_for_thread (TLS)-+  +-cache_for_cpu[cpu]-+  +-global_cache.gb[bin]-+
| cb[bin].co[2]          |  | cb[bin].co[2]      |  | n_nonempty_caches    |
|   bytecount            |  |   bytecount        |  | co[8]                |
|   head, tail           |  |   head, tail       |  |   bytecount          |
+------------------------+  +--------------------+  |   head, tail         |
                                                    +----------------------+
   +-object-+   +-object-+
-->| next   |-->| next   |-->NULL
   +--------+   +--------+

+-dsbi--------------------------+         +-per_folio (in chunk header)-+
| lists.b[offset(bin) + nfree]  |-------->| next, prev                  |<->per_folio<->...
| fullest_offset[bin]           |         | inuse_bitmap[32]            |
+-------------------------------+         +-----------------------------+

+-free_large_objects[bin - 40]-+         +-chunk (2MiB aligned)----------+
| head                         |-------->| cell[] (next or footprint)    |
+------------------------------+         | objects[]                     |
                                         +-------------------------------+

+-free_chunks[k]-+       +-chunk_infos[chunk number]-+
| chunk number   |------>| next chunk number         |-->...
+----------------+       +---------------------------+

* Allocation pops cache_for_thread first, then cache_for_cpu of the current CPU, then global_cache.
* When the caches are empty, small objects come from the fullest folio, and large ones from free_large_objects.
* Frees fill the caches in the same order, and only the overflow returns to folios or free_large_objects.
* The last list of dsbi holds empty folios released by madvise().
* Objects larger than 0xff000 bytes use whole chunks. Free ones are linked to free_chunks[log2(chunks)].

* malloc() of large and huge objects returns the object (or the chunk) + a random multiple of 0x40 within a page.
* Without symbols, empty caches are not displayed. Use `--cache` if cache_for_thread is not found.
* Supported version is the latest commit (2017/10/25) on x86_64 only, as upstream.
```

## `tbbmalloc-heap-dump`

oneTBB scalable allocator (tbbmalloc) free-list viewer.

### Syntax

```text
usage: tbbmalloc-heap-dump [-h] [-hh] [--tls TLS | -a] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --tls TLS           use a specific address for TLSData.
  -a, --all           dump TLSData of all threads.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty lists.
```

### Notes

```text
Simplified tbbmalloc structure:

+-TLSData------------+       +-Block (16KiB aligned)-+         +-object-+   +-object-+
| next, prev         |       | publicFreeList        |-------->| next   |-->| next   |-->NULL or 0x1
| memPool            |       | nextPrivatizable      |         +--------+   +--------+
| bin[i]             |       | poolPtr               |
|   activeBlk        |------>+-----------------------+
|   mailbox          |--+    | next, previous        |<------->Block <-> Block <-> ...
| freeSlabBlocks     |  |    | bumpPtr               |         +-object-+   +-object-+
|   head             |  |    | freeList              |-------->| next   |-->| next   |-->NULL
| lloc               |  |    | tlsPtr, ownerTid      |         +--------+   +--------+
|   head             |  |    | allocatedCount        |
+--------------------+  |    | objectSize, isFull    |
                        |    +-----------------------+
                        |    | objects               |
                        |    +-----------------------+
                        +--->Block --> Block --> ... (blocks that have publicFreeList)

+-MemoryPool (default pool)-----------------+
| next, prev                                |-->MemoryPool <-> MemoryPool <-> ... (pools of rml::pool_create)
| extMemPool.backend.freeLargeBlockBins[i]  |-->FreeBlock <-> FreeBlock <-> ...
| extMemPool.backend.freeSlabAlignedBins[i] |-->FreeBlock <-> FreeBlock <-> ...
| extMemPool.loc.hugeCache.bin[i].first     |-->LargeMemoryBlock <-> LargeMemoryBlock <-> ...
| extMemPool.loc.largeCache.bin[i].first    |-->LargeMemoryBlock <-> LargeMemoryBlock <-> ...
| extMemPool.allLocalCaches.head            |-->TLSData <-> TLSData <-> ...
| extMemPool.orphanedBlocks.bins[i].top     |-->Block --> Block --> ... (blocks of exited threads)
| bootStrapBlocks.bootStrapObjectList       |-->TLSData --> TLSData --> ... (freed TLSData)
+-------------------------------------------+

* Allocation pops `freeList` of the active block, moves `bumpPtr` down, then tries the previous blocks.
* Next, a block in `mailbox` takes its `publicFreeList`, then an orphaned block or a free slab block is used.
* `publicFreeList` holds objects freed by other threads. 0x1 terminates the list of an orphaned block.
* Freed large objects are cached in `lloc` first, then in `loc` (except the first one of each size).

* Symbols are not needed. Use `--tls` if TLSData of the thread is not found, e.g., when it is corrupted.
* Empty bins of `loc` and the backend are not displayed even with `-v`.
* The pools linked after the default pool are also displayed. Use `--tls` for their TLSData in `allLocalCaches`.
* Supported versions are TBB 4.4.6 (4.4.1 on 32-bit) - oneTBB 2023.2.0 and the master (2026/12).
```

## `tcmalloc-heap-dump`

tcmalloc (google-perftools/gperftools) free-list viewer.

### Syntax

```text
usage: tcmalloc-heap-dump [-h] [-hh] [-c] [-f] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -c, --central         show central cache instead of thread caches.
  -f, --force-heuristic
                        use heuristic address detection.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet mode.
```

### Examples

```gdb
tcmalloc-heap-dump            # print freelist of thread cache for all threads
tcmalloc-heap-dump --central  # print freelist of central cache
```

### Notes

```text
Debug types and symbols are not needed.
Google's separate google/tcmalloc allocator is not supported.
`--central` shows the transfer caches and the free objects of the nonempty spans.

Simplified tcmalloc/gperftools heap structure:

Static Area (Central Cache)
+------------------------------+
| Static::sizemap_             |
|  class_to_size_[class]       |
+------------------------------+
| Static::central_cache_[N]    |
|  CentralFreeList[class]      |
|   empty_                     |
|   nonempty_                  |---> Span -> Span -> ... (Span::objects: free obj -> free obj -> NULL)
|   tc_slots_[slot].head       |---> free obj -> free obj -> NULL
|   used_slots_                |
+------------------------------+
| Static::pageheap_            |
+------------------------------+

Thread cache list
+----------------------------+  +-->+-ThreadCache---------+       +-ThreadCache---------+
| ThreadCache::thread_heaps_ |--+   | list_[N]            |    +->| list_[N]            |    +-> ...
+----------------------------+      |  FreeList::list_    |--+ |  |  FreeList::list_    |--+ |
                                    |  FreeList::length_  |  | |  |  FreeList::length_  |  | |
                                    |  FreeList::size_    |  | |  |  FreeList::size_    |  | |
                                    | next_               |----+  | next_               |----+
                                    | prev_               |  |    | prev_               |  |
                                    +---------------------+  |    +---------------------+  |
                                                             v                             v
                                                         free obj -> free obj -> NULL     ...

Versions up to 0.5 have no transfer cache.
Versions up to 0.99.2 name ThreadCache, central_cache_, thread_heaps_ and class_to_size_ as
TCMalloc_ThreadCache, central_cache, thread_heaps and class_to_size.
```

## `tlsf-heap-dump`

TLSF (Two-Level Segregated Fit) v2.2.0 (2006/06/30) ~ v2.4.6 (2009/09/10) free-list viewer.

### Syntax

```text
usage: tlsf-heap-dump [-h] [-hh] [--pool POOL] [-n] [-v]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --pool POOL         the address of a memory pool.
  -n, --no-pager      do not use the pager.
  -v, --verbose       display also empty slots.
```

### Notes

```text
Simplified TLSF structure:

+-TLSF_struct------+
| tlsf_signature   |
| lock             |
| used_size        |
| max_size         |     +-area_info_t-+    +-area_info_t-+
| area_head        |---->| end         | +->| end         |
| fl_bitmap        |     | next        |-+  | next        |->...
| sl_bitmap[]      |     +-------------+    +-------------+
| matrix[][]       |---+
+------------------+   |
                       | matrix[fl][sl]
                       |
                       +--->+-bhdr_t------+    +-bhdr_t------+
                            | prev_hdr    |    | prev_hdr    |
                            | size        |    | size        |
                       ...<-| prev        |<---| prev        |
                            | next        |--->| next        |->...
                            +-------------+    +-------------+

* `fl_bitmap` and `sl_bitmap[]` show which free-list classes are non-empty.
* `matrix[fl][sl]` points to a doubly linked free-list of `bhdr_t` chunks. Allocated chunks are not linked.
* `lock` (v2.3~) and `used_size`/`max_size` (v2.4.2~) are build options. v2.3.x always has `used_size` only.
* `area_head` exists since v2.4. v2.2.x is 32-bit only and aligns chunks to 4 bytes.

* Only free chunks are dumped.
```

## `zend-heap-dump`

Zend MM (the PHP allocator, PHP 7.0~) heap viewer.

### Syntax

```text
usage: zend-heap-dump [-h] [-hh] [--heap HEAP] [-n] [-v] [--meta]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --heap HEAP         dump only the specified zend_mm_heap (e.g. alloc_globals.mm_heap, or *(zend_mm_heap**)((char*)_tsrm_ls_cache+alloc_globals_offset) on ZTS of PHP 7.4 to 8.5).
  -n, --no-pager      do not use the pager.
  -v, --verbose       also dump empty bins and the page runs of each chunk.
  --meta              display offset information (taken from a found heap, since it depends on the PHP version).
```

### Examples

```gdb
zend-heap-dump                        # dump the free lists, chunks and huge blocks of all heaps
zend-heap-dump -v                     # also dump the page runs of each chunk
zend-heap-dump --heap 0x7ffff5600040  # dump only the specified heap
```

### Notes

```text
Simplified Zend MM structure:

+-zend_mm_chunk (2MiB aligned)------------+
| heap                                    |--+
| next, prev (list of chunks)             |  |
| heap_slot (zend_mm_heap, main chunk)    |<-+
|   size, peak                            |     +-free slot------+   +-free slot------+
|   shadow_key (PHP 8.4~)                 |     | next_free_slot |-->| next_free_slot |--> ...
|   free_slot[30] (by bin)                |---->| ...            |   | ...            |
|   real_size, real_peak, limit           |     | shadow (8.4~)  |   | shadow (8.4~)  |
|   huge_list                             |--+  +----------------+   +----------------+
|   main_chunk, cached_chunks             |  |
| free_map (1 bit for each page, 1: used) |  |  +-zend_mm_huge_list-+
| map[512] (4 bytes for each page)        |  +->| ptr               |--> huge block (2MiB aligned)
|   SRUN: bin (1st page of a small run)   |     | size              |
|   NRUN: bin and page offset             |     | next              |--> ...
|   LRUN: pages (1st page of a large run) |     +-------------------+
| page[1] .. page[511] (4KiB each)        |
+-----------------------------------------+

* Small sizes (up to 3072 bytes) are slots of 30 bins, and each run of a bin has 1 to 7 pages.
* Large sizes (up to 2MiB - 4KiB) are runs of pages, and huge sizes are mmapped and linked to huge_list.
* Free slots are linked only from free_slot[bin]; a run does not track its free slots.
* PHP 8.4~ keeps an encoded copy of next_free_slot (the shadow) at the end of each free slot.

* Each list stops at a corrupted entry with the reason, also when it does not match its shadow (PHP 8.4~).
* Debug symbols are not needed. PHP 7.0 to 8.6 are supported.
* With USE_ZEND_ALLOC=0, PHP uses the system malloc and there is nothing to dump.
```

## `zig-heap-dump`

Zig 0.11~ GeneralPurposeAllocator/DebugAllocator heap dumper.

### Syntax

```text
usage: zig-heap-dump [-h] [-hh] [--allocator ALLOCATOR] [-b BUCKET] [-i SIZE_CLASS] [-H] [-d] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --allocator ALLOCATOR
                        the allocator object, pointer, or address (GDB expression).
  -b, --bucket BUCKET   dump only the specified bucket address (repeatable).
  -i, --size-class SIZE_CLASS
                        dump only the specified size class index.
  -H, --force-heuristic
                        find allocators without debug symbols.
  -d, --dump            with per-object state and hexdump.
  -n, --no-pager        do not use the pager.
  -v, --verbose         display object states, empty size classes, and retained entries.
```

### Notes

```text
Simplified Zig heap structure:

+-allocator-----------+      +-BucketHeader--+
| buckets[size_class] |----->| links / page  |
| large_allocations   |--+   | counts        |
+---------------------+  |   +---------------+
                         |   | used bits     |
                         |   +---------------+
                         v
                   +-HashMap------+
                   | bytes.ptr    |----> large object
                   | bytes.len    |
                   +--------------+

* 0.11 uses circular lists, 0.12-0.13 use treaps, and 0.14 or later uses linked buckets.
* Freed slots are recorded in the bitmap, not in a free list.

* `--allocator` takes a concrete allocator, not a `mem.Allocator`.
* With debug symbols, the allocators only in the heap may be missed. Use --force-heuristic to find them.
* Slots never allocated are omitted.
* Retained freed large entries are shown with --verbose; their data is not read because it may be unmapped.
* --dump shows only the first 16 MiB of an object.
* Fully freed buckets kept by retain_metadata are shown with --verbose in 0.11-0.13, but not in 0.14 or later.
  Debug symbols are needed, and those of a global allocator of 0.11 are not found.
* --verbose also shows the requested sizes and the symbolized stack traces of the objects if they are kept.
* ArenaAllocator, FixedBufferAllocator, page_allocator, smp_allocator, and SafeAllocator (0.17+) are unsupported.
```

# 06-a. Qemu-system/KGDB Cooperation - Memory Map

## `kvmmap`

Print kernel memory map.

- Alias: `pagewalk-with-hints`

### Syntax

```text
usage: kvmmap [-h] [-U] [-i] [-v] [-n] [-q] [ADDRESS ...]

positional arguments:
  ADDRESS               filtering by specified address.

options:
  -h, --help            show this help message and exit
  -U, --exclude-user    exclude userland memory.
  -i, --include-aliased-pages
                        include aliased pages such as espfix stacks and KASAN shadow (heavy memory; x64/ARM64/LoongArch/RISCV64/s390x/PPC64 only).
  -v, --verbose         -v: also resolve buddy, slab, vDSO and zero pages. -vv: also full slabs and device physmem.
  -n, --no-pager        do not use the pager.
  -q, --quiet           quiet execution.
```

## `pagewalk`

The base command to dump page tables.

- Alias: `ptdump`, `pt`

### Syntax

```text
usage: pagewalk [-h] {x64,x86,arm,arm64,riscv,mips,ppc,s390x,loongarch,sparc} ...

options:
  -h, --help            show this help message and exit

command:
  {x64,x86,arm,arm64,riscv,mips,ppc,s390x,loongarch,sparc}
```

## `pagewalk arm`

Dump page tables for ARM32 Cortex-A PL1 or PL2.

- Alias: `pagewalk arm32`

### Syntax

```text
usage: pagewalk arm [-h] [-S | -s] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--optee] [--ttbr0 TTBR0] [--ttbcr TTBCR] [-D] [-c] [-n] [-q] [TARGET_PL]

positional arguments:
  TARGET_PL             target privilege level (default: PL2 in Hyp mode, otherwise PL1)

options:
  -h, --help            show this help message and exit
  -S                    start the walk from TTBRn_ELm_S.
  -s                    start the walk from TTBRn_ELm.
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --optee               show the secure world memory maps of OP-TEE.
  --ttbr0 TTBR0         use specified value as TTBR0.
  --ttbcr TTBCR         use specified value as TTBCR.
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk arm64`

Dump page tables for ARM64 Cortex-A (ARM v8.7 base).

- Alias: `pagewalk aarch64`

### Syntax

```text
usage: pagewalk arm64 [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--optee] [-0] [-1] [--only-VTTBR_EL2] [--ttbr0 TTBR0] [-i] [-D] [-c] [-n] [-q] [TARGET_EL]

positional arguments:
  TARGET_EL             target Exception Level. (default: EL selected by the options below, or current EL, or EL1 (EL2 of a VHE host) for EL0)

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --optee               show the secure world memory maps of OP-TEE.
  -0, --only-TTBR0_EL1  display only TTBR0_EL1. (selects EL1)
  -1, --only-TTBR1_EL1  display only TTBR1_EL1. (selects EL1)
  --only-VTTBR_EL2      display only VTTBR_EL2. (selects EL2)
  --ttbr0 TTBR0         use specified value as TTBR0_EL1. (selects EL1, or TTBR0_EL2 and EL2 of a VHE host)
  -i, --include-aliased-pages
                        include aliased pages such as KASAN shadow (heavy memory use).
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk loongarch`

Dump page tables for LoongArch 64.

- Alias: `pagewalk loongarch64`

### Syntax

```text
usage: pagewalk loongarch [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--pgdl PGDL] [-i] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --pgdl PGDL           use specified value as PGDL.
  -i, --include-aliased-pages
                        include aliased pages such as KASAN shadow (heavy memory use).
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk mips`

Dump Linux page tables for MIPS 32/64, whose layout is read from the TLB refill handler.

- Alias: `pagewalk mips32`, `pagewalk mips64`

### Syntax

```text
usage: pagewalk mips [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--pgd PGD] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --pgd PGD             use specified physical address as PGD.
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk ppc`

Dump page tables for PowerPC 32/64.

- Alias: `pagewalk ppc32`, `pagewalk ppc64`

### Syntax

```text
usage: pagewalk ppc [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--pgd PGD] [-i] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --pgd PGD             use specified physical address as PGD of Linux (mm->pgd - PAGE_OFFSET of the user).
  -i, --include-aliased-pages
                        include aliased pages such as KASAN shadow (heavy memory use).
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk riscv`

Dump page tables for RISC-V 32/64.

- Alias: `pagewalk riscv32`, `pagewalk riscv64`

### Syntax

```text
usage: pagewalk riscv [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--satp SATP] [--hgatp HGATP] [--gstage] [-i] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --satp SATP           use specified value as satp.
  --hgatp HGATP         use specified value as hgatp to walk satp as VS-stage (default: $hgatp if V=1, 0 for none).
  --gstage              show G-stage (guest-physical to host-physical) of hgatp instead of satp.
  -i, --include-aliased-pages
                        include aliased pages such as KASAN shadow (heavy memory use).
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk s390x`

Dump page tables for s390x.

- Alias: `pagewalk s390`

### Syntax

```text
usage: pagewalk s390x [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--asce ASCE] [-i] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --asce ASCE           walk only the specified ASCE as the user space.
  -i, --include-aliased-pages
                        include aliased pages such as KASAN shadow (heavy memory use).
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk sparc`

Dump page tables for SPARC 32 (SPARC Reference MMU).

- Alias: `pagewalk sparc32`

### Syntax

```text
usage: pagewalk sparc [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [--pgd PGD] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  --pgd PGD             use specified physical address as PGD (the level 3 table) instead of the current context.
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

## `pagewalk x64`

Dump page tables for x86/64.

- Alias: `pagewalk x86`

### Syntax

```text
usage: pagewalk x64 [-h] [-L] [-N] [-P] [-Q] [-f REGEX] [-v VADDR] [-p PADDR] [-t VADDR] [-i] [-U] [--cr3 CR3] [--cr4 CR4] [--ept] [--ept-levels {4,5}] [--eptp EPTP | --ncr3 N_CR3] [-D] [-c] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -L, --print-each-level
                        show all level page tables.
  -N, --no-merge        do not merge similar/consecutive addresses.
  -P, --sort-by-phys    sort by physical address.
  -Q, --simple          merge the maps adjacent in virtual address even if their physical addresses are not consecutive.
  -f, --filter REGEX    filter by REGEX pattern.
  -v, --vrange VADDR    filter by the maps that include the specified virtual address.
  -p, --prange PADDR    filter by the maps that include the specified physical address.
  -t, --trace VADDR     show all level page tables only associated with the specified address.
  -i, --include-aliased-pages
                        include aliased pages such as espfix stacks and KASAN shadow (heavy memory use; x64 only).
  -U, --user-pt         print userland page tables (for KPTI, x64 or PAE only, in kernel context).
  --cr3 CR3             use specified value as cr3.
  --cr4 CR4             use specified value as cr4 (with the 64-bit paging on qemu-system-x86_64, even for 32-bit).
  --ept                 parse cr3 as EPT (Extended Page Table).
  --ept-levels {4,5}    EPT walk length, independent of CR4.LA57 (default: bits 5:3 of EPTP, or 4).
  --eptp EPTP           walk cr3 of a nested guest, whose physical addresses are translated by this EPT (see `kkvm`).
  --ncr3 N_CR3          the same as --eptp, but by this NPT.
  -D, --disable-color   disable RWX colored output.
  -c, --use-cache       use previous result.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

# 06-b. Qemu-system/KGDB Cooperation - Register

## `cet`

Display Intel CET settings.

### Syntax

```text
usage: cet [-h]

options:
  -h, --help  show this help message and exit
```

## `gdtinfo`

Print GDT/LDT entries. If user-land, show sample entries.

### Syntax

```text
usage: gdtinfo [-h] [--only-gdt | --only-ldt] [--ldt-base ADDRESS] [--no-current] [-q] [-v] [-n]

options:
  -h, --help          show this help message and exit
  --only-gdt          show only GDT entries (qemu-system/VMware/KGDB only).
  --only-ldt          show only LDT entries (qemu-system/VMware/KGDB, or a process by modify_ldt).
  --ldt-base ADDRESS  supply a known full cached LDT base instead of inferring it from the GDT.
  --no-current        ignore the GDTR base, segment registers and GDT entries that differ by CPU or task (for kdiff).
  -q, --quiet         enable quiet mode.
  -v, --verbose       also display bit information of gdt entries.
  -n, --no-pager      do not use the pager.
```

### Notes

```text
This command is intended to dump the GDTR and LDTR when working with qemu-system or VMware.
When you're debugging a normal userland app, you can't read the GDTR or LDTR,
so this is just to show you an example of what information is stored there.
However, the segment registers show the correct (real) values.
Qiling framework has its own GDT, which is shown instead of the example.
KGDB can't read them either, so it shows the per-CPU `gdt_page` of Linux, and the LDT of
`current->active_mm` if the type information is loaded (e.g., `file vmlinux`).
The segment names follow Linux, and they are omitted if the TSS is not at the index used by Linux.
In long-mode compatibility code, QEMU may print only the low 32 bits of the cached LDT base.
The full LDT base is inferred from a matching GDT descriptor; it may differ from the CPU's cached value.
Use --ldt-base with a known full address to override this inference.
With --only-ldt, the LDT of a process is read by running modify_ldt in the inferior;
seccomp may block or terminate it.
```

## `idtinfo`

Print IDT entries. If user-land, show sample entries.

### Syntax

```text
usage: idtinfo [-h] [-q] [-v] [-n]

options:
  -h, --help      show this help message and exit
  -q, --quiet     enable quiet mode.
  -v, --verbose   also display bit information of idt entries.
  -n, --no-pager  do not use the pager.
```

### Notes

```text
This command is intended to dump the IDTR when working with qemu-system or VMware.
When you're debugging a normal userland app, you can't read the IDTR,
so this is just to show you an example of what information is stored there.
KGDB can't read it either, so it shows `idt_table` of Linux.
```

## `msr`

Read or write MSR value.

### Syntax

```text
usage: msr [-h] [-q] [MSR_NAME|MSR_CONST] [MSR_VALUE]

positional arguments:
  MSR_NAME|MSR_CONST  the MSR name or constant to read or write.
  MSR_VALUE           the MSR value to update.

options:
  -h, --help          show this help message and exit
  -q, --quiet         quiet mode.
```

### Examples

```gdb
msr                   # show frequently used MSRs
msr 0xc0000080        # read msr
msr MSR_EFER          # another valid format
msr 0xc0000080 0xd01  # write msr
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system.
```

## `qreg`

Get registers via qemu-monitor and show the detail of x64/x86 system registers.

### Syntax

```text
usage: qreg [-h] [-v] [-n]

options:
  -h, --help      show this help message and exit
  -v, --verbose   also display detailed bit information (x86/x64 only).
  -n, --no-pager  do not use the pager.
```

## `read-system-register-for-kgdb`

Read system register for kgdb / kdb.

### Syntax

```text
usage: read-system-register-for-kgdb [-h] (-l | REGISTER_NAME)

positional arguments:
  REGISTER_NAME  register name to read a value.

options:
  -h, --help     show this help message and exit
  -l, --list     show the register names of this architecture, and whether the instruction to read it is found.
```

### Examples

```gdb
read-system-register-for-kgdb cr0
read-system-register-for-kgdb TTBR0_EL1
```

## `read-system-register-for-qemu-arm`

Read system register for old qemu-system-arm.

### Syntax

```text
usage: read-system-register-for-qemu-arm [-h] (-l | REGISTER_NAME)

positional arguments:
  REGISTER_NAME  register name to read a value.

options:
  -h, --help     show this help message and exit
  -l, --list     show the register names and descriptions.
```

### Examples

```gdb
read-system-register-for-qemu-arm TTBR0
```

### Notes

```text
Attempting to read a non-existing register raises an undefined exception.
So does a register that the current mode cannot access (e.g., PL1 registers when stopped in USR mode).
Context-dependent EL0 timer aliases CNTHPS_*, CNTHV_* and CNTHVS_* are not accepted.
```

## `switch-el`

Switch EL (Exception Level) on ARM64 architecture.

### Syntax

```text
usage: switch-el [-h] [TARGET_EL]

positional arguments:
  TARGET_EL   Exception Level to change to. (default: show the current EL)

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
switch-el    # show the current EL
switch-el 1  # switch to EL1
```

## `vbar`

Pretty-print ARM/ARM64 vector table.

### Syntax

```text
usage: vbar [-h] [-a ADDRESS] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -a, --address ADDRESS
                        the vector address.
  -n, --no-pager        do not use the pager.
  -v, --verbose         display all instructions (for ARM64).
```

# 06-c. Qemu-system/KGDB Cooperation - Linux Basic

## `kbase`

Display kernel base address.

### Syntax

```text
usage: kbase [-h] [-r] [-q]

options:
  -h, --help    show this help message and exit
  -r, --rescan  do not use cache.
  -q, --quiet   enable quiet mode.
```

### Notes

```text
$kbase, $kro_base and $kdata_base are set to the start of text, rodata and data (void if not resolved).
```

## `kchecksec`

Check the security properties of the current kernel.

### Syntax

```text
usage: kchecksec [-h]

options:
  -h, --help  show this help message and exit
```

## `kcmdline`

Display kernel command-line string.

### Syntax

```text
usage: kcmdline [-h] [-r] [-q]

options:
  -h, --help    show this help message and exit
  -r, --rescan  do not use cache.
  -q, --quiet   enable quiet mode.
```

## `kcurrent`

Display current task.

### Syntax

```text
usage: kcurrent [-h] [-r] [-q]

options:
  -h, --help    show this help message and exit
  -r, --rescan  do not use cache.
  -q, --quiet   enable quiet mode.
```

## `kmagic`

Display useful kernel addresses and offsets.

### Syntax

```text
usage: kmagic [-h] [FILTER ...]

positional arguments:
  FILTER      filter string.

options:
  -h, --help  show this help message and exit
```

## `kpercpu`

Resolve the per-cpu variables and the per-cpu areas.

### Syntax

```text
usage: kpercpu [-h] [-c CPU] [--online] [-o OFFSET] [-l] [-x SIZE] [-n] [-q] [SYMBOL|ADDRESS]

positional arguments:
  SYMBOL|ADDRESS       a per-cpu symbol name to resolve, or an address to reverse-resolve. a static address or a __percpu pointer is resolved to the address of each cpu.

options:
  -h, --help           show this help message and exit
  -c, --cpu CPU        filter by specific cpu.
  --online             filter by online cpus.
  -o, --offset OFFSET  add this offset to the resolved symbol.
  -l, --list           list all the static per-cpu symbols.
  -x, --dump SIZE      hexdump SIZE bytes at each resolved address.
  -n, --no-pager       do not use the pager.
  -q, --quiet          show result only.
```

### Examples

```gdb
kpercpu                        # show the per-cpu area of each cpu
kpercpu runqueues              # show per_cpu(runqueues, cpu) of each cpu
kpercpu --online runqueues     # show per_cpu(runqueues, cpu) of each online cpu
kpercpu -o 0x120 runqueues     # add an offset to the resolved symbol
kpercpu 0xffff888100600120     # tell which cpu and which variable the address belongs to
kpercpu 0x15d00                # show the address of each cpu for a static address or a __percpu pointer
kpercpu -l                     # list all the static per-cpu symbols
```

### Notes

```text
Looking up a variable by name requires CONFIG_KALLSYMS_ALL=y.
`<- selected` marks the cpu of the selected thread (a vCPU of qemu-system, or a CPU shadow thread of KGDB).
```

## `ks-selftest`

Compare kernel-address heuristic finders with kallsyms results.

### Syntax

```text
usage: ks-selftest [-h] [-n] [-q] [--failures-only] [--hide-data] [--hide-sysctl]

options:
  -h, --help       show this help message and exit
  -n, --no-pager   do not use the pager.
  -q, --quiet      enable quiet mode.
  --failures-only  show only failed finders.
  --hide-data      hide all the data symbols from the finders, like CONFIG_KALLSYMS_ALL=n.
  --hide-sysctl    hide the sysctl tree from the finders, like CONFIG_SYSCTL=n.
```

### Notes

```text
Each finder is compared with the value resolved from kallsyms.
  direct   : the value resolved from the symbol of the target in kallsyms.
  heuristic: the value that the finder finds without that symbol (USE_DIRECTLY=False).
False means explicitly unsupported; None means not found; '-' means unavailable or not run.

Verdicts:
  OK      : heuristic equals direct.
            For get_printk_ring_candidates, one of the candidates equals direct.
            For get_file_lock_list (v4.9~), heuristic may be a member after the head of direct.
  MISS    : heuristic is None.
  MISMATCH: heuristic differs from direct.
  ERROR   : either run raised an exception. The messages are listed under `errors`.
  n/a     : not compared, because direct is '-', False or None, or heuristic is False.
            On KGDB, a finder reading the image (e.g., a syscall table) whose heuristic is None is also n/a.
MISS, MISMATCH and ERROR are failures. They are highlighted, and `--failures-only` shows only them.
$ks_selftest_failures is -1 if the test cannot run or compares nothing, otherwise the number of failed results.
```

## `kversion`

Display or override the kernel version.

### Syntax

```text
usage: kversion [-h] [-r] [-q] [VERSION]

positional arguments:
  VERSION       use this kernel version (e.g., 6.18.0).

options:
  -h, --help    show this help message and exit
  -r, --rescan  clear the version override and do not use cache.
  -q, --quiet   enable quiet mode.
```

# 06-d. Qemu-system/KGDB Cooperation - Virt/Phys/Page

## `highmem-dump`

Dump HighMem mappings made by kmap().

### Syntax

```text
usage: highmem-dump [-h] [-s | -S] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -s, --sort-by-virt  sort by virtual address.
  -S, --sort-by-page  sort by page address.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Notes

```text
This command requires CONFIG_HIGHMEM=y.
The mappings made by kmap_atomic() and kmap_local_page() are shown from the fixmap, which needs the debug
information. Those of a preempted task are shown from task_struct.kmap_ctrl, at the address of its cpu.
Those made by vmap() are not shown.
`users` is pkmap_count - 1. 0 means that it is kunmap()-ed, but it stays until the pkmap is flushed.
```

## `p2v`

Translate from physical address to virtual address.

- Alias: `phys2virt`

### Syntax

```text
usage: p2v [-h] [-S | -s] [-v] ADDRESS

positional arguments:
  ADDRESS        the address of data to translate.

options:
  -h, --help     show this help message and exit
  -S             ARMv7: start the walk from TTBRn_ELm_S. ARMv8: heuristically search the memory of qemu-system for the page tables.
  -s             ARMv7/v8: start the walk from TTBRn_ELm.
  -v, --verbose  verbose output, and a full alias walk in KGDB even if the linear map has one.
```

### Examples

```gdb
p2v 0x55041e0
```

## `page`

The base command to convert between virtual addresses, physical addresses, and page addresses.

### Syntax

```text
usage: page [-h] [-hh] {to_virt,to_phys,from_virt,from_phys} ...

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.

command:
  {to_virt,to_phys,from_virt,from_phys}
```

### Notes

```text
Simplified page structure:

[x86_64 / CONFIG_SPARSEMEM_VMEMMAP]
VMEMMAP_START--------->+-struct page[]-+
                       | pfn#0 page    | --> physmem 0x0
                       +---------------+
                       | pfn#1 page    | --> physmem 0x1000
                       +---------------+
                       | ...           |
                       +---------------+
                       | pfn#N page    | --> ...
                       +---------------+

[arm64 / CONFIG_SPARSEMEM_VMEMMAP]
* This pattern uses `VMEMMAP_START`, but it needs `memstart_pfn` adjustment.
vmemmap--------------->+-struct page[]-----------+
                       | pfn#0 page              | --> physmem 0x0
                       +-------------------------+
                       | ...                     | --> ...
VMEMMAP_START--------->+-------------------------+
                       | pfn#memstart_pfn   page | --> physmem memstart_addr
                       +-------------------------+
                       | pfn#memstart_pfn+1 page | --> physmem memstart_addr+PAGE_SIZE
                       +-------------------------+
                       | ...                     |
                       +-------------------------+
                       | pfn#memstart_pfn+N page | --> ...
                       +-------------------------+

[x86_32 / CONFIG_FLATMEM]
mem_map--------------->+-struct page[]-+
                       | pfn#0 page    | --> physmem 0x0
                       +---------------+
                       | pfn#1 page    | --> physmem 0x1000
                       +---------------+
                       | ...           |
                       +---------------+
                       | pfn#N page    | --> ...
                       +---------------+

[arm32 / arm64 / CONFIG_FLATMEM]
* `mem_map` starts at pfn#PHYS_PFN_OFFSET, not pfn#0.
mem_map--------------->+-struct page[]--------------+
                       | pfn#PHYS_PFN_OFFSET   page | --> physmem PHYS_OFFSET
                       +----------------------------+
                       | pfn#PHYS_PFN_OFFSET+1 page | --> physmem PHYS_OFFSET+0x1000
                       +----------------------------+
                       | ...                        |
                       +----------------------------+
                       | pfn#PHYS_PFN_OFFSET+N page | --> ...
                       +----------------------------+

[x86_32 / x86_64 / arm32 / arm64 / loongarch64 / CONFIG_SPARSEMEM]
* This pattern uses `mem_section[]`, i.e. multiple section-specific mem_maps.
* `section_id` can be obtained from `page->flags`.
* `section_mem_map` is encoded and used to locate the page descriptor array.
+-------------------------------------------------------------------------------------------+
|                                                                                           |
|  +-struct mem_section[]-+                                                                 |
|  | section_mem_map      |     +-->+-struct page[]----------------+                        |
|  +----------------------+     |   | pfn#section_start_pfn   page | --> physmem ...        |
+->| section_mem_map      |-----+   |  flags                       | --> section_id (=idx)--+
   +----------------------+         +------------------------------+
   | ...                  |         | pfn#section_start_pfn+1 page | --> physmem ...
   +----------------------+         |  flags                       |
   | section_mem_map      |         +------------------------------+
   +----------------------+         | ...                          |
                                    +------------------------------+
                                    | pfn#section_start_pfn+N page | --> ...
                                    |  flags                       |
                                    +------------------------------+

* CONFIG_SPARSEMEM_EXTREME is supported on x86_64, arm64 and loongarch64.
* On riscv, mips, ppc, s390x and sparc32, only a page array linear by PFN (CONFIG_FLATMEM or
  CONFIG_SPARSEMEM_VMEMMAP) is supported.
* A page descriptor in the array does not mean usable RAM (e.g., a hole or an offline section), as `pfn_valid()`
  of Linux tells.
```

## `page from_phys`

Resolve the struct page for a physical address.

- Alias: `phys2page`

### Syntax

```text
usage: page from_phys [-h] [-r] [-n] ADDRESS

positional arguments:
  ADDRESS         the physical address to translate.

options:
  -h, --help      show this help message and exit
  -r, --rescan    do not use cache.
  -n, --no-pager  do not use the pager.
```

## `page from_virt`

Resolve the struct page for a virtual address.

- Alias: `virt2page`

### Syntax

```text
usage: page from_virt [-h] [-r] [-n] ADDRESS

positional arguments:
  ADDRESS         the virtual address to translate.

options:
  -h, --help      show this help message and exit
  -r, --rescan    do not use cache.
  -n, --no-pager  do not use the pager.
```

## `page to_phys`

Resolve the physical address for a struct page.

- Alias: `page2phys`

### Syntax

```text
usage: page to_phys [-h] [-r] [-n] ADDRESS

positional arguments:
  ADDRESS         the page address to translate.

options:
  -h, --help      show this help message and exit
  -r, --rescan    do not use cache.
  -n, --no-pager  do not use the pager.
```

## `page to_virt`

Resolve virtual addresses mapped to the page.

- Alias: `page2virt`

### Syntax

```text
usage: page to_virt [-h] [-r] [-n] [-v] ADDRESS

positional arguments:
  ADDRESS         the page address to translate.

options:
  -h, --help      show this help message and exit
  -r, --rescan    do not use cache.
  -n, --no-pager  do not use the pager.
  -v, --verbose   a full alias walk in KGDB even if the linear map has one.
```

### Notes

```text
One page may correspond to multiple virtual addresses.
In KGDB, only the aliases of the kernel image and the linear map are shown if they have one, unless -v.
```

## `pageinfo`

Dump struct page flags and page_type.

### Syntax

```text
usage: pageinfo [-h] [-r] (-p PAGE | VIRT)

positional arguments:
  VIRT             virtual address to dump.

options:
  -h, --help       show this help message and exit
  -p, --page PAGE  page address to dump.
  -r, --rescan     do not use cache.
```

## `slab-virtual`

Convert between slab-virtual addresses and page addresses.

### Syntax

```text
usage: slab-virtual [-h] [--meta] [-r] [-q] [{to_virt,to_page,from_virt,from_page}] [ADDRESS]

positional arguments:
  {to_virt,to_page,from_virt,from_page}
                        conversion mode.
  ADDRESS               the address to convert.

options:
  -h, --help            show this help message and exit
  --meta                display offset information.
  -r, --rescan          do not use cache.
  -q, --quiet           quiet execution.
```

### Examples

```gdb
slab-virtual to_virt 0xfffffe8000001c00     # slab (slab_meta area) -> virt (slab_data area)
slab-virtual to_page 0xfffffe8000001c00     # slab -> page (backing_folio)
slab-virtual from_virt 0xfffffe8800123000   # virt -> slab
slab-virtual from_page 0xffffea0000123400   # page -> slab
slab-virtual --meta                         # display the layout
```

### Notes

```text
This command works only in CONFIG_SLAB_VIRTUAL=y (implemented at https://github.com/thejh/linux).
Used in the Google Kernel CTF mitigation instance.

CONFIG_SLAB_VIRTUAL=n (normal kernel):
  Both `struct slab` and `struct page` directly manage physmap area.

  [physmap area]
                     +------------+
                     | virt       | <-- size: 0x1000
                     +------------+
                     | ...        |
                     +------------+
  [vmemmap area]
                     +------------+
                     | page/slab  | <-- size: sizeof(page) or sizeof(slab)
                     +------------+
                     | ...        |
                     +------------+

CONFIG_SLAB_VIRTUAL=y (mitigated kernel):
  `struct slab` no longer manages physmap area. Instead, `struct slab` manages the slab_data area.

  [physmap area]
                     +------------+
                     | virt       | <-- size: 0x1000
                     +------------+
                     | ...        |
                     +------------+
  [vmemmap area]
                     +------------+
                     | page       | <-- size: sizeof(page)
                     +------------+
                     | ...        |
                     +------------+
  [slab_meta area]
           ^         +------------+ SLAB_BASE_ADDR (=0xfffffe8000000000)
           |         | slab       |
           |         +------------+
    SLAB_META_SIZE   | slab       | <-- meta entry size: STRUCT_SLAB_SIZE               # v6.1~v6.1.55
           |         +------------+                      or sizeof(struct slab)         # v6.1.56~v6.5, v6.12~
           |         | ...        |                      or sizeof(struct virtual_slab) # v6.6~v6.11
           v         +------------+ 
  [slab_data area]
                     +------------+ SLAB_DATA_BASE_ADDR (=0xfffffe8800000000, or 0xfffffe8600000000 on v6.1~v6.1.55)
                     | virt       | <-- the index of v6.1~v6.1.55 is counted from SLAB_BASE_ADDR
                     +------------+
                     | virt       | <-- size: 0x1000
                     +------------+
                     | ...        |
                     +------------+ SLAB_END_ADDR (=0xffffff0000000000)
```

## `v2p`

Translate from virtual address to physical address.

- Alias: `virt2phys`

### Syntax

```text
usage: v2p [-h] [-S | -s] ADDRESS

positional arguments:
  ADDRESS     the address of data to translate.

options:
  -h, --help  show this help message and exit
  -S          ARMv7: start the walk from TTBRn_ELm_S. ARMv8: heuristically search the memory of qemu-system for the page tables.
  -s          ARMv7/v8: start the walk from TTBRn_ELm.
```

### Examples

```gdb
v2p 0xffffffff855041e0
```

## `xp`

Dump physical memory taking into account ROM mapping.

### Syntax

```text
usage: xp [-h] [-m MODE] /FMT ADDRESS

positional arguments:
  /FMT             output format: /[COUNT][x|i][b|h|w|g] (see the note).
  ADDRESS          dump target address.

options:
  -h, --help       show this help message and exit
  -m, --mode MODE  the instruction set for i (see the note).
```

### Examples

```gdb
xp /16xg 0x11223344
xp /10i 0x11223344
xp /10i 0x11223344 -m thumb   # AArch32 Thumb code (also on ARM64)
xp /10i 0x9a000 -m 16         # 16-bit code of x86
```

### Notes

```text
/FMT is /[COUNT][x|i][b|h|w|g] (default: /1x and the pointer size).
  x: hexdump, i: disassemble
  b/h/w/g: the unit of x (1/2/4/8 bytes)
On ARM32, an odd ADDRESS is disassembled as Thumb.

MODE is the instruction set of i (default: the current one of the CPU):
  arm / thumb (ARM32 and ARM64), 16 / 32 / 64 (x86), or the mode of `capstone-disassemble` (the others)

The symbols are shown by i only if ADDRESS is mapped to the same virtual address (e.g., some firmware).
```

# 06-e. Qemu-system/KGDB Cooperation - Linux Symbol/Type

## `kload`

Load the vmlinux without a load address.

### Syntax

```text
usage: kload [-h] [-f] VMLINUX_PATH

positional arguments:
  VMLINUX_PATH  path of the vmlinux.

options:
  -h, --help    show this help message and exit
  -f, --force   load the vmlinux even if it does not match the running kernel.
```

## `kmod-load`

Load the symbols of a kernel module file at the addresses of the loaded module.

### Syntax

```text
usage: kmod-load [-h] [-f] [--meta] [-q] [name] path

positional arguments:
  name         name of the loaded module (as shown by `kmod`, default: the name in the file).
  path         path to compiled kernel module.

options:
  -h, --help   show this help message and exit
  -f, --force  load even if the file does not match the loaded module.
  --meta       display offset information.
  -q, --quiet  enable quiet mode.
```

### Examples

```gdb
kmod-load sample /path/to/sample.ko
kmod-load /path/to/sample.ko
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n, CONFIG_KALLSYMS=y and CONFIG_SYSFS=y (module->sect_attrs).
It is useful if you have a kernel module with debuginfo at hand.
$text, $data, $bss, etc. are set to the address of each loaded section (the name without `.` and `-`).
```

## `ksymaddr-remote`

Resolve kernel symbols from kallsyms table.

- Alias: `ks`

### Syntax

```text
usage: ksymaddr-remote [-h] [-t TYPE] [--case-sensitive] [-e] [-r] [-s] [-V FILE | -M FILE] [-I] [-C] [-n] [-v] [-q] [KEYWORD ...]

positional arguments:
  KEYWORD               filter by a substring of the line (address, type or symbol name), or by name with -e.

options:
  -h, --help            show this help message and exit
  -t, --type TYPE       filter by symbol type (case-insensitive unless --case-sensitive).
  --case-sensitive      filter by symbol type case-sensitively (e.g., `T` is global text, and `t` is local text).
  -e, --exact           use exact match.
  -r, --rescan          do not use cache.
  -s, --smart           filter out __pfx_*, __ksymtab_*, etc.
  -V, --vmlinux-file FILE
                        use this vmlinux file with symbols.
  -M, --system-map FILE
                        read and relocate symbols from a System.map file.
  -I, --ignore-loaded-vmlinux
                        do not use the loaded vmlinux.
  -C, --print-saved-config
                        print saved (cached) config contents.
  -n, --no-pager        do not use the pager.
  -v, --verbose         enable verbose mode.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
ksymaddr-remote commit_creds prepare_kernel_cred  # OR search
ksymaddr-remote --system-map /boot/System.map commit_creds
```

### Notes

```text
GEF caches offset information for parsing kallsyms to speed up this command.
To drop a cache by hand, rescan with `ks -rv` or use `gef reset-cache --hard`.

In a guest of KVM (e.g., in the nested virtualization of QEMU), only the guest pages that KVM has mapped are
readable, so kallsyms may not be found. Then load the vmlinux of the guest with `file`, or use `-V` or `-M`.
```

## `ksymaddr-remote-apply`

Apply symbol from kallsyms in memory.

- Alias: `ks-apply`

### Syntax

```text
usage: ksymaddr-remote-apply [-h] [-r] [-q]

options:
  -h, --help    show this help message and exit
  -r, --rescan  do not use cache.
  -q, --quiet   enable quiet mode.
```

## `ktypes`

Display kernel type information from scanning kernel memory.

### Syntax

```text
usage: ktypes [-h] [-m MODULE] [-o] [-r] [-n] [NAME ...]

positional arguments:
  NAME                 show only the types with the name (exact match). (default: all)

options:
  -h, --help           show this help message and exit
  -m, --module MODULE  dump the types of the loaded module (as shown by `kmod`) with those of vmlinux. If the modules have different types of the same name, all of them are shown.
  -o, --only-module    show only the types that vmlinux does not have. It requires -m.
  -r, --rescan         do not use cache.
  -n, --no-pager       do not use the pager.
```

### Examples

```gdb
ktypes task_struct               # show only `task_struct`
ktypes -m configfs               # show the types of vmlinux and configfs
ktypes -m configfs --only-module # show only the types that configfs adds
```

### Notes

```text
This command requires CONFIG_DEBUG_INFO_BTF=y and v5.4 or later, which loads .BTF into the memory.
CONFIG_KALLSYMS_ALL=y is not required.
-m requires CONFIG_DEBUG_INFO_BTF_MODULES=y.
```

## `ktypes-load`

Load kernel type information from scanning kernel memory.

- Alias: `kt-load`

### Syntax

```text
usage: ktypes-load [-h] [-m MODULE] [-r]

options:
  -h, --help           show this help message and exit
  -m, --module MODULE  also load the types of the loaded module (as shown by `kmod`). If the modules have different types of the same name, the first one is used.
  -r, --rescan         do not use cache.
```

### Examples

```gdb
ktypes-load             # load the types of vmlinux
ktypes-load -m configfs # load the types of vmlinux and configfs
```

### Notes

```text
This command requires CONFIG_DEBUG_INFO_BTF=y and v5.4 or later, which loads .BTF into the memory.
CONFIG_KALLSYMS_ALL=y is not required.
-m requires CONFIG_DEBUG_INFO_BTF_MODULES=y.
This command also requires a C compiler for the target, e.g., `aarch64-linux-gnu-gcc` of Debian
or `aarch64-linux-gcc` of buildroot. The host `gcc` is used for x86 only on an x86 host.
```

## `vmlinux-to-elf-apply`

Apply symbols from kallsyms in memory using vmlinux-to-elf.

### Syntax

```text
usage: vmlinux-to-elf-apply [-h] [-r]

options:
  -h, --help    show this help message and exit
  -r, --rescan  regenerate the ELF instead of reusing a matching symbol cache.
```

# 06-f. Qemu-system/KGDB Cooperation - Linux Task

## `kbt`

Scan the saved kernel stacks of inactive tasks for text addresses.

### Syntax

```text
usage: kbt [-h] [-hh] [-f FILTER] [-t] [--meta] [-n] [-q] [PID|TASK_ADDRESS]

positional arguments:
  PID|TASK_ADDRESS     select a task by its pid or task_struct address.

options:
  -h, --help           show this help message and exit
  -hh, --help-simple   show help without ASCII diagram.
  -f, --filter FILTER  comm string REGEXP filter.
  -t, --print-thread   display by thread (LWP), not by process.
  --meta               display offset information.
  -n, --no-pager       do not use the pager.
  -q, --quiet          enable quiet mode.
```

### Examples

```gdb
kbt            # scan the saved kernel stack of each inactive process
kbt 1          # select PID 1
kbt -t -f ssh  # include threads and filter by comm
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

+-task_struct------+      +-kernel stack----+
| stack            |----->| (thread_info)   |
| ...              |      | ...             |
| thread.sp        |----->| saved context   |
+------------------+      | text addresses  |
                          | ...             |
                          | saved pt_regs   |
                          +-----------------+

This is a stack scan, not a frame unwinder.
So text addresses are candidates, including stale values and function pointers.
```

## `kcred`

Dump the credentials of each task.

### Syntax

```text
usage: kcred [-h] [-hh] [-T TASK_FILTER] [-c CRED_FILTER] [-f FILTER] [-s | -v] [-t] [-u] [--init-task INIT_TASK] [--meta] [-n] [-q] [PID]

positional arguments:
  PID                   the pid of the task to display (decimal, or hex with 0x).

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -T, --task-filter TASK_FILTER
                        task address filter.
  -c, --cred-filter CRED_FILTER
                        cred address filter.
  -f, --filter FILTER   comm string REGEXP filter.
  -s, --shared          list the tasks that share the same cred, instead of dumping each cred.
  -v, --verbose         dump each cred in detail even if no task is specified, with all of the supplementary groups.
  -t, --print-thread    display by thread (LWP), not by process.
  -u, --user-process-only
                        display user-land process (+ thread) only.
  --init-task INIT_TASK
                        specifies the address of init_task.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kcred -q
kcred 1337
kcred 1337 --shared
kcred -f 'sh$'
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified credential structure:

+-task_struct---+    +--->+-cred---------------------+
| ...           |    |    | usage                    |
| real_cred     |----+    | uid, gid                 |
| cred          |----+    | suid, sgid               |
| comm[16]      |         | euid, egid               |
| ...           |         | fsuid, fsgid             |
+---------------+         | securebits               |
                          | cap_inheritable          |
                          | cap_permitted            |
                          | cap_effective            |
                          | cap_bset                 |
                          | cap_ambient (v4.3~)      |
                          | (keyrings; CONFIG_KEYS)  |
                          | security                 |--->LSM blob
                          | user                     |
                          | user_ns                  |--->user_namespace
                          | ucounts (v5.14~, stable) |
                          | group_info               |--->+-group_info-+
                          | ...                      |    | usage      |
                          +--------------------------+    | ngroups    |
                                                          | gid[]      |
                                                          +------------+
```

## `kfiles`

Display open files for each process (shortcut for `ktask -quF`).

### Syntax

```text
usage: kfiles [-h] [-f FILTER] [-t] [--init-task INIT_TASK] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   comm string REGEXP filter.
  -t, --print-thread    display by thread (LWP), not by process.
  --init-task INIT_TASK
                        specifies the address of init_task.
  -n, --no-pager        do not use the pager.
```

## `kmem-task`

Dump the user-land memory of a task through the page table of its mm.

### Syntax

```text
usage: kmem-task [-h] [-t] [-n] [-q] PID /FMT ADDRESS

positional arguments:
  PID                   the process or thread ID of the target task.
  /FMT                  output format: /[COUNT][x|i][b|h|w|g] (same as xp).
  ADDRESS               the user-land virtual address of the target task to dump.

options:
  -h, --help            show this help message and exit
  -t, --telescope-like  dereference each pointer like telescope (the count of FMT is the number of lines).
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kmem-task 1337 /16xg 0x7ffd12345000     # like `x/16xg`
kmem-task 1337 /8i 0x5555555551a9       # disassemble
kmem-task -t 1337 /16 0x7ffd12345000    # like `telescope`
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
On a 64-bit kernel, a task within 4GB is a 32-bit task (e.g., i386 or AArch32), whose pointer is 4 bytes for
`-t` and the default unit, and `/i` disassembles it as i386 (x86-64 for x32), AArch32 (an odd ADDRESS is Thumb)
or RV32.
```

## `knamespaces`

Display namespaces for each process (shortcut for `ktask -quN`).

### Syntax

```text
usage: knamespaces [-h] [-f FILTER] [-t] [--init-task INIT_TASK] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   comm string REGEXP filter.
  -t, --print-thread    display by thread (LWP), not by process.
  --init-task INIT_TASK
                        specifies the address of init_task.
  -n, --no-pager        do not use the pager.
```

## `kregs`

Display saved registers for each process (shortcut for `ktask -qur`).

### Syntax

```text
usage: kregs [-h] [-f FILTER] [-t] [--init-task INIT_TASK] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   comm string REGEXP filter.
  -t, --print-thread    display by thread (LWP), not by process.
  --init-task INIT_TASK
                        specifies the address of init_task.
  -n, --no-pager        do not use the pager.
```

## `ksched`

Dump the scheduler state of each task (cpu, state, class, priority, policy).

### Syntax

```text
usage: ksched [-h] [-f FILTER] [-t] [-u] [--meta] [-n] [-q] [PID|TASK_ADDRESS]

positional arguments:
  PID|TASK_ADDRESS      dump a single task in detail, selected by its pid or task_struct address.

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   comm string REGEXP filter.
  -t, --print-thread    display by thread (LWP), not by process.
  -u, --user-process-only
                        display user-land process (+ thread) only.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
ksched            # per-cpu current tasks and a table of every task
ksched 1337       # dump the scheduler state of the task whose pid is 1337
ksched -f bash    # filter the table by comm
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
A class with `?` (e.g., `CFS?`) is inferred from the priority, since the class itself could not be read.
```

## `ksighands`

Display signal handlers for each process (shortcut for `ktask -qus`).

### Syntax

```text
usage: ksighands [-h] [-f FILTER] [-t] [--init-task INIT_TASK] [-n]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   comm string REGEXP filter.
  -t, --print-thread    display by thread (LWP), not by process.
  --init-task INIT_TASK
                        specifies the address of init_task.
  -n, --no-pager        do not use the pager.
```

## `ktask`

Display process list.

### Syntax

```text
usage: ktask [-h] [-hh] [-f FILTER] [-T TASK_FILTER] [-m] [-r] [-i] [-t] [-F] [-s] [-S] [-N] [-u] [--no-current] [--init-task INIT_TASK] [--meta] [--all] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -f, --filter FILTER   comm string REGEXP filter.
  -T, --task-filter TASK_FILTER
                        task address filter.
  -m, --print-maps      print memory map for each user-land process.
  -r, --print-regs      print general registers saved on kstack for each user-land process.
  -i, --print-all-id    print suid, sgid, euid, egid, fsuid and fsgid.
  -t, --print-thread    display by thread (LWP), not by process.
  -F, --print-fd        print file descriptors for each user process.
  -s, --print-sighand   print signal handlers for each user process.
  -S, --print-seccomp   dump the seccomp filter. If the tool is available and the kernel keeps orig_prog, it dumps orig_prog; otherwise, it disassembles bpf_func (or insnsi if it is not JITed).
  -N, --print-namespace
                        print namespaces for each user process.
  -u, --user-process-only
                        display user-land process (+ thread) only.
  --no-current          ignore the current task of each CPU (for kdiff).
  --init-task INIT_TASK
                        specifies the address of init_task.
  --meta                display offset information.
  --all                 enable all options.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
ktask -T 0xffff888012345000  # task address filter
ktask -f bash                # comm string filter
ktask --all                  # it means -mritFsSN
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified task_struct structure:

    +-init_task-+
    | list_head |---+    +-->+-kstack----------+    +--->+-vm_area_struct--+
    +-----------+   |    |   | (thread_info)   |    |    | vm_start        |
                    |    |   | STACK_END_MAGIC |    |    | vm_end          |
+-------------------+    |   | ...             |    |    | vm_next (~6.0)  |
|                        |   | ...             |    |    | ...             |
|   +-task_struct---+    |   | ...             |    |    | vm_flags        |
|   | (thread_info) |    |   | ...             |    |    | vm_file         |-----+
|   | ...           |    |   | pt_regs         |    |    | ...             |     |
|   | stack         |----+   +-----------------+    |    +-----------------+     |
|   | ...           |                               |                            |
+-->| tasks         |-->...               +---------+<------------------------+  |
    | ...           |                     |                                   |  |
    | mm            |-->+-mm_struct----+  |  +-------->+-maple_node(6.1~)--+  |  |
    | ...           |   | mmap (~6.0)  |--+  |         | ...               |  |  |
    | pid           |   | ...          |     |         | mr64|ma64|alloc   |  |  |
    | tgid          |   | mm_mt (6.1~) |     |         |   ...             |  |  |
    | ...           |   |   ma_root    |-----+         |   slot[]          |--+  |
    | stack_canary  |   | ...          |               +-------------------+     |
    | ...           |   +--------------+                                         |
    | group_leader  |                                         +------------------+       +-mount----------+
    | ...           |         +-->+-cred--------------+       |                          | ...            |
    | thread_group  |-->...   |   | ...               |       |                          | mnt_parent     |-->mount
    |   (~6.6)      |         |   | uid, gid          |       |                          | mnt_mountpoint |-->dentry
    | thread_node   |-->...   |   | suid, sgid        |       |                       +->| mnt (vfsmount) |
    |   (6.7~)      |         |   | euid, egid        |       |                       |  |   mnt_root     |-->dentry
    | ...           |         |   | fsuid, fsgid      |       |                       |  |   ...          |
    | cred          |---------+   | ..., user_ns, ... |       |                       |  | ...            |
    | ...           |             +-------------------+       |                       |  +----------------+
    | comm[16]      |                                         |                       |
    | ...           |                                         |                       |
    | files         |--+                                      |                       |
    | ...           |  |                                      |                       |
    | nsproxy       |------->+-nsproxy----------------+       |                       | +--->+-dentry-----+
    | signal        |------+ | count                  |       |                       | |    | ...        |
    | sighand       |----+ | | uts_ns, ipc_ns, mnt_ns |       |                       | |    | d_parent   |-->dentry
    | ...           |  | | | | pid_ns_for_children    |       |                       | |    | ...        |
    | seccomp       |  | | | | net_ns, time_ns, ...   |       |                       | |    | d_inode    |--+
    | ...           |  | | | +------------------------+       |                       | |    | d_iname    |  |
    +---------------+  | | |                                  |                       | |    | ...        |  |
                       | | +->+-signal_struct------+          |                       | |    +------------+  |
                       | |    | ...                |          |                       | |                    |
                       | |    | thread_head (6.7~) |-->...    |                       | |                    |
                       | |    | ...                |          |                       | |                    |
                       | |    +--------------------+          |                       | |                    |
                       | |                                    |                       | |                    |
                       | +-->+-sighand_struct----+            |                       | |                    |
                       |     | ...               |            v                       | |                    |
                       |     | action[64]        |            +-->+-file-----------+  | | +------------------+
+----------------------+     +-------------------+            |   | ...            |  | | |
|                                                             |   | f_path         |  | | v
+-->+-files_struct-+  +-->+-fdtable---+  +-->+-file*[]-----+  |   |   mnt          |--+ | +->+-inode------+
    | ...          |  |   | max_fds   |  |   | [0]         |--+   |   dentry       |----+ |  | ...        |
    | fdt          |--+   | fd        |--+   | ...         |      | f_inode (3.9~) |------+  | i_ino      |
    | ...          |      | ...       |      | [max_fds-1] |      | ...            |         | ...        |
    +--------------+      +-----------+      +-------------+      +----------------+         +------------+

This command will only track tasks that can be tracked from `init_task` or the result of `kcurrent` command.
Other tasks (such as `swapper/1` if CPU 1 is running another task) will not be detected.

`nsproxy->pid_ns_for_children` of -N is the PID namespace for the children, not always the task's own one
(e.g., after unshare(CLONE_NEWPID)).
```

# 06-g. Qemu-system/KGDB Cooperation - Linux Advanced

## `kbdev`

Display block device list.

### Syntax

```text
usage: kbdev [-h] [--meta] [-n] [-q]

options:
  -h, --help      show this help message and exit
  --meta          display offset information.
  -n, --no-pager  do not use the pager.
  -q, --quiet     enable quiet mode.
```

### Examples

```gdb
kbdev -q
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
```

## `kbinder`

Display the binder_proc, thread, node, ref, buffer and transaction of Android binder.

### Syntax

```text
usage: kbinder [-h] [-hh] [-p PID] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -p, --pid PID       select the binder_proc of this pid.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kbinder -q
kbinder --pid 1337
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
The binder written in Rust (CONFIG_ANDROID_BINDER_IPC_RUST=y) is not supported.

Legend of the nodes:
  hs, hw: has_strong_ref, has_weak_ref
  ls, lw: local_strong_refs, local_weak_refs
  is:     internal_strong_refs
Legend of the refs:
  s, w:   strong, weak
Legend of the buffers and the transactions:
  size:   data_size:offsets_size, and :extra_buffers_size of the buffers (v4.11~)
Legend of the buffers:
  start, size (in the title): the area that the process has mapped
  state:  active (its transaction still exists), delivered (only the buffer remains until BC_FREE_BUFFER)

Simplified binder structure:

+-file---------+     +-binder_proc-----+       +-binder_thread-----+     +-binder_transaction-+
| ...          |  +->| proc_node       |  +--->| proc              |  +->| debug_id           |
| private_data |--+  | threads         |--+    | rb_node           |  |  | work               |
| ...          |     | nodes           |----+  | pid               |  |  | from               |--->binder_thread
+--------------+     | refs_by_desc    |--+ |  | looper            |  |  | from_parent        |
                     | refs_by_node    |  | |  | transaction_stack |--+  | to_proc            |--->binder_proc
                     | waiting_threads |  | |  | todo              |     | to_thread          |--->binder_thread
                     | pid             |  | |  +-------------------+     | to_parent          |
                     | tsk             |  | |                            | buffer             |--->binder_buffer
                     | todo            |  | |                            | code               |
                     | ...             |  | |                            | flags              |
                     | alloc           |  | |                            +--------------------+
                     |   buffers       |--|-|->binder_buffer
                     | context         |  | |
                     +-----------------+  | |
                                          | |
      +-----------------------------------+ |
      |                                     |
      |  +-binder_ref-------+               |  +-binder_node-------+
      +->| data             |               +->| debug_id          |
         |   debug_id       |                  | work              |
         |   desc           |                  | rb_node           |
         |   strong, weak   |                  | proc              |--->binder_proc
         | rb_node_desc     |                  | refs              |--->node_entry of binder_ref
         | rb_node_node     |                  | ...               |
         | node_entry       |                  | ptr, cookie       |
         | proc             |--->binder_proc   | async_todo        |
         | node             |--->binder_node   +-------------------+
         | death            |
         +------------------+
```

## `kbpf`

Dump the BPF information.

### Syntax

```text
usage: kbpf [-h] [-hh] [-p | -m | -l] [--meta] [-n] [-v] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -p, --only-progs    print progs only.
  -m, --only-maps     print maps only.
  -l, --only-links    print links only (v5.8~).
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -v, --verbose       also show the code of the progs and the elements of the ARRAY maps.
  -q, --quiet         show result only.
```

### Examples

```gdb
kbpf -q
kbpf -l -q
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n.

Simplified bpf structure:

+-prog_idr----+   +--->+-xa_node----------+   +--------->+-bpf_prog-------------+
| idr_rt      |   |    | shift            |   |          | ...                  |
|   xa_lock   |   |    | ...              |   |          | type                 |
|   xa_flags  |   |    | count            |   |          | expected_attach_type |
|   xa_head   |---+    | ...              |   |          | len                  |
| idr_base    |        | slots[0]         |---+          | jited_len            |
| idr_next    |        | slots[1]         |--->xa_node   | tag[8]               |
+-------------+        | ...              |    or        | ...                  |
                       | slots[15 or 63]  |    bpf_prog  | bpf_func             |---> BPF-code
                       | ...              |              | ...                  |
                       +------------------+              | aux                  |
                                                         | ...                  |
                                                         +----------------------+

+-map_idr-----+   +--->+-xa_node----------+   +--------->+-bpf_array------------+
| idr_rt      |   |    | shift            |   |          | map                  |
|   xa_lock   |   |    | ...              |   |          |   ...                |
|   xa_flags  |   |    | count            |   |          |   map_type           |
|   xa_head   |---+    | ...              |   |          |   key_size           |
| idr_base    |        | slots[0]         |---+          |   value_size         |
| idr_next    |        | slots[1]         |--->xa_node   |   max_entries        |
+-------------+        | ...              |    or        |   ...                |
                       | slots[15 or 63]  |    bpf_array | elem_size            |
                       | ...              |              | index_mask           |
                       +------------------+              | ...                  |
                                                         +----------------------+
                                                         | value[0]             |
                                                         | value[1]             |
                                                         | ...                  |
                                                         | value[max_entries-1] |
                                                         +----------------------+

+-link_idr----+   +--->+-xa_node----------+   +--------->+-bpf_link-------------+
| idr_rt      |   |    | shift            |   |          | refcnt               |
|   xa_lock   |   |    | ...              |   |          | id                   |
|   xa_flags  |   |    | count            |   |          | type                 |
|   xa_head   |---+    | ...              |   |          | ops                  |
| idr_base    |        | slots[0]         |---+          | prog                 |---> bpf_prog
| idr_next    |        | slots[1]         |--->xa_node   | flags (v6.17~)       |
+-------------+        | ...              |    or        | attach_type (v6.17~) |
                       | slots[15 or 63]  |    bpf_link  | ...                  |
                       | ...              |              +----------------------+
                       +------------------+
```

## `kcdev`

Display character device list.

### Syntax

```text
usage: kcdev [-h] [-hh] [-N] [-n] [-v] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -N, --nodes         list the device nodes (struct device with devt) instead of the registered ranges.
  -n, --no-pager      do not use the pager.
  -v, --verbose       also list the cdevs that serve another range than the registered one (no effect with --nodes).
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
kcdev -n
kcdev -n -v
kcdev -n --nodes
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified cdev structure:

+-chrdevs[255]-+    +-char_device_struct-+
| [0]          |--->| next               |--->...
| ...          |    | major              |
| [254]        |    | baseminor          |           +--->+-cdev--+  +-->+-kobject-+
+--------------+    | minorct            |           |    | kobj  |--+   | name    |
                    | name[64]           |           |    | ...   |      | ...     |
                    | cdev               |-----------+    | ops   |      | parent  |
                    +--------------------+           |    | ...   |      | ...     |
                                                     |    | dev   |      +---------+
+----------+    +-kobj_map----+    +-probe-+         |    | ...   |
| cdev_map |--->| probes[0]   |--->| next  |--->...  |    +-------+
+----------+    | ...         |    | dev   |         |
                | probes[254] |    | ...   |         |
                | lock        |    | data  |---------+
                +-------------+    +-------+

The character devices are managed at chrdevs[] and cdev_map.

With --nodes, `cdev->ops` of a misc device is followed by `->` and the fops of its struct miscdevice,
which misc_open() switches the file to. The open() of mem, alsa, usb and drm also switches the file
(e.g., /dev/null uses null_fops, not memory_fops), but it is not shown.
```

## `kcfi-hash`

List the functions that share a kCFI type hash with a given call target.

### Syntax

```text
usage: kcfi-hash [-h] [-hh] [-H HASH] [-l LIMIT] [-n] [-q] [LOCATION]

positional arguments:
  LOCATION            the call target (function pointer) address or kallsyms name.

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -H, --hash HASH     list the functions carrying this hex type hash instead (seeded per boot with CONFIG_FINEIBT).
  -l, --limit LIMIT   show at most this many matching functions, after collecting all. 0 means unlimited. (default: 64)
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kcfi-hash commit_creds          # hash of commit_creds and every function sharing it
kcfi-hash 0xffffffff81234560    # same, by call-target address
kcfi-hash -H 0xe039e52a         # list every function carrying this hash
```

### Notes

```text
This command requires CONFIG_CFI=y (formerly CONFIG_CFI_CLANG=y).

Simplified preamble structure:

  kCFI (x86-64)               FineIBT (x86-64)            kCFI (ARM64, ARM32, RISC-V)
  +-__cfi_func-------+        +-__cfi_func-------+        +------------------+
  | movl $hash, %eax |--hash  | endbr64          |        | .word hash       |--hash
  | nop * 11         |        | sub  $hash, reg  |--hash  | nops (RISC-V)    |
  +------------------+        | jne  func+N      |        +------------------+
  | func: ...        |        +------------------+        | func: ...        |
  +------------------+        | func: ...        |        +------------------+
                              +------------------+
```

## `kcgroup`

Display the cgroup hierarchies, the cgroups of each task and the settings of the main controllers.

### Syntax

```text
usage: kcgroup [-h] [-hh] [-t] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -t, --print-thread  display by thread (LWP), not by process.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kcgroup -q
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
Hierarchy 0 is the default hierarchy (cgroup v2) since v3.15, and the dummy hierarchy before it.
`(dying)` means a removed cgroup that is still referenced (e.g., by a zombie process or its page cache).
`(disabled)` means a controller disabled by cgroup_disable= of the kernel command line.

Simplified cgroup structure:

+-task_struct-+     +-css_set----+     +-cgrp_cset_link-+     +-cgroup---------+
| ...         |  +->| subsys[]   |--+  | cgrp           |---->| self (v3.16~)  |
| cgroups     |--+  | ...        |  |  | cset           |     |   cgroup       |
| cg_list     |     | ...        |  |  | cset_link      |     |   ss           |
| ...         |     | cgrp_links |---->| cgrp_link      |     |   sibling      |
+-------------+     +------------+  |  +----------------+     |   children     |--->sibling of the children
                                    |                         |   parent       |
                                    |                         | kn             |--->kernfs_node (name)
                                    |                         | subsys[]       |--->css of each controller
                                    |                         | root           |--->cgroup_root (hierarchy_id)
                                    |                         +----------------+
                                    |  +-cpuset, task_group, mem_cgroup, ...-+
                                    +->| css                                 |
                                       |   cgroup                            |
                                       |   ss                                |--->cgroup_subsys (name)
                                       | (the settings of the controller)    |
                                       +-------------------------------------+
```

## `kclock-source`

Dump the clocksource list.

### Syntax

```text
usage: kclock-source [-h] [-hh] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Notes

```text
Simplified clocksource structure:

                        +-clocksource-+
                        | read        |
+-clocksource_list-+    | ...         |
| list_head        |--->| list        |--->...
+------------------+    | ...         |
                        +-------------+

bits: the width of the counter (`mask`).

Flags (CLOCK_SOURCE_*):
  CONT         : IS_CONTINUOUS
  VERIFY       : MUST_VERIFY
  CALIB        : CALIBRATED
  WD           : WATCHDOG
  HRES         : VALID_FOR_HRES
  UNSTABLE     : UNSTABLE
  NONSTOP      : SUSPEND_NONSTOP
  RESELECT     : RESELECT
  VERIFY_PERCPU: VERIFY_PERCPU
  INLINE       : CAN_INLINE_READ
  COUPLED      : HAS_COUPLED_CLOCK_EVENT
  WDTEST       : WDTEST
  WDTEST_PERCPU: WDTEST_PERCPU
```

## `kconfig`

Dump the kernel config if available.

### Syntax

```text
usage: kconfig [-h] [-f FILTER] [-r] [-n] [-q]

options:
  -h, --help           show this help message and exit
  -f, --filter FILTER  REGEXP include filter.
  -r, --rescan         do not use cache.
  -n, --no-pager       do not use the pager.
  -q, --quiet          enable quiet mode.
```

## `kdevio`

Dump I/O-port and I/O-memory information.

### Syntax

```text
usage: kdevio [-h] [-hh] [--meta] [--resource ADDRESS] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display resource layout information.
  --resource ADDRESS  walk a resource tree at ADDRESS.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kdevio -q
kdevio --resource 0xffff888003c1e800
```

### Notes

```text
Simplified ioport structure:

         +---------------------------------------+---------------------------+
         v                                       |                           |
+-ioport_resource-+     +-->+-resource--------+  |  +-->+-resource--------+  |
| start           |     |   | start           |  |  |   | start           |  |
| end             |     |   | end             |  |  |   | end             |  |
| name            |     |   | name            |  |  |   | name            |  |
| flags           |     |   | flags           |  |  |   | flags           |  |
| desc (v4.5~)    |     |   | desc (v4.5~)    |  |  |   | desc (v4.5~)    |  |
| parent (NULL)   |     |   | parent          |--+  |   | parent          |--+
| sibling (NULL)  |     |   | sibling         |-----+   | sibling         |--> ...
| child           |-----+   | child           |--> ...  | child           |--> ...
+-----------------+         +-----------------+         +-----------------+

Simplified iomem structure:

         +---------------------------------------+---------------------------+
         v                                       |                           |
+-iomem_resource--+     +-->+-resource--------+  |  +-->+-resource--------+  |
| start           |     |   | start           |  |  |   | start           |  |
| end             |     |   | end             |  |  |   | end             |  |
| name            |     |   | name            |  |  |   | name            |  |
| flags           |     |   | flags           |  |  |   | flags           |  |
| desc (v4.5~)    |     |   | desc (v4.5~)    |  |  |   | desc (v4.5~)    |  |
| parent (NULL)   |     |   | parent          |--+  |   | parent          |--+
| sibling (NULL)  |     |   | sibling         |-----+   | sibling         |--> ...
| child           |-----+   | child           |--> ...  | child           |--> ...
+-----------------+         +-----------------+         +-----------------+
```

## `kdmabuf`

Dump DMA-BUF information.

### Syntax

```text
usage: kdmabuf [-h] [-hh] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Notes

```text
Simplified DMA-BUF structure:

                     +-dma_buf-----+      +-dma_buf-----+
                     | size        |      | size        |
                     | file        |      | file        |
                     | ...         |      | ...         |
                     | exp_name    |      | exp_name    |
                     | name        |      | name        |
+---------+          | ...         |      | ...         |
| db_list |--------->| list_node   |----->| list_node   |-->...
+---------+          | priv        |--+   | priv        |
 v6.10+:debugfs_list | ...         |  |   | ...         |
 v6.16+:dmabuf_list  +-------------+  |   +-------------+
                                      |
     +--------------------------------+
     |
     +--->+-system_heap_buffer-+  +-->+-scatterlist--+
          | ...                |  |   | page_link    |----->+------+
          | len                |  |   | offset       |      | page |
          | sg_table           |  |   | length       |      +------+
          |   sgl              |--+   | ...          |
          |   ...              |      +--------------+
          | ...                |      | page_link    |-->page
          +--------------------+      | offset       |   or
                                      | length       |   scatterlist
                                      | ...          |
                                      +--------------+
                                      | ...          |
                                      +--------------+

`system_heap_buffer` is v5.11+. The other DMA heaps have an array of the pointers to the pages instead:
- `heap_helper_buffer->pages` (the system heap and the CMA heap of v5.6~v5.10)
- `cma_heap_buffer->pages` (the CMA heap of v5.11+)

The pages are shown only for the buffers of the DMA heaps (`/dev/dma_heap/*`).
```

## `kdmesg`

Dump the ring buffer of the dmesg area.

### Syntax

```text
usage: kdmesg [-h] [-hh] [-x] [-l {emerg,alert,crit,err,warn,notice,info,debug}] [-c] [--meta] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -x, --decode          show the facility and the level of each line.
  -l, --level {emerg,alert,crit,err,warn,notice,info,debug}
                        show only the lines of this level or more severe.
  -c, --use-cache       use previous result.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kdmesg -q
kdmesg -x -l warn # the warnings and the errors with their levels
```

### Notes

```text
The information such as [T1] or [C0] is the caller context ID.
Originally, this information is displayed when CONFIG_PRINTK_CALLER=y.
However it is displayed whenever the record has it, because it is useful.
With CONFIG_PRINTK_EXECUTION_CTX=y, the other ID and the task name follow it (e.g., [T1 C0 swapper/0]).

The last text without a newline is not in the ring but in `cont` on v3.5~v5.9, and is shown if the symbol is found.

Simplified dmesg structure (5.10~):

+-----+
| prb |--+
+-----+  |
         |
+--------+
|
+->+-printk_ringbuffer-+  +---------------------->+-prb_desc[]------+
   | desc_ring         |  |                       | state_var       |
   |   count_bits      |  | +->+-printk_info[]-+  | ...             |
   |   descs           |--+ |  | seq           |  +-----------------+
   |   infos           |----+  | ...           |  | state_var       |
   |   head_id         |       +---------------+  | text_blk_lpos   |
   |   tail_id         |       | seq           |  |   begin         |--+
   |   ...             |       | ts_nsec       |  |   next          |--|--+
   | text_data_ring    |       | text_len      |  +-----------------+  |  |
   |   size_bits       |       | facility      |  | ...             |  |  |
   |   data            |--+    | flags, level  |  +-----------------+  |  |
   |   head_lpos       |  |    | caller_id     |                       |  |
   |   tail_lpos       |  |    | dev_info      |                       |  |
   | fail              |  |    +---------------+                       |  |
   +-------------------+  |    | ...           |                       |  |
                          |    +---------------+                       |  |
                          |                                            |  |
                          +->+-data[]-------+                          |  |
                             | id           |                          |  |
                             | text         |                          |  |
                             +--------------+<-------------------------+  |
                             | id           |                             |
                             | text         |                             |
                             +--------------+<----------------------------+
                             | ...          |
                             +--------------+
* The lower bits of state_var are the id of the record, and the top 2 bits are its state. The record of id N is
  prb_desc[N % count] and printk_info[N % count] (count = 1 << count_bits), where seq % count is the same index.
* begin and next of the record are positions in data[] (modulo its size = 1 << size_bits), and the block between
  them begins with the id of the record, followed by the text.

Simplified dmesg structure (3.5~5.9):

+-----------+
| log_buf   |-------->+-log_buffer-----+   ^     ^
+-----------+         | ts_nsec        |   |     |
                      | len            |-->|     |
                      | text_len       |   |     |
                      | ...            |   |     |
                      | text[text_len] |   |     |
                      +----------------+   v     |
+---------------+     | ...            |         |
| log_first_idx |---->+----------------+         |
+---------------+     | ts_nsec        |         |
 =start               | len            |         |    +-------------+
                      | text_len       |         |<---| log_buf_len |
                      | ...            |         |    +-------------+
                      | text[text_len] |         |
                      +----------------+         |
+---------------+     | ...            |         |
| log_next_idx  |---->+----------------+         |
+---------------+     | ts_nsec        |         |
 =end                 | len            |         |
                      | text_len       |         |
                      | ...            |         |
                      | text[text_len] |         |
                      +----------------+         v

Simplified dmesg structure (~3.4):

+-----------+
| log_buf   |-------->+-log_buffer-----+         ^
+-----------+         | text bytes     |         |
                      | ...            |         |
                      | text bytes     |         |
+-----------+         |                |         |    +-------------+
| log_end   |-------->| next write     |         |<---| log_buf_len |
+-----------+         | text bytes     |         |    +-------------+
 % log_buf_len        | ...            |         |
                      | text bytes     |         |
                      +----------------+         v
The buffer is one circular byte array; there are no per-record headers.
log_end is a byte counter; its position in the buffer is log_end % log_buf_len.
```

## `kepitem`

Display the epitems of the epoll instances, and the counters of the watched eventfd and timerfd.

### Syntax

```text
usage: kepitem [-h] [-hh] [-t {auto,eventpoll,epitem,file}] [-p PID] [-T TASK_FILTER] [-f FILTER] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS               the address of struct eventpoll, epitem or file.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -t, --type {auto,eventpoll,epitem,file}
                        the type of ADDRESS. (default: auto)
  -p, --pid PID         select epoll instances owned by this pid.
  -T, --task-filter TASK_FILTER
                        select epoll instances owned by this task_struct address.
  -f, --filter FILTER   comm string REGEXP filter.
  --meta                display layout and discovery information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kepitem
kepitem --pid 1337
kepitem --filter systemd
kepitem --type epitem 0xffff888012340000
```

### Notes

```text
`ready` means that the epitem is on the ready list (rdllist), which epoll_wait() reports from.
`ovf` means that it got ready while rdllist is scanned (`ovflist` is not `-`), so it waits on ovflist instead.
`expires` is the absolute time on the clock of clockid, but on CLOCK_MONOTONIC if a timer of CLOCK_REALTIME is set
with a relative time. It is kept after the timer expires, and it is `-` or 0 while the timer is not set.

Simplified epoll structure:

+-task_struct-+  +->+-files_struct-+  +->+-fdtable---+  +->+-files*[]----+  +->+-file---------+
| ...         |  |  | ...          |  |  | max_fds   |  |  | [0]         |--+  | ...          |
| files       |--+  | fdt          |--+  | fd        |--+  | ...         |     | private_data |--+
| ...         |     | ...          |     | ...       |     | [max_fds-1] |     | ...          |  |
+-------------+     +--------------+     +-----------+     +-------------+     +--------------+  |
                                                                                                 |
+------------------------------------------------------------------------------------------------+
|
|  +-eventpoll---+     +->+-epitem----------------+
+->| mtx         |     |  | rbn                   |--->epitem (the children, sorted by ffd)
   | wq          |     |  | rdllink               |--->eventpoll.rdllist (while ready)
   | poll_wait   |     |  | next                  |--->epitem (the next one on ovflist)
   | rdllist     |     |  | ffd                   |
   | lock        |     |  |   file                |--->file (the watched one)
   | rbr         |-----+  |   fd                  |
   | ovflist     |        | pwqlist               |--------------------------------+
   | ws          |        | ep                    |--->eventpoll (back pointer)    |
   | user        |        | fllink                |                                |
   | file        |        | ws                    |                                |
   | ...         |        | event                 |                                |
   +-------------+        |   events              |                                |
                          |   data                |                                |
                          +-----------------------+                                |
                                                                                   |
   +-------------------------------------------------------------------------------+
   |
   |  +-eppoll_entry-------+
   +->| llink (~v5.10)     |--->eppoll_entry (the next one)
      | next (v5.11~)      |--->eppoll_entry (the next one)
      | base               |--->epitem (back pointer)
      | wait               |
      |   flags            |
      |   private          |
      |   func             |--->ep_poll_callback
      |   entry            |
      | whead              |--+
      +--------------------+  |
                              |
      +-----------------------+---------------+
      |                                       |
      |  +-eventfd_ctx-+                      |  +-timerfd_ctx-------+
      |  | kref        |                      |  | t                 |
      +->| wqh         |                      |  |   tmr (hrtimer)   |
         | count       |                      |  |     ...           |
         | ...         |                      |  |     _softexpires  |
         +-------------+                      |  |     function      |--->timerfd_tmrproc
                                              |  | tintv             |
                                              |  | moffs             |
                                              +->| wqh               |
                                                 | ticks             |
                                                 | clockid           |
                                                 | ...               |
                                                 +-------------------+
```

## `kfilesystems`

Dump filesystems.

### Syntax

```text
usage: kfilesystems [-h] [-hh] [-s] [--meta] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -s, --skip-mount-path
                        skip resolving path.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Columns:
- s_mount: the first mount of the super_block, which may be internal or in another mount namespace.
- (parsed) mount: the mount of mount_point. One in the mount namespace of pid 1 is preferred.
- mount_point: `-` if no mount has a path (e.g., internal mounts), or `???` if it cannot be resolved.
- devname: `(guessed)` is the name guessed from major and minor.
- skipped: not looked up because of `-s`.

Simplified file_systems structure:

                  +-->+-file_system_type-+  +-->+-file_system_type-+  +-->...
                  |   | name             |  |   | name             |  |
+--------------+  |   | ...              |  |   | ...              |  |
| file_systems |--+   | next (~v7.1)     |--+   | next (~v7.1)     |--+
+--------------+  +-->| list (v7.2~)     |----->| list (v7.2~)     |-->...
                      | fs_supers        |--+   | fs_supers        |
                      | ...              |  |   | ...              |
                      +------------------+  |   +------------------+
                                            |
   +----------------------------------------+
   |
   |   +-super_block-+   +-super_block-+         +-->+-mount--------------------+
   |   | s_list      |   | s_list      |         |   | ...                      |
   |   | ...         |   | ...         |         |   | mnt                      |
   |   | s_mounts    |   | s_mounts    |---------+   |   mnt_root               |
   |   | ...         |   | ...         |         |   |   ...                    |
   +-->| s_instances |-->| s_instances |-->...   |   | ...                      |
       | ...         |   | ...         |         +-->| mnt_instance (~v6.17)    |-->...
       +-------------+   +-------------+             | mnt_next_for_sb (v6.18~) |-->...
                                                     | ...                      |
                                                     +--------------------------+
file_systems points to the top of file_system_type (~v7.1) or to its list (v7.2~), and s_mounts points to
mnt_instance (~v6.17) or to the top of the mount (v6.18~).
```

## `kio-uring`

Display the kernel-side io_uring object graph.

### Syntax

```text
usage: kio-uring [-h] [-hh] [-t {auto,ctx,request,file}] [-p PID] [-f FD] [--no-requests] [--meta] [-n] [-v] [-q] [ADDRESS]

positional arguments:
  ADDRESS               the address of struct io_ring_ctx, io_kiocb or file.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -t, --type {auto,ctx,request,file}
                        the type of ADDRESS. (default: auto)
  -p, --pid PID         select rings owned by this pid.
  -f, --fd FD           select this ring fd (requires --pid).
  --no-requests         do not walk pending request lists.
  --meta                display layout and discovery information.
  -n, --no-pager        do not use the pager.
  -v, --verbose         show request flags, user_data and file_path.
  -q, --quiet           show result only.
```

### Examples

```gdb
kio-uring
kio-uring --pid 1337 --fd 4
kio-uring --type ctx 0xffff888012340000
kio-uring --type request 0xffff888056780000 -v
```

### Notes

```text
Without the debug information (vmlinux or ktypes-load), only the rings are shown and `--type request` fails.
`requests` does not have the ones given to io-wq (e.g., IOSQE_ASYNC, statx and fsync), queued or running there.
`refs` is `-` for a request without REQ_F_REFCOUNT, whose refs is not counted (a stale value).
`buffer` is `-` for a request that holds neither a registered nor a provided buffer (a stale value).
`callback` is a stale value (e.g., of the previous request using the same io_kiocb) unless a work is queued.

Simplified io_uring structure:

+-task_struct-+  +->+-files_struct-+  +->+-fdtable---+  +->+-files*[]----+  +->+-file---------+
| ...         |  |  | ...          |  |  | max_fds   |  |  | [0]         |--+  | ...          |
| files       |--+  | fdt          |--+  | fd        |--+  | ...         |     | private_data |--+
| ...         |     | ...          |     | ...       |     | [max_fds-1] |     | ...          |  |
| io_uring    |--+  +--------------+     +-----------+     +-------------+     +--------------+  |
| ...         |  |                                                                               |
+-------------+  |  +-io_uring_task--------+                                                     |
                 +->| last                 |---------------------------------------------------->+
                    | io_wq                |--->io-wq workers                                    |
                    | registered_rings[16] |--->file (anon_inode:[io_uring])--->private_data---->+
                    | xa                   |--->io_tctx_node--->ctx----------------------------->+
                    +----------------------+                                                     |
                                                                                                 |
+------------------------------------------------------------------------------------------------+
|
|  +-io_ring_ctx--------------------+
+->| flags (IORING_SETUP_*)         |
   | rings                          |--->io_rings (SQ/CQ head and tail, cqes[], sq_array[])
   | sq_array                       |--->sq_array[] in io_rings (none with NO_SQARRAY)
   | sq_sqes                        |--->io_uring_sqe[] (0x40 bytes each, 0x80 with SQE128)
   | file_table                     |--->io_rsrc_node--->file
   | buf_table                      |--->io_rsrc_node--->io_mapped_ubuf
   | io_bl_xa (io_buffers)          |--->io_buffer_list (provided buffers)--->buf_ring
   | cancel_table (cancel_hash)     |--->io_kiocb (POLL_ADD or armed poll)
   | futex_list, waitid_list, ...   |--->io_kiocb (v6.7~)
   | iopoll_list, defer_list, ...   |--->io_kiocb--->link--->io_kiocb
   | submitter_task                 |--->task_struct
   | sq_data                        |--->io_sq_data--->thread (SQPOLL)
   +--------------------------------+

`last` and the entries of `xa` are the file of the ring on ~v5.11.
```

## `kipcs`

Dump IPC information (System V semaphores, message queues and shared memory).

### Syntax

```text
usage: kipcs [-h] [-hh] [-v] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -v, --verbose       dump the beginning of msg_msg.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n.

Simplified ipc structure:

+-task_struct-+  +-->+-nsproxy--+  +-->+-ipc_namespace-+
| ...         |  |   | ...      |  |   | ...           |
| nsproxy     |--+   | ipc_ns   |--+   | ids[0] (sem)  |
| ...         |      | ...      |      |   ...         |
+-------------+      +----------+      |   ipcs_idr    |
                                       |     xa_head   |-->xarray-->+-sem_array-+
                                       |     ...       |            | ...       |
                                       | ids[1] (msg)  |            +-----------+
                                       |   ...         |
                                       |   ipcs_idr    |
                                       |     xa_head   |-->xarray-->+-msg_queue-+
                                       |     ...       |            | ...       |
                                       | ids[2] (shm)  |            +-----------+
                                       |   ...         |
                                       |   ipcs_idr    |
                                       |     xa_head   |-->xarray-->+-shmid_kernel-+
                                       |     ...       |            | ...          |
                                       | ...           |            +--------------+
                                       +---------------+
```

## `kirq`

Dump IRQ (interrupt request) information.

### Syntax

```text
usage: kirq [-h] [-hh] [--meta] [-n] [-v] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -v, --verbose       also show unused IRQs, the count, the flow handler and the affinity.
  -q, --quiet         show result only.
```

### Notes

```text
Simplified irq structure:

+-irq_desc_tree(~6.4)-+   +--->+-radix/xa node---+   +--->+-irq_desc------+
| lock                |   |    | shift           |   |    | ...           |
| flags               |   |    | ...             |   |    | irq_data      |
| rnode/xa_head       |---+    | count           |   |    |   irq         |
+---------------------+        | ...             |   |    |   hwirq       |
                               | slots[0]        |---+    |   chip        |--->name
                               | slots[1]        |   ^    |   ...         |
                               | ...             |   |    | kstat_irqs    |--->per-cpu count
                               | slots[15 or 63] |   |    | handle_irq    |
                               | ...             |   |    | action        |---+
                               +-----------------+   |    | ...           |   |
                                                     |    +---------------+   |
+-sparse_irqs(6.5~)-+   +-->+-maple_node------+      |                        |
| ...               |   |   | ...             |      |    +-irqaction-+<------+
| ma_root           |---+   | mr64|ma64|alloc |      |    | handler   |
| ...               |       |   ...           |      |    | ...       |
+-------------------+       |   slot[]        |------+    | next      |--->irqaction (shared IRQ)
                            +-----------------+      |    | thread_fn |
                                                     |    | name      |
+-irq_desc[NR_IRQS] (CONFIG_SPARSE_IRQ=n)-+          |    +-----------+
| irq_desc[0], irq_desc[1], ...           |----------+
+-----------------------------------------+
```

## `kkeyring`

Display the keyrings referenced by tasks or every key (like /proc/keys), or inspect an arbitrary struct key.

### Syntax

```text
usage: kkeyring [-h] [-hh] [-p PID] [-T TASK_FILTER] [-f FILTER] [-d MAX_DEPTH] [--max-keys MAX_KEYS] [--meta] [-n] [-v] [-q] [-a | KEY_ADDR]

positional arguments:
  KEY_ADDR              inspect this `struct key` directly instead of walking task credentials.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -a, --all-keys        list every key in key_serial_tree (as /proc/keys does) instead of walking task credentials.
  -p, --pid PID         filter by task pid.
  -T, --task-filter TASK_FILTER
                        filter by specific task_struct address.
  -f, --filter FILTER   comm string REGEXP filter.
  -d, --max-depth MAX_DEPTH
                        maximum nested keyring depth, up to 100 (default: 6).
  --max-keys MAX_KEYS   maximum number of keys to walk (default: 0x1000).
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -v, --verbose         display ownership and internal key details, and the tasks with the same keyrings.
  -q, --quiet           show result only.
```

### Examples

```gdb
kkeyring -p 1337
kkeyring -p 1337 -v
kkeyring -f 'bash$'
kkeyring 0xffff888012345000
kkeyring -a
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified keyring structures:

[v3.8~]
+-task_struct-+    +-cred-------------+
| cred        |--->| session_keyring  |----+
+-------------+    | process_keyring  |----+
                   | thread_keyring   |----+--->struct key
                   | request_key_auth |----+
                   +------------------+
[~v3.7]
+-task_struct-+    +-cred-------------+
| cred        |--->| thread_keyring   |---------------------------->struct key
+-------------+    | request_key_auth |---------------------------->struct key
                   | tgcred           |--->+-thread_group_cred-+
                   +------------------+    | session_keyring   |--->struct key
                                           | process_keyring   |--->struct key
                                           +-------------------+
+-key----------------------------+
| usage                          |
| serial                         |
| type (~v3.12)                  |
| expiry                         |
| uid, gid, perm                 |
| datalen                        |
| state (v4.14~, stable)         |
| flags                          |
| type (v3.13~)                  |
| description                    |
| payload.subscriptions (~v3.12) |---->struct keyring_list
| payload.data[0] (auth key)     |---->struct request_key_auth
| keys.root (v3.13~)             |---->assoc_array_ptr
+--------------------------------+

+-request_key_auth------+
| rcu (v5.3~)           |
| usage (v7.2~, stable) |
| target_key            |---->struct key (being constructed)
| dest_keyring          |---->struct key
| cred                  |---->struct cred (requester)
| callout_info          |
| callout_len           |
| pid                   |---->struct pid (some stable kernels; pid_t in the others)
| op[8] (v5.0~, stable) |
+-----------------------+

[~v3.12]
+-keyring_list-+
| nkeys        |
| keys[]       |---->struct key ...
+--------------+

[v3.13~]
keys.root ---> assoc_array_ptr (tagged)
                +-- leaf -----> struct key (bit 1 is set if it is a keyring)
                +-- node -----> +-assoc_array_node-----+
                |               | slots[16]            |---> assoc_array_ptr ...
                |               +----------------------+
                +-- shortcut -> +-assoc_array_shortcut-+
                                | next_node            |---> assoc_array_ptr
                                +----------------------+

The request-key authorisation key held by an upcall helper is shown as the `request` root.
```

## `kkvm`

Display the KVM virtual machines, vcpus, VMCS (VMCB) and EPT (NPT) roots of the L1 kernel.

### Syntax

```text
usage: kkvm [-h] [-hh] [-p PID] [-w] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -p, --pid PID       select VMs owned by this pid.
  -w, --walk          pass the EPT (NPT) root of each VM to pagewalk.
  --meta              display layout and discovery information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kkvm
kkvm --pid 1337
kkvm --walk
```

### Notes

```text
`shadow` means the shadow paging (ept=0 or npt=0), whose root depends on the page table of the guest.
The fd `-` means a vcpu whose fd is closed, which is still in the VM (kvm->vcpus[], or vcpu_array of v5.17~).
It is `?` with --pid, since another process may have the fd.
`nested` means vmcs02 and the nested EPT root that run a guest of the guest. The next row is vmcs01 and its EPT root.
A CPU running a vcpu shows the registers of the guest (L2) to gdb, so select another CPU (`thread N`) first.

Simplified KVM structure:

+-task_struct-+  +->+-files_struct-+  +->+-fdtable---+  +->+-files*[]----+  +->+-file---------+
| ...         |  |  | ...          |  |  | max_fds   |  |  | [0]         |--+  | ...          |
| files       |--+  | fdt          |--+  | fd        |--+  | ...         |     | private_data |--+
| ...         |     | ...          |     | ...       |     | [max_fds-1] |     | ...          |  |
+-------------+     +--------------+     +-----------+     +-------------+     +--------------+  |
                                                                                                 |
   +-------------------(anon_inode:kvm-vm)-------------------+------(anon_inode:kvm-vcpu:N)------+
   |                                                         |
   |  +-kvm--------+     +-vcpu_vmx------------------------+ |     +-vcpu_svm-------------+
   +->| mmu_lock   |<-+  | vcpu (struct kvm_vcpu)          |<+---->| vcpu                 |
      | slots_lock |  +--|   kvm                           |       |   ...                |
      | mm         |     |   vcpu_id                       |       | vmcb                 |--->VMCB
      | ...        |     |   arch                          |       | ...                  |    nested_cr3 (NPT root)
      +------------+     |     root_mmu (mmu ~v4.19)       |       +----------------------+
                         |       root.hpa (root_hpa ~v5.17)|--->EPT root (physical)
                         |   ...                           |
                         | vmcs01                          |<-+
                         |   vmcs                          |--|--->VMCS
                         |   ...                           |  |
                         | loaded_vmcs                     |--+ (vmcs02 for the nested guest)
                         | ...                             |
                         +---------------------------------+
```

## `klocks`

Display mutex/rwsem owners, the locks held by each task and file locks. Useful for investigating hangs and deadlocks.

### Syntax

```text
usage: klocks [-h] [-hh] [-p PID] [-T TASK_FILTER] [-f FILTER] [-F] [--meta] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -p, --pid PID         select the held locks of this task pid (including threads).
  -T, --task-filter TASK_FILTER
                        select the held locks of this task_struct address.
  -f, --filter FILTER   comm string REGEXP filter.
  -F, --file-locks      display the file locks (POSIX, OFD, flock and lease) on the open files like /proc/locks.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
klocks                              # list task->held_locks
klocks --pid 1337
klocks -f getty
klocks --file-locks                 # list the file locks
```

### Notes

```text
This command requires CONFIG_LOCKDEP=y, except for --file-locks.
--file-locks requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
State: held=holding the lock, waiting=waiting to acquire it, ?=unknown.
The file locks are shown like /proc/locks, where `->` marks a request blocked by the lock above.
The locks on the files that no fd reaches (e.g., in flight by SCM_RIGHTS) are marked `(no fd)`.

Simplified lock structures:

                               +--->+-task_struct-----------------+
+-mutex/rw_semaphore-+         |    | pid, comm                   |
| owner              |---------+    | lockdep_depth               |
| ...                |              | held_locks[]                |
| dep_map            |<---------+   |   +-held_lock------------+  |
+--------------------+          +---|---| instance             |  |
                                    |   | acquire_ip           |--|-->acquisition site
                                    |   | read, trylock        |  |
                                    |   +----------------------+  |
                                    +-----------------------------+

Simplified file lock structures:

+-inode---+     +-file_lock_context-+     +-file_lock------------+
| i_flctx |---->| flc_flock         |---->| fl_list              |
| ...     |     | flc_posix         |     | fl_blocked_requests  |---->file_lock (blocked request)
+---------+     | flc_lease         |     | fl_flags, fl_type    |
                +-------------------+     | fl_pid               |
                                          | fl_file              |
                                          | fl_start, fl_end     |
                                          +----------------------+
```

## `klsm`

Dump the registered Linux Security Module hooks.

### Syntax

```text
usage: klsm [-h] [-hh] [-a] [--task] [-p PID] [-T TASK_FILTER] [-f FILTER] [-v] [--meta] [-n] [-q] [HOOK ...]

positional arguments:
  HOOK                  the hook point name, or a part of it. (e.g., file_open)

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -a, --all             also show the hook points that have no callback.
  --task                show the LSM security blobs of each task instead of the hooks.
  -p, --pid PID         with --task, filter by task pid (implies -v).
  -T, --task-filter TASK_FILTER
                        with --task, filter by specific task_struct address (implies -v).
  -f, --filter FILTER   with --task, comm string REGEXP filter (implies -v).
  -v, --verbose         with --task, decode the blobs of the open files of each task too.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
klsm                   # list every hook point that has a callback
klsm file_open         # list the callbacks of the hook points matching `file_open`
klsm -a                # list every hook point including the empty ones
klsm --task            # list the security blob and the LSM labels of each task
klsm --task -p 1337    # decode the blobs of the task, its cred and its open files and inodes
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified LSM structure:

+-security_ops(~v4.1)-+
| name[]              |
| ptrace_access_check |--> callback
| ptrace_traceme      |--> callback
| ...                 |
+---------------------+

+-security_hook_heads(v4.2~)-+     +-security_hook_list--+
| ptrace_access_check        |---->| list                |--> next hook_list
| ptrace_traceme             |     | head                |--> the head at the left
| ...                        |     | hook                |--> callback
+----------------------------+     | lsm (v4.12~)        |--> "selinux"
                                   +---------------------+

+-__SCK__lsm_static_call_<hook>_<N>(v6.12~)-+
| func                                      |--> callback
+-------------------------------------------+

Simplified security blob structure (`--task`):

+-task_struct-+                    +-cred-----+     +-file-------+    +-inode------+
| security    |--> blob (v4.17~)   | ...      |     | ...        |    | i_sb       |
| cred        |------------------->| security |-+   | f_security |-+  | i_mapping  |
+-------------+                    +----------+ |   +------------+ |  | i_security |-+
                                                |                  |  +------------+ |
   +-blob--------------+ <----------------------+------------------+-----------------+
   | part of LSM A     | <-- offset from <lsmA>_blob_sizes.lbs_*
   | part of LSM B     | <-- offset from <lsmB>_blob_sizes.lbs_*
   +-------------------+
```

## `kmod`

Display kernel module list.

### Syntax

```text
usage: kmod [-h] [-hh] [-s | -a] [--symbol-unsort] [-f FILTER] [--meta] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -s, --resolve-symbol  try to resolve symbols.
  -a, --apply-symbol    try to apply symbol in the form 'module_name.symbol'.
  --symbol-unsort       print resolved symbols without sorting by address (with -s).
  -f, --filter FILTER   REGEXP filter.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kmod -q
kmod -s -f virtio_net # display the symbols of virtio_net
kmod -a               # add the symbols of all the modules to GDB without the .ko files
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n.
-s and -a require CONFIG_KALLSYMS=y, and also CONFIG_KALLSYMS_ALL=y for the data symbols.
A module which is not `Live` in /proc/modules is shown with its state: `Loading`, `Unloading` or `Unformed`
(being set up or freed, and not listed in /proc/modules).

Simplified module structure:

                   +-module-------------------------+
+-modules-----+    | ...                            |
| list_head   |--->| list                           |--->...
+-------------+    | name[]                         |
                   | ...                            |
                   | mem[] (v6.4~)                  |
                   |     base                       |
                   |     size                       |
                   |     ...                        |
                   | core_layout (v4.5~v6.3)        |
                   |     base                       |
                   |     size                       |
                   |     text_size                  |
                   |     ro_size                    |
                   |     ro_after_init_size (v4.8~) |
                   |     ...                        |
                   | init_layout (v4.5~v6.3)        |
                   | data_layout (v5.19~v6.3, PPC32)|
                   | module_init    (~v4.4)         |
                   | module_core    (~v4.4)         |
                   | init_size      (~v4.4)         |
                   | core_size      (~v4.4)         |
                   | init_text_size (~v4.4)         |  +-->+-mod_kallsyms---+
                   | core_text_size (~v4.4)         |  |   | symtab         |
                   | ...                            |  |   | num_symtab     |
                   | kallsyms (v4.5~)               |--+   | strtab         |
                   | symtab         (~v4.4)         |      | typetab (v5.2~)|
                   | num_symtab     (~v4.4)         |      +----------------+
                   | strtab         (~v4.4)         |
                   | ...                            |
                   +--------------------------------+

Notes for -a option:
- You can check the added symbols with the `symbols` command.
- Added symbols are in the format `module_name.symbol` to avoid collisions.
  When used from the command line, they must be enclosed in single quotes.
  e.g., `p &'virtio_net.__this_module'`, `x/10i 'virtio_net.start_xmit'`
```

## `kmount`

Dump the mount tree of each mount namespace.

### Syntax

```text
usage: kmount [-h] [-hh] [-p PID | -T TASK | -a] [-t] [-v] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -p, --pid PID       dump the mount namespace of this pid.
  -T, --task TASK     dump the mount namespace of this task_struct.
  -a, --all           dump every mount namespace.
  -t, --tasks         list the tasks of each mount namespace.
  -v, --verbose       also show mnt_id, peer_group, mnt_master and propagation.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
kmount
kmount --pid 1337
kmount --all --tasks
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Mount namespaces are inferred from mounts reachable through tasks, so namespaces with no task are invisible.
Use `kfilesystems` to see filesystem types and all their `super_block`s, mounted or not.
`ro(sb)` in mnt_flags is a mount that is rw itself, but whose `super_block` is read-only.

The tree in no mount namespace is shown as:
- detached mount tree: detached by `umount -l`, but still used by a task.
- internal mount tree: used only by the kernel itself.

The mark after mount_point:
- (outside-root): the mount is outside `task->fs->root` of `--pid/--task`, so the path is from the root of the tree.
- (disconnected), (unreadable), (cyclic): the path is partial (see the note of `kpath`).

The mark in propagation of `-v`:
- `?` (e.g., `?shared`): unknown.
- (list mismatch): the flags disagree with the links of mnt_share and mnt_slave.

Simplified mount tree structure:

+-task_struct--+     +-fs_struct-+     +-path----+
| ...          |     | ...       |     | mnt     |--+
| fs           |---->| root      |---->| dentry  |  |
| ...          |     | pwd       |     +---------+  |
+--------------+     +-----------+                  |
                                                    |
    +-----------------------------------------------+
    |
    v
+-mount----------+<-+     +-mount----------+<-+     +-mount----------+
| mnt_parent     |--+<----| mnt_parent     |  +<----| mnt_parent     |
| mnt_mountpoint |     +--| mnt_mountpoint |     +--| mnt_mountpoint |
| mnt (vfsmount) |     |  | mnt (vfsmount) |     |  | mnt (vfsmount) |
|   mnt_root     |     |  |   mnt_root     |     |  |   mnt_root     |
|   mnt_sb       |-+   |  |   mnt_sb       |     |  |   mnt_sb       |
|   mnt_flags    | |   |  |   mnt_flags    |     |  |   mnt_flags    |
| mnt_mounts     |-|-+ |  | mnt_mounts     |--+  |  | mnt_mounts     |
| mnt_child      | | +-|->| mnt_child      |  +--|->| mnt_child      |
| mnt_devname    | |   |  | mnt_devname    |     |  | mnt_devname    |
+----------------+ |   |  +----------------+     |  +----------------+
                   |   +-->dentry                +-->dentry
                   v
            +-super_block-+     +-file_system_type-+
            | ...         |     | name             |-->"ext4"
            | s_type      |---->| ...              |
            | ...         |     +------------------+
            +-------------+
```

## `knetdev`

Dump net device information.

### Syntax

```text
usage: knetdev [-h] [-hh] [--meta] [-v] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display offset information.
  -v, --verbose       display driver and queue details.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Notes

```text
Simplified net_device structure:

                     +-net_device--------+    +-net_device--------+
                     | ... (v6.8~)       |    | ... (v6.8~)       |
+-net-----------+    | name[]            |    | name[]            |
| ...           |    | ...               |    | ...               |
| dev_base_head |--->| dev_list          |--->| dev_list          |--->...
| ...           |    | ...               |    | ...               |
+---------------+    +-------------------+    +-------------------+
```

## `knft`

Dump the nftables (netfilter) object graph.

### Syntax

```text
usage: knft [-h] [-hh] [-R] [-E] [-F FAMILY] [-T NAME] [-k {chain,set,object,flowtable}] [-N NAME] [-H HANDLE] [--net NET] [-v] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS               reverse-lookup: report an exact/containing known nftables object, or the nearest known object below it.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -R, --no-rules        do not decode or render rules and expressions.
  -E, --no-elements     do not decode or render set elements.
  -F, --family FAMILY   only show tables of this family (inet, ip, ip6, arp, bridge, netdev).
  -T, --table NAME      only show tables with this name.
  -k, --kind {chain,set,object,flowtable}
                        only show this kind of table child. It can be specified multiple times.
  -N, --name NAME       only show chains, sets, objects and flowtables with this name.
  -H, --handle HANDLE   only show the rule with this handle (implies `-k chain`).
  --net NET             only show the network namespace with this struct net address or ns inode number.
  -v, --verbose         show object attributes, hooks and expression contents.
  --meta                display discovery information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
knft                          # dump the whole nftables object graph
knft -R                       # dump the graph without rules and expressions
knft -E                       # dump the graph without set elements
knft -F inet -T filter -k set # show only the sets of the inet table `filter`
knft -T filter -N input -v    # show chain `input` with attributes, hook and expressions
knft -T filter -H 12 -v       # show rule handle 12 and its decoded expressions
knft --net 4026531840         # show only the network namespace net:[4026531840]
knft 0xffff888012345600       # find which nftables object owns this address
```

### Notes

```text
Simplified nftables structure:

+-nftables_pernet-+   +-nft_table---+   +-nft_chain--+   +-nft_rule_blob-+
| tables          |-->| list        |   | blob_gen_0 |-->| size          |
| ...             |   | chains      |-->| list       |   | data[]        |
+-----------------+   | sets        |   | name       |   +-------+-------+
                      | objects     |   +------------+           |  (one nft_rule_dp per rule)
                      | flowtables  |                            v
                      | name        |                     +-nft_rule_dp-+
                      +-------------+                     | is_last     |
                                                          | dlen,handle |
                                                          | data[]      |--> +-nft_expr-+
                                                          +-------------+    | ops      |--> type->name
                                                                             +----------+
```

## `kops`

Display the members of commonly used function tables (like struct file_operations) in the kernel.

### Syntax

```text
usage: kops [-h] [-V VERSION] [-n] [-q] STRUCT_NAME [ADDRESS]

positional arguments:
  STRUCT_NAME           the structure name.
  ADDRESS               the address interpreted as ops.

options:
  -h, --help            show this help message and exit
  -V, --version VERSION
                        use a specific kernel version. (default: detected kernel version)
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kops file_operations
kops -V 6.6.0 file_operations
kops file_operations 0xffffffff82224b40
```

### Notes

```text
Reading values requires debug information or a known kernel config for conditional members.
Without debug information, CONFIG_RANDSTRUCT=n is required for the structures it reorders
(file_operations, proc_ns_operations, proc_ops, tty_operations, and those of function pointers only).
`-V` without ADDRESS lists the members of the upstream kernel (not those of Android, Ubuntu and Debian).

Currently it supports from 3.0 to 7.3.4.

Supported structures:
  address_space_operations, ata_port_operations, block_device_operations, btf_kind_operations,
  clk_ops, configfs_group_operations, configfs_item_operations, damon_operations,
  dentry_operations, dev_pm_ops, dma_buf_ops, export_operations,
  file_operations, fs_context_operations, inode_operations, kobj_ns_type_operations,
  media_entity_operations, movable_operations, net_device_ops, page_ext_operations,
  parport_operations, pernet_operations, pipe_buf_operations, proc_ns_operations,
  proc_ops, regulator_ops, seq_operations, smp_operations,
  super_operations, tty_ldisc_ops, tty_operations, tty_port_operations,
  ucsi_operations, vm_operations_struct
```

## `kpacket`

Display the rings (pg_vec) of AF_PACKET sockets and the AF_NETLINK sockets.

### Syntax

```text
usage: kpacket [-h] [-hh] [-p PID] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -p, --pid PID       select the sockets of this pid.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kpacket -q
kpacket --pid 1337
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
The fanout of packet_sock is shown only with the debug information.
The head of the rx_ring of TPACKET_V3 is the current block (`blk N`), since V3 does not use `head`.

Simplified AF_PACKET structure:

+-packet_sock---------+
| sk                  |
| fanout              |--->packet_fanout (id, type, flags, num_members)
| ...                 |     +-pgv[]--+     +-block (2^pg_vec_order pages)-+
| rx_ring             |  +->| buffer |---->| frame (frame_size)           |
|   pg_vec            |--+  | buffer |--+  | frame                        |
|   head              |     | ...    |  |  | ...                          |
|   frames_per_block  |     +--------+  |  +------------------------------+
|   frame_size        |                 +->+-block------------------------+
|   frame_max         |                    | ...                          |
|   pg_vec_order      |                    +------------------------------+
|   pg_vec_pages      |
|   pg_vec_len        |
|   ...               |
|   prb_bdqc          |
|     ...             |
|     kactive_blk_num |  (the current block of TPACKET_V3)
|     ...             |
| tx_ring             |
|   ...               |
| ...                 |
| tp_version          |
| ...                 |
| prot_hook           |
|   func              |--->packet_rcv, tpacket_rcv (while rx_ring is set up) or packet_rcv_spkt
|   af_packet_priv    |--->packet_sock
|   ...               |
+---------------------+

Simplified AF_NETLINK structure:

+-netlink_sock----+
| sk              |
|   ...           |
|   sk_protocol   |
|   ...           |
| flags (v6.6~)   |
| portid          |
| dst_portid      |
| dst_group       |
| ...             |
| ngroups         |
| groups          |--->unsigned long[] (the bitmap of the subscribed groups)
| ...             |
| wait            |
| ...             |
+-----------------+

Only AF_PACKET and AF_NETLINK sockets are shown. Use `ksock` for the others such as TCP and UDP.
```

## `kpagecache`

Dump the cached contents of a file from its inode.

### Syntax

```text
usage: kpagecache [-h] [-hh] [-o FILE] [-d | -t] [-s SIZE] [--head-offset HEAD_OFFSET] [--meta] [-n] [-q] [INODE]

positional arguments:
  INODE                 the address of struct inode.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -o, --output FILE     save cached bytes to this file on the GDB host.
  -d, --dump            also show the cached bytes as an xxd dump.
  -t, --text            show the cached bytes as UTF-8 text.
  -s, --size SIZE       override inode->i_size.
  --head-offset HEAD_OFFSET
                        offsetof(address_space, i_pages.xa_head, i_pages.rnode or page_tree.rnode).
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kpagecache 0xffff888003b0a000
kpagecache 0xffff888003b0a000 -d
kpagecache 0xffff888003b0a000 -t
kpagecache 0xffff888003b0a000 -o /tmp/cached-file.bin
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
Uncached or unreadable ranges are reported and left as holes (read as zero) in the output file.
A hole in the output does not prove that the original file contains zeros there.

Simplified page cache structure:

+-inode-----+     +-address_space----------+
| ...       |  +->| host                   |--->inode
| i_mapping |--+  | i_pages (v4.20~)       |
| i_size    |     |   xa_head              |--+
| ...       |     | page_tree / i_pages    |  |
+-----------+     |   rnode                |--+
                  | ...                    |  |
                  +------------------------+  |
                                              v
                         xarray / radix_tree entries
                                              |
                                              v
                                       +-page / folio-+
                                       | flags        |
                                       | mapping      |--->address_space
                                       | index        |--->file offset / PAGE_SIZE
                                       | ...          |
                                       +--------------+
```

## `kpath`

Reconstruct the pathname of a dentry, path, file, mount or inode.

### Syntax

```text
usage: kpath [-h] [-hh] [-t {auto,dentry,path,file,mount,vfsmount,inode}] [-p PID | -T TASK] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS               the address of struct dentry, path, file, mount, vfsmount or inode, or an absolute pathname.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -t, --type {auto,dentry,path,file,mount,vfsmount,inode}
                        the type of ADDRESS. (default: auto)
  -p, --pid PID         resolve the path as the task of this pid sees it.
  -T, --task TASK       resolve the path as this task_struct sees it.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kpath 0xffff888003b0a000
kpath --pid 1 0xffff888003b0a000
kpath --type path 0xffff888003b0a000  # the address of struct path, not a pathname
kpath /etc/passwd
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

A pathname is looked up in the dentry cache, so access it in the guest first (e.g., `ls -l PATHNAME`).
It is looked up from the root of pid 1, or that of `--pid/--task` (e.g., for a container).
No symbolic link is followed.

Status:
- normal: the path reaches the root.
- ambiguous: multiple mounts reach the bare dentry, and each line is the path through one of them.
- outside-root: the target lies outside `task->fs->root` of `--pid/--task`, so the path reaches the global root.
- detached: the path reaches the root of a mount tree in no mount namespace (e.g., after `umount -l`).
- disconnected: the walk stops at the root of a filesystem, which is not the root of the mount.
  It is normal for a pseudo file (e.g., pipe, socket, memfd and eventfd), and another file is out of its bind mount.
- no-mount: no reachable mount holds the bare dentry, which is normal for pseudo-filesystems or unmounted mounts.
- unreadable: the walk stops at an unreadable dentry or mount, and `???/` precedes the partial path.
- cyclic: the walk stops at a loop of dentries or mounts.

`(negative)` after the path is a dentry without an inode, which caches a name that does not exist.

Simplified path structure:

+-file-----------+     +-path----+
| ...            |     | mnt     |--+
| f_path         |---->| dentry  |--|--+
| ...            |     +---------+  |  |
+----------------+                  |  |
                                    |  |
    +-------------------------------+  |
    |                                  |
    v                                  v
+-mount----------+<-+     +----------->+-dentry-----+
| mnt_hash       |  |     |            | ...        |
| mnt_parent     |--+     |            | d_parent   |-->dentry
| mnt_mountpoint |--------+            | ...        |
| mnt (vfsmount) |                     | d_name     |
|   mnt_root     |-------------------->|   name     |-->"foo"
|   mnt_sb       |-->super_block       | d_inode    |-->inode
| ...            |                     | d_iname    |
| mnt_mounts     |--+                  | ...        |
| mnt_child      |  |                  | d_alias    |<--inode->i_dentry
+----------------+  +-->child mounts   +------------+
```

## `kpcidev`

Dump the PCI devices.

### Syntax

```text
usage: kpcidev [-h] [--meta] [-n] [-v] [-q]

options:
  -h, --help      show this help message and exit
  --meta          display offset information.
  -n, --no-pager  do not use the pager.
  -v, --verbose   enable verbose mode.
  -q, --quiet     enable quiet mode.
```

### Notes

```text
Simplified pci_dev structure:

+----------------+   +-pci_bus--------+
| pci_root_buses |-->| node.next      |-->...
+----------------+   | node.prev      |
                     | parent         |    +-pci_dev----------+
                     | children.next  | +->| bus_list.next    |-->...
                     | children.prev  | |  | bus_list.prev    |
                     | devices.next   |-+  | ...              |
                     | devices.prev   |    | vendor           |
                     | ...            |    | device           |
                     | dev            |    | subsystem_vendor |
                     |   kobj         |    | subsystem_device |
                     |     name       |    | class            |
                     | ...            |    | revision         |
                     +----------------+    | dev              |
                                           |   kobj           |
                                           |     name         |
                                           | ...              |
                                           | +-resource[0]-+  |
                                           | | start       |  |
                                           | | end         |  |
                                           | | name        |  |
                                           | | flags       |  |
                                           | | ...         |  |
                                           | +-resource[1]-+  |
                                           | | ...         |  |
                                           | +-------------+  |
                                           | | ...         |  |
                                           | +-------------+  |
                                           | ...              |
                                           +------------------+
```

## `kpipe`

Dump pipe information.

### Syntax

```text
usage: kpipe [-h] [-hh] [-i INODE_FILTER] [-f FILE_FILTER] [-r] [--meta] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -i, --inode-filter INODE_FILTER
                        filter by specific struct inode.
  -f, --file-filter FILE_FILTER
                        filter by specific struct file.
  -r, --rescan          do not use cached offset.
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kpipe -q
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

Simplified pipe structure:

+-task_struct-+  +->+-files_struct-+  +->+-fdtable---+  +->+-files*[]----+  +->+-file------+
| ...         |  |  | ...          |  |  | max_fds   |  |  | [0]         |--+  | ...       |
| files       |--+  | fdt          |--+  | fd        |--+  | ...         |     | f_path    |
| ...         |     | ...          |     | ...       |     | [max_fds-1] |     |   dentry  |---+
+-------------+     +--------------+     +-----------+     +-------------+     | ...       |   |
                                                                               +-----------+   |
                                                                                               |
+----------------------------------------------------------------------------------------------+
|
|  +-dentry---+  +->+-inode-----+  +->+-pipe_inode_info--------+  +->+-pipe_buffer-+
|  | ...      |  |  | ...       |  |  | ...                    |  |  | page        |--->page
+->| d_inode  |--+  | i_pipe    |--+  | head, tail (v5.5~)     |  |  | offset      |
   | ...      |     | ...       |     | max_usage (v5.5~)      |  |  | len         |
   +----------+     +-----------+     | ring_size (v5.5~)      |  |  | ...         |
                                      | nrbufs, curbuf (~v5.4) |  |  +-------------+
                                      | buffers (~v5.4)        |  |  | page        |--->page
                                      | ...                    |  |  | offset      |
                                      | bufs                   |--+  | len         |
                                      | ...                    |     | ...         |
                                      +------------------------+     +-------------+
                                                                     | ...         |
                                                                     +-------------+
```

## `kprocfs`

Display the proc_dir_entry tree. It helps to find the entries a rootkit hides.

### Syntax

```text
usage: kprocfs [-h] [-hh] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kprocfs -q
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
The tree is read from proc_root instead of readdir, so an entry hidden by hooking readdir or lookup is listed.
/proc/net is another tree for each network namespace (net->proc_net). The one of init_net is shown.

Simplified proc_dir_entry structure:

[v3.19~]
+-proc_root-----+        +-proc_dir_entry-+        +-proc_dir_entry-+
| proc_iops     |        | proc_iops      |        | ...            |
| proc_ops      |        | proc_ops       |        | parent         |
| ...           |        | ...            |        | subdir         |
| parent        |        | parent         |        | subdir_node    |<-+
| subdir        |---+    | subdir         |        |   ...          |  |
| subdir_node   |   +--->| subdir_node    |        | name           |  |
| name          |        |   rb_right     |---+    | mode           |  |
| mode          |        |   rb_left      |   |    +----------------+  |
+---------------+        | name           |   |                        |
                         | mode           |   +------------------------+
                         +----------------+

+-init_net-+       +-proc_dir_entry-+
| ...      |  +--->| ...            |
| proc_net |--+    | parent         |--->proc_root (but not linked from proc_root)
| ...      |       | subdir         |--->the tree of /proc/net
+----------+       | name           |--->"net"
                   +----------------+
```

## `krcu`

Display the RCU callbacks waiting for a grace period. Useful for tracing delayed frees.

### Syntax

```text
usage: krcu [-h] [-hh] [--cpu CPU] [-m N] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS             show only the entries of the object (slab object, vmalloc area or page) that contains ADDRESS.

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --cpu CPU           filter by specific cpu.
  -m, --max-count N   display at most N entries of each queue (0: unlimited).
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
krcu                     # display all the queues
krcu 0xffff888003a1c000  # display the entries of the object that contains the address
krcu --cpu 1             # display the queues of cpu1
krcu -m 0x10             # display the first 16 entries of each queue
```

### Notes

```text
state (GP: grace period):
  done                : the GP has ended, and the callback is invoked soon.
  wait                : waiting for the current GP.
  next-ready          : waiting for the next GP.
  next                : no GP is assigned yet.
  bypass              : queued for an offloaded cpu (rcu_nocbs=).
  queue, check0/1     : the batches of SRCU before Tree SRCU, which are processed in this order.
  batch               : kvfree_rcu() has not requested a GP yet.
object: the slab object that contains rcu_head, or the pointer that kfree_rcu() and kvfree_rcu() free.
        It is the page to be freed if rcu_head is in struct page (e.g. rcu_free_slab, pte_free_now).
gp_seq, completed: the GP that wait and next-ready wait for, which ends when gp_seq or completed of rcu_state
        (srcu_gp_seq for SRCU, tasks_gp_seq for Tasks RCU) reaches it.

With Tiny SRCU and SRCU before v4.12, the srcu_struct of the modules and the dynamic ones (e.g. kvm->srcu)
are not displayed. Neither is the dynamic srcu_data with CONFIG_SMP=n.
The callbacks being invoked are not displayed. Neither are the ones waiting for the GP with Tasks RCU before v5.17
and Tiny SRCU, since they are taken out of the list.

Simplified callback list (rcu_data, srcu_data and rcu_tasks_percpu are per-cpu):

+-rcu_data----+      +-rcu_head-+    +-rcu_head-+    +-rcu_head-+
| ...         |  +-->| next     |--->| next     |--->| next     |--->NULL
| cblist      |  |   | func     |    | func     |    | func     |
|   head      |--+   +----------+    +----------+    +----------+
|   tails[0]  |--+         ^                               ^
|   tails[1]  |--|---------+                               |
|   tails[2]  |--|-----------------------------------------+
|   tails[3]  |--|-----------------------------------------+
| ...         |  +--->&cblist.head while the segment is empty
+-------------+

Each tail points to the last callback of its segment: done, wait, next-ready and next.

Simplified kvfree_rcu() batches:

+-krc (per-cpu)-------+
| head                |--->rcu_head--->rcu_head--->...       ==> state `batch`
| bulk_head[2]        |--->kvfree_rcu_bulk_data.records[]    ==> state `batch`
| krw_arr[2]          |
|   rcu_work          |--->queued as a callback (rcu_work_rcufn)
|   head_free         |--->rcu_head--->rcu_head--->...       ==> state of rcu_work
|   bulk_head_free[2] |--->kvfree_rcu_bulk_data.records[]    ==> state of rcu_work
|   krcp              |
| monitor_work        |
+---------------------+

+-kmem_cache--+     +-slub_percpu_sheaves-+     +-slab_sheaf-+
| cpu_sheaves |---->| main                |     | rcu_head   |--->queued as a callback (rcu_free_sheaf)
| ...         |     | spare               |     | cache      |    when it is full
+-------------+     | rcu_free            |---->| size       |
                    +---------------------+     | objects[]  |--->objects  ==> state `batch`
                                                +------------+
```

## `krefs`

Search for kernel pointers that reference the specified address.

### Syntax

```text
usage: krefs [-h] [-d] [-p] [-c CACHE] [-o OBJECT] [-r RANGE] [-M] [-t TOLERANCE] [-l LIMIT] [--no-owner] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               the address which the found pointers refer to.

options:
  -h, --help            show this help message and exit
  -d, --data            scan the static data of the kernel image. (default if no area is given)
  -p, --percpu          scan the per-cpu units of the first chunk. (not the chunks added later)
  -c, --cache CACHE     scan the slab pages of this kmem_cache.
  -o, --object OBJECT   scan the slab object that contains this address. (e.g., a task_struct)
  -r, --range RANGE     scan this address range. (START-END or START+SIZE)
  -M, --kernel-writable, --physmap
                        scan every writable kernel mapping, not .rodata. (--physmap is a legacy alias; very slow)
  -t, --tolerance TOLERANCE
                        also report the pointers into [ADDRESS, ADDRESS+TOLERANCE].
  -l, --limit LIMIT     stop after this many hits. 0 means unlimited. (default: 256)
  --no-owner            do not resolve the owner of each hit.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
krefs 0xffff888012345600                        # scan the static data of the kernel image
krefs -d -p 0xffff888012345600                  # scan the per-cpu areas too
krefs -c filp 0xffff888012345600                # scan the slab pages of the filp cache
krefs -o 0xffff888045670000 0xffff888012345600  # scan one slab object (e.g. a task_struct)
krefs -r 0xffff888012340000+0x1000 0xffff888012345600
krefs -t 0x100 0xffff888012345600               # also catch the interior pointers
```

### Notes

```text
- Full-memory scans are too slow over a gdb stub, so the default search is limited to kernel static data,
  where global object references commonly live.
- If ADDRESS is outside the kernel image, only `.data..ro_after_init` of .rodata is scanned,
  since the rest is never written at runtime.
- Only pointer-size-aligned raw pointers are found; encoded, tagged, XORed, mangled, or unaligned pointers are missed.
  On ARM64, the tag (KASAN) and the PAC above VA_BITS are ignored.
- `-M` does not read the devices, since a read may change them. They are the I/O regions of QEMU, or everything
  out of the System RAM of iomem on VMware and KGDB, where nothing is scanned if the System RAM is unknown.
- On KGDB, `-M` scans only the kernel image and the linear map (x86, ARM and RISC-V), and `-c` skips the full slabs
  of SLUB.
- Use `kobj ADDRESS` to identify the referenced object.
```

## `kskb`

Parse a single sk_buff and show its buffer layout, refcount and fragment information.

### Syntax

```text
usage: kskb [-h] [-hh] [-d] [--meta] [-n] [-q] [SKB_ADDR]

positional arguments:
  SKB_ADDR            a `struct sk_buff` address.

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -d, --dump          hexdump the first 64 bytes of the packet data.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Examples

```gdb
kskb 0xffff888012345000
kskb -d 0xffff888012345000
```

### Notes

```text
Simplified sk_buff structure:

+-sk_buff----+
| next, prev |  list linkage (rbnode/list in a union)
| ...        |
| len        |  total length (headlen + data_len)
| data_len   |  bytes held in fragments (nonlinear)
| ...        |
| tail       |  offset of the end of packet data
| end        |  offset of skb_shared_info
| head       |  start of the allocated buffer
| data       |  start of packet data
| truesize   |
| users      |  refcount
| ...        |
+------------+

head       data          head+tail  head+end
|          |             |          |
v          v             v          v
+----------+-------------+----------+-----------------+
| headroom | packet data | tailroom | skb_shared_info |
+----------+-------------+----------+-----------------+
|<------- tail --------->|          |
|<--------------- end ------------->|

skb_shared_info (at head + end) holds nr_frags, frag_list, frags[] ...
```

## `ksock`

Walk from a file descriptor (or a raw struct sock) through socket, sock and its skb queues.

### Syntax

```text
usage: ksock [-h] [-hh] [-F FD] [-T TASK_FILTER] [-f FILTER] [-l] [-d] [--meta] [-n] [-q] [SOCK_ADDR]

positional arguments:
  SOCK_ADDR             a raw `struct sock` address to inspect directly.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -F, --fd FD           filter by this file descriptor number.
  -T, --task-filter TASK_FILTER
                        filter by specific task_struct address.
  -f, --filter FILTER   comm string REGEXP filter.
  -l, --list-skb        list each skb address in the queues.
  -d, --dump            hexdump the first 64 bytes of each listed skb's packet data (implies --list-skb).
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
ksock -q
ksock --fd 5
ksock -d --fd 5
ksock 0xffff888012345000
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
reader_queue of UDP (v4.13~) and tcp_rtx_queue of TCP (v4.15~) are shown only with the debug information.

Simplified socket structure:

+-file---------+  +->+-socket----+  +->+-sock--------------------+
| ...          |  |  | state     |  |  | (sock_common)           |
| private_data |--+  | type      |  |  |   skc_daddr             |
| ...          |     | flags     |  |  |   skc_rcv_saddr         |
+--------------+     | file      |  |  |   skc_dport, skc_num    |
                     | sk        |--+  |   skc_family            |
                     | ops       |     |   skc_state             |
                     | ...       |     |   skc_prot              |--->struct proto (name)
                     +-----------+     |   ...                   |
                                       |   skc_v6_daddr          |
                                       |   skc_v6_rcv_saddr      |
                                       | ...                     |
                                       | sk_receive_queue        |--->skb->skb->...
                                       | sk_write_queue          |--->skb->skb->...
                                       | sk_error_queue          |--->skb->skb->...
                                       | sk_state_change         |
                                       | sk_data_ready           |
                                       | sk_write_space          |
                                       | sk_error_report         |
                                       | ...                     |
                                       | sk_destruct             |
                                       +-------------------------+

Use `kskb ADDR` to inspect a single sk_buff in detail.
```

## `ksyscalls`

Display syscall_table entries.

- Alias: `kst`, `syscall-table-view`

### Syntax

```text
usage: ksyscalls [-h] [-f FILTER] [-n] [-q]

options:
  -h, --help           show this help message and exit
  -f, --filter FILTER  REGEXP syscall name filter.
  -n, --no-pager       do not use the pager.
  -q, --quiet          enable quiet mode.
```

### Examples

```gdb
ksyscalls
ksyscalls --filter write
```

## `ksysctl`

Dump the sysctl parameters.

### Syntax

```text
usage: ksysctl [-h] [-hh] [-f FILTER] [-s] [-e] [-d] [--meta] [-r] [-v] [-n] [-q]

options:
  -h, --help           show this help message and exit
  -hh, --help-simple   show help without ASCII diagram.
  -f, --filter FILTER  REGEXP filter.
  -s, --skip-symlink   do not follow the symlinks to the sets of the namespaces (e.g., net.*).
  -e, --exact          use exact match.
  -d, --decimal        display integer values in decimal.
  --meta               display offset information.
  -r, --rescan         do not use cache.
  -v, --verbose        dump the hidden entries (zero-sized or invalid data), the header, set and proc_handler too.
  -n, --no-pager       do not use the pager.
  -q, --quiet          enable quiet mode.
```

### Examples

```gdb
ksysctl --filter modprobe             # filter by parameter name
ksysctl --filter kernel.modprobe -e   # exact match
ksysctl -s                            # skip symlink (improves performance with many net.* and user.* entries)
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.
The unit of ParamValue is that of the stored value (e.g., `jiffies`), not that of /proc/sys.

Simplified sysctl_table structure:

   +-sysctl_table_root-+          +----->+-ctl_dir------+
   | default_set       |          |      | header       |
   |   ...             |          |      |   ctl_table  |---+
   |   dir             |          |      |   ...        |   |
   |     header        |          |      |   parent     |---|-->parent ctl_dir
   |       ctl_table   |          |      |   ...        |   |
   |       ...         |          |      | root         |   |
   |       parent      |          |      |   rb_node    |---|-->ctl_node
   |       ...         |          |      +--------------+   |
   |     root          |          |                         |
   |       rb_node     |----+     |   +---------------------+
   |   ...             |    |     |   |
   +-------------------+    |     |   +->+-ctl_table(array)-+
                            |     |      | procname         |-->name[]
+---------------------------+     |      | data             |-->data[maxlen]
|                                 |      | maxlen           |
+->+-ctl_node-----+               |      | mode             |
   | rb_node      |               |      | proc_handler     |
   |   color      |               |      +------------------+
   |   right      |--->ctl_node   |      | procname         |-->name[]
   |   left       |--->ctl_node   |      | data             |-->data[maxlen]
   | header       |---------------+      | maxlen           |
   +--------------+                      | mode             |
                                         | proc_handler     |
                                         +------------------+
                                         | ...              |
                                         +------------------+
```

## `ktimer`

Dump the classic timers and the hrtimers.

### Syntax

```text
usage: ktimer [-h] [-hh] [--classic-only | --hr-only] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --classic-only      dump only classic timers.
  --hr-only           dump only high-resolution timers.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Notes

```text
Simplified timer structure (per-cpu, v4.8~):

+-timer_bases[0]------+    +-timer_list--+    +-timer_list--+
| ...                 |    | entry       |    | entry       |
| vectors[0]          |--->|   next      |--->|   next      |--->...
| ...                 |    |   pprev     |    |   pprev     |
| vectors[511 or 575] |    | expires     |    | expires     |
| ...                 |    | function    |    | function    |
+-timer_bases[1]------+    | ...         |    | ...         |
| ...                 |    +-------------+    +-------------+
| vectors[0]          |
| ...                 |
| vectors[511 or 575] |
| ...                 |
+-timer_bases[2]------+ <-- v6.9~
| ...                 |
+---------------------+

Simplified timer structure (per-cpu, ~v4.7):

+-tvec_base-----------+    +-timer_list--+    +-timer_list--+
| ...                 |    | entry       |    | entry       |
| tv1.vec[0]          |--->|   next      |--->|   next      |--->...
| ...                 |    |   pprev     |    |   pprev     |
| tv1.vec[63 or 255]  |    | expires     |    | expires     |
| ...                 |    | function    |    | function    |
| tv5.vec[0]          |    | ...         |    | ...         |
| ...                 |    +-------------+    +-------------+
| tv5.vec[15 or 63]   |
+---------------------+

Simplified hrtimer structure (per-cpu):

+-hrtimer_bases------+
| ...                |
| clock_base[0]      |   +--->+-hrtimer-------+
|   ...              |   |    | node          |
|   clockid          |   |    |   node        |
|   ...              |   |    |     color     |
|   active           |   |    |     right     |--->hrtimer
|      rb_root       |   |    |     left      |--->hrtimer
|        rb_root     |---+    |   prev(v7.1~) |--->hrtimer
|        ...         |        |   next(v7.1~) |--->hrtimer
|   get_time(~v6.17) |        |   expires     |
|   ...              |        | ...           |
| ...                |        | function      |
| clock_base[7]      |        | ...           |
|   ...              |        +---------------+
+--------------------+
clock_base[] has 8 entries since v4.16, 4 since v3.10 and 3 before that.

`(running)` is the timer whose callback is running. It is no longer in the list.
```

## `kuffd`

Display the kernel-side userfaultfd object graph.

### Syntax

```text
usage: kuffd [-h] [-hh] [-t {auto,ctx,file}] [-p PID] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS               the address of struct userfaultfd_ctx or file.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -t, --type {auto,ctx,file}
                        the type of ADDRESS. (default: auto)
  -p, --pid PID         select contexts owned by this pid.
  --meta                display layout and discovery information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kuffd
kuffd --pid 1337
kuffd --type ctx 0xffff888012340000
```

### Notes

```text
Only page faults are listed. The waiters of the other events (fork, remap, remove, unmap) on event_wqh are not.

Simplified userfaultfd structure:

+-task_struct-+  +->+-files_struct-+  +->+-fdtable---+  +->+-files*[]----+  +->+-file---------+
| ...         |  |  | ...          |  |  | max_fds   |  |  | [0]         |--+  | ...          |
| files       |--+  | fdt          |--+  | fd        |--+  | ...         |     | private_data |--+
| ...         |     | ...          |     | ...       |     | [max_fds-1] |     | ...          |  |
+-------------+     +--------------+     +-----------+     +-------------+     +--------------+  |
                                                                                                 |
+------------------------------------------------------------------------------------------------+
|
|  +-userfaultfd_ctx------+     +->+-userfaultfd_wait_queue--+
+->| fault_pending_wqh    |     |  | msg                     |
   |   lock               |     |  |   event                 |
   |   head (unread)      |-----+  |   arg.pagefault.flags   |
   | fault_wqh            |     |  |   arg.pagefault.address |
   |   lock               |     |  | wq                      |
   |   head (read)        |-----+  |   flags                 |
   | fd_wqh               |        |   private               |--->task_struct (faulting thread)
   | event_wqh (v4.11~)   |        |   func                  |
   | refile_seq           |        |   entry                 |--->next userfaultfd_wait_queue
   | refcount             |        | ctx                     |--->userfaultfd_ctx (back pointer)
   | ...                  |        +-------------------------+
   | mm                   |--+
   +----------------------+  |
                             |
   +-------------------------+
   |
   |  +-mm_struct-------+     +->+-vm_area_struct-----+
   +->| ...             |     |  | vm_start           |
      | mmap (~v6.0)    |-----+  | vm_end             |
      | mm_mt (v6.1~)   |        | vm_flags           |
      | ...             |        | ...                |
      +-----------------+        | vm_userfaultfd_ctx |--->userfaultfd_ctx (registered range)
                                 +--------------------+
```

## `kvfs`

Display the VFS object graph of a file descriptor or VFS object.

### Syntax

```text
usage: kvfs [-h] [-hh] [-t {auto,file,path,mount,vfsmount,dentry,inode,super_block}] [-p PID] [-f FD] [--meta] [-n] [-q] [ADDRESS]

positional arguments:
  ADDRESS               the address of struct file, path, mount, vfsmount, dentry, inode or super_block, or an absolute pathname.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -t, --type {auto,file,path,mount,vfsmount,dentry,inode,super_block}
                        the type of ADDRESS. (default: auto)
  -p, --pid PID         select a file descriptor from this pid.
  -f, --fd FD           select this file descriptor (requires --pid).
  --meta                display offset information.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
kvfs --pid 1337 --fd 3
kvfs 0xffff888003b0a000
kvfs --type inode 0xffff888003b0a000
kvfs --type mount 0xffff888003b0a000
kvfs --type path 0xffff888003b0a000  # the address of struct path, not a pathname
kvfs /etc/passwd
```

### Notes

```text
This command requires CONFIG_RANDSTRUCT=n unless vmlinux with debug information is loaded.

A pathname is looked up in the dentry cache, so access it in the guest first (e.g., `ls -l PATHNAME`).
It is looked up from the root of pid 1, and no symbolic link is followed. For a file in a container,
use `kpath --pid PID PATHNAME`, and pass the address of the dentry it shows to this command.
The path of a dentry is the one inside its filesystem (e.g., `/1/status` of procfs), which crosses no mount.
`(disconnected)` is a path that does not reach the root of the mount (e.g., moved out of a bind mount).

Simplified VFS object graph:

+-file-----+    +-mount---------+
| ...      |    | ...           |
| f_path   |    | mnt           |
|   mnt    |--->|   mnt_root    |--+
|   dentry |-+  |   mnt_sb      |  |
| ...      | |  | mnt_devname   |  |
+----------+ |  +---------------+  |
             |                     |
             +->+-dentry--+<-------+
                | d_name  |    +-inode-+
                | d_inode |--->| i_ino |    +-super_block-+
                +---------+    | i_sb  |--->| s_type      |
                               +-------+    | s_dev       |
                                            | s_mounts    |-->mount
                                            +-------------+
```

## `kwalk`

The base command to dump the entries held by the well-known kernel data structures.

### Syntax

```text
usage: kwalk [-h] [-hh] {list,rbtree,radix,xarray,maple} ...

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.

command:
  {list,rbtree,radix,xarray,maple}
```

### Notes

```text
Which sub-command holds the index-to-pointer mapping depends on the kernel version:

  ~v4.19: radix_tree -> `kwalk radix`
  v4.20~: xarray     -> `kwalk xarray` (radix-tree API remains as a compatibility interface)
  v6.1~ : maple_tree -> `kwalk maple`  (only where it replaced the rbtree or the xarray)

`kwalk list` and `kwalk rbtree` work on any version, and also outside the kernel.

`[N]` of `kwalk list` and `kwalk rbtree` is the sequence number. `[0xN]` of `kwalk radix` and `kwalk xarray`
is the index in the tree, and `[0xN-0xM]` of `kwalk maple` is the range of the indices.

Simplified structures:

+-list_head---+              +-rb_root-------------+
| next        |--> entry     | rb_node             |--+
| prev        |--> entry     +---------------------+  |
+-------------+                                       v
                                   +-rb_node-------------+
                                   | __rb_parent_color   |
                                   | rb_right            |--> sub-tree
                                   | rb_left             |--> sub-tree
                                   +---------------------+

+-radix_tree_root(~v4.19)-+  +-xarray(v4.20~)-+
| height (~v4.6)          |  | xa_lock        |
| xa_lock (v4.17~)        |  | xa_flags       |
| gfp_mask                |  | xa_head        |
| rnode                   |  |                |
+-------------------------+  +----------------+
             |                        |
             +------------+-----------+
                          v
           +-radix_tree_node / xa_node-+
           | shift                     |
           | offset                    |
           | count                     |
           | ...                       |
           | slots[0]                  |--> entry
           | slots[1]                  |--> entry or sub-node
           | ...                       |
           | slots[15 or 63]           |
           +---------------------------+

+-maple_tree(v6.1~)-+  +-->+-maple_node------+
| ma_lock           |  |   | ...             |
| ma_flags          |  |   | mr64|ma64|alloc |
| ma_root           |--+   |   ...           |
+-------------------+      |   slot[]        |--> entry or sub-node
                           +-----------------+
```

## `kwalk list`

Walk the linked list.

- Alias: `walk-link-list`, `chain`, `list-dump`

### Syntax

```text
usage: kwalk list [-h] [-o NEXT_OFFSET] [-A DUMP_BYTES_AFTER] [-B DUMP_BYTES_BEFORE] [-m N] [-C CONTAINER_OF] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               start address to walk.

options:
  -h, --help            show this help message and exit
  -o NEXT_OFFSET        offset of the next (or prev) pointer in the target structure.
  -A DUMP_BYTES_AFTER   dump bytes after linked list location (up to 16 MiB).
  -B DUMP_BYTES_BEFORE  dump bytes before linked list location (up to 16 MiB).
  -m, --max-count N     display at most N entries (0: unlimited).
  -C, --container-of CONTAINER_OF
                        also displays each entry minus this offset, like container_of().
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kwalk list 0xffff9c60800597e0                      # walk list_head.next
kwalk list -o 8 0xffff9c60800597e0                 # walk list_head.prev
kwalk list --container-of 0x10 0xffff9c60800597e0  # also show each entry as container_of()
```

### Notes

```text
`-o` is the offset of the pointer to follow, so it is 0 for list_head.next,
the pointer size for list_head.prev, and offsetof(the struct, next) for a
singly linked list of the structs.
ADDRESS is the starting node or head; the first displayed entry is the pointer
read from ADDRESS+OFFSET, not ADDRESS itself. NULL and a returning sentinel head
are therefore also shown as the final entry.
In the kernel (qemu-system, KGDB and VMware), the end of hlist_nulls (an odd value) and LIST_POISON1/2
of list_del() also stop the walk, except for a list in the user space.
```

## `kwalk maple`

Dump the entries of the maple tree.

- Alias: `maple-dump`

### Syntax

```text
usage: kwalk maple [-h] [-o ROOT_OFFSET] [-m MAX_OFFSET] [-C CONTAINER_OF] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               the address of the struct including the maple_tree.

options:
  -h, --help            show this help message and exit
  -o, --root-offset ROOT_OFFSET
                        offsetof(the struct, ma_root), which is searched if not given.
  -m, --max-offset MAX_OFFSET
                        the search range of offsetof(the struct, ma_root). (default: ptrsize*0x40)
  -C, --container-of CONTAINER_OF
                        also displays each entry minus this offset, like container_of().
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kwalk maple 0xffff972801b78a00          # dump the vm_area_structs of mm_struct.mm_mt
kwalk maple -o 0x48 0xffff972801b78a00  # skip searching offsetof(the struct, ma_root)
```

### Notes

```text
An empty tree or a tree holding a single entry in ma_root cannot be auto-detected; pass `--root-offset`.
```

## `kwalk radix`

Dump the entries of the radix tree.

- Alias: `radix-dump`

### Syntax

```text
usage: kwalk radix [-h] [-o RNODE_OFFSET] [-m MAX_OFFSET] [-C CONTAINER_OF] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               the address of the struct including the radix_tree_root.

options:
  -h, --help            show this help message and exit
  -o, --rnode-offset RNODE_OFFSET
                        offsetof(the struct, rnode), which is searched if not given.
  -m, --max-offset MAX_OFFSET
                        the search range of offsetof(the struct, rnode). (default: ptrsize*0x20)
  -C, --container-of CONTAINER_OF
                        also displays each entry minus this offset, like container_of().
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kwalk radix 0xffffffff82640e60        # dump the entries of irq_desc_tree
kwalk radix -o 8 0xffffffff82640e60   # skip searching offsetof(the struct, rnode)
```

### Notes

```text
A tree holding no item or only one item cannot be auto-detected; pass `--rnode-offset` for it.
```

## `kwalk rbtree`

Dump the nodes of the red-black tree.

- Alias: `rbtree-dump`

### Syntax

```text
usage: kwalk rbtree [-h] [-r] [-s] [-m N] [-C CONTAINER_OF] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               the address of the struct rb_root (or rb_root_cached).

options:
  -h, --help            show this help message and exit
  -r, --rb-node         treat ADDRESS as a struct rb_node instead of a struct rb_root.
  -s, --sorted          dump in the order of the key (in-order, as rb_first() and rb_next()).
  -m, --max-count N     display at most N entries (0: unlimited).
  -C, --container-of CONTAINER_OF
                        also displays each entry minus this offset, like container_of().
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kwalk rbtree 0xffff9c6081b3d7a0        # dump the rb_nodes under the rb_root
kwalk rbtree -r 0xffff9c6081b3d7a8     # dump the rb_nodes under the rb_node
kwalk rbtree -s 0xffff9c6081b3d7a0     # dump the rb_nodes in the order of the key
```

### Notes

```text
struct rb_root_cached starts with a struct rb_root, so pass its address as is.
The default order is the node, the right and the left sub-tree.
```

## `kwalk xarray`

Dump the entries of the xarray.

- Alias: `xarray-dump`

### Syntax

```text
usage: kwalk xarray [-h] [-o HEAD_OFFSET] [-m MAX_OFFSET] [-C CONTAINER_OF] [-n] [-q] ADDRESS

positional arguments:
  ADDRESS               the address of the struct including the xarray.

options:
  -h, --help            show this help message and exit
  -o, --head-offset HEAD_OFFSET
                        offsetof(the struct, xa_head), which is searched if not given.
  -m, --max-offset MAX_OFFSET
                        the search range of offsetof(the struct, xa_head). (default: ptrsize*0x20)
  -C, --container-of CONTAINER_OF
                        also displays each entry minus this offset, like container_of().
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
kwalk xarray 0xffffffff82640e60        # dump the entries of irq_desc_tree
kwalk xarray -o 8 0xffffffff82640e60   # skip searching offsetof(the struct, xa_head)
```

### Notes

```text
struct idr starts with a struct radix_tree_root (or xarray), so pass its address as is.
A tree holding no entry or a single entry in xa_head cannot be auto-detected; pass `--head-offset` for it.
The tag is shown for a pointer stored by xa_tag_pointer(). On 32-bit, a value entry can look like it.
```

## `kworkqueue`

Dump workqueue items and inspect embedded work_struct objects.

### Syntax

```text
usage: kworkqueue [-h] [-hh] [--object OBJECT] [--size SIZE] [--meta] [-n] [-q]

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  --object OBJECT     the address of the object to inspect (e.g. the head of a heap object), scanned for an embedded work_struct/delayed_work.
  --size SIZE         the size of the range scanned by --object (default: 0x1000).
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
kworkqueue
kworkqueue --object 0xffff888012340000
kworkqueue --object 0xffff888012340000 --size 0x400
```

### Notes

```text
Simplified workqueue structures (`==>` shows where each column comes from):

                   +-workqueue_struct-+
+-workqueues-+     | pwqs             |--+
| list       |<--->| list             |<--->...
+------------+     | name             |  |      ==> `queue`
                   | ...              |  |
                   +------------------+  |
                     ^                   |
                     |                   |
                     |                   v
                     |       +-pool_workqueue-+
                     |       | pool           |---+
                     +-------| wq             |   |
                             | inactive_works |   |  ==> state `inactive`
                             +----------------+   |
                               ^                  |
       work_struct.data -------+                  |
       & WORK_STRUCT_PWQ_MASK (pwq)               |
                    +-work_struct-+               v
                    | data        |         +-worker_pool-+
                    | entry       |-------->| worklist    |  ==> state `pending`
                    | func        |         | busy_hash   |  ==> state `running`
                    +-------------+         | cpu         |  ==> `cpu`
                      ^                     +-------------+
                      |
                    +-delayed_work-+
                    | work         |
                    | timer        |<--- per-cpu timer wheel  ==> state `delayed`
                    | wq           |
                    +--------------+

For `delayed` work, `cpu` is the CPU whose timer wheel holds the timer.
A running work that is queued again is shown twice (e.g., as `running` and `pending`).
A work queued by `queue_rcu_work` waits for RCU first; see `rcu_work_rcufn` of `krcu`.
`--object` scans `[object, object+size)` for initialized `work_struct`s, including unqueued `idle` work.
`idle?` is an idle work whose data is 0 (it ran on pool 0), which may be a sequence of other members
(e.g., an unlocked mutex and the function pointer after it).
```

# 06-h. Qemu-system/KGDB Cooperation - Linux Allocator

## `buddy-contains`

Resolves which buddy block an address belongs to.

### Syntax

```text
usage: buddy-contains [-h] [-p] [-L] [-Q] [--MIGRATE_PCPTYPES {3,4}] [--meta] [-r] [-q] ADDRESS

positional arguments:
  ADDRESS               target address.

options:
  -h, --help            show this help message and exit
  -p, --page            interpret ADDRESS as a `struct page` address instead of a virtual address.
  -L, --skip-free-list  do not walk the free lists; use struct page metadata only. pcp free pages and zone/mtype/cpu cannot be reported in this mode.
  -Q, --skip-phys       do not show the phys column.
  --MIGRATE_PCPTYPES {3,4}
                        use the specified value instead of the one from NR_PCP_LISTS; linux: 3, android: 4 (2023~).
  --meta                display offset information.
  -r, --rescan          do not use cache.
  -q, --quiet           show result only.
```

### Examples

```gdb
buddy-contains 0xffff96a7c2144000
buddy-contains -p 0xffffca7640004040    # ADDRESS is a struct page
buddy-contains -L 0xffff96a7c2144000    # Skip free lists
```

### Notes

```text
Given an address, resolves which buddy allocator block contains it.

A free block of order N is described by its head page only, page->private holds the
order and PG_buddy is set on the head, while the tail pages carry neither. So a page
that was merged into a higher order block cannot be identified from its own struct
page. -L checks the head page at the position aligned to each order instead.

Two modes:
  default: walk the free lists like buddy-dump and locate the block.
  -L     : read PG_buddy (page_type or _mapcount) and page->private of struct page only,
           but cannot report pcp free pages.
```

## `buddy-dump`

Dump the free lists of the zones of the page allocator (buddy allocator).

- Alias: `zone-dump`, `pcplist`

### Syntax

```text
usage: buddy-dump [-h] [-hh] [-z {DMA,DMA32,Normal,HighMem,Movable,Device}] [-o ORDER_FILTER] [-m MTYPE_FILTER] [-p PCP_INDEX_FILTER] [-P | -F] [--cpu CPU] [-s] [-S] [-Q] [--MIGRATE_PCPTYPES {3,4}] [--meta] [-r] [-c N] [-v] [-vv] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -z, --zone {DMA,DMA32,Normal,HighMem,Movable,Device}
                        filter by specified zone name.
  -o, --order ORDER_FILTER
                        filter by specified order.
  -m, --mtype MTYPE_FILTER
                        filter by specified mtype.
  -p, --pcp-index PCP_INDEX_FILTER
                        filter by specified per-cpu index.
  -P, --only-pcp        dump only per-cpu pages.
  -F, --skip-pcp        skip dumping per-cpu pages (dump only free_area).
  --cpu CPU             filter by specific cpu for per-cpu pages.
  -s, --sort            sort by physical address instead of linked list order of each list. Overrides -c to 0.
  -S, --sort-verbose    enable --sort and add used area. Filtered areas are treated as used. Overrides -c to 0.
  -Q, --skip-phys       do not show the phys column.
  --MIGRATE_PCPTYPES {3,4}
                        use the specified value instead of the one from NR_PCP_LISTS; linux: 3, android: 4 (2023~).
  --meta                display offset information.
  -r, --rescan          do not use cache.
  -c, --count N         max entries to read per list (default: 5, 0=unlimited). -s/-S/-v/-vv override this to 0.
  -v, --verbose         show all entries for non-sort mode. Equivalent to -c 0.
  -vv, --vverbose       show empty entries too for non-sort mode. Overrides -c to 0.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
buddy-dump -z DMA32
buddy-dump -o 1 -o 2
buddy-dump --only-pcp --pcp-index 0 --cpu 0
buddy-dump --sort-verbose
```

### Notes

```text
Simplified buddy allocator structure:

  +-node_data[MAX_NUMNODES]-+
  | *pglist_data (node 0)   |--+
  | *pglist_data (node 1)   |  |
  | *pglist_data (node 2)   |  |
  | ...                     |  |
  +-------------------------+  |
                               |
    +--------------------------+
    |
    v
  +-pglist_data------------------------------+
  | node_zones[MAX_NR_ZONES]                 |
  |   +-node_zones[0]----------------------+ |   +--->+-per_cpu_pages--------+
  |   |  ...                               | |   |    | ...                  |
  |   |  per_cpu_pageset                   |-----+    | lists[NR_PCP_LISTS]  |    +-page-----+
  |   |  ...                               | |        |   +-lists[0]-------+ |    | flags    |
  |   |  name                              | |        |   | next           |----->| lru.next |->...
  |   |  ...                               | |        |   | prev           | |    | lru.prev |
  |   |  free_area[NR_PAGE_ORDERS]         | |        |   +-lists[1]-------+ |    | ...      |
  |   |    +-free_area[0]----------------+ | |        |   | ...            | |    +----------+
  |   |    | free_list[MIGRATE_TYPES]    | | |        |   +----------------+ |
  |   |    |   +-free_list[0]----------+ | | |        +----------------------+
  |   |    |   | next                  |---------+
  |   |    |   | prev                  | | | |   |
  |   |    |   +-free_list[1]----------+ | | |   |    +-page-----+    +-page-----+    +-page-----+
  |   |    |   | ...                   | | | |   |    | flags    |    | flags    |    | flags    |
  |   |    |   +-----------------------+ | | |   +--->| lru.next |--->| lru.next |--->| lru.next |->...
  |   |    | nr_free                     | | |        | lru.prev |    | lru.prev |    | lru.prev |
  |   |    +-free_area[1]----------------+ | |        | ...      |    | ...      |    | ...      |
  |   |    | ...                         | | |        +----------+    +----------+    +----------+
  |   |    +-----------------------------+ | |
  |   +-node_zones[1]----------------------+ |
  |   |  ...                               | |
  |   +------------------------------------+ |
  | ...                                      |
  +------------------------------------------+

You can combine this result with information of in-use space. Try using `kvmmap` command.
```

## `kmem-cache-alias`

Resolve the slab cache (kmem_cache) alias.

### Syntax

```text
usage: kmem-cache-alias [-h] [-s] [-m] [--meta] [-n] [-q] [names ...]

positional arguments:
  names               filter by specific cache name(s) (substring match).

options:
  -h, --help          show this help message and exit
  -s, --sort-by-size  sort by object size.
  -m, --merged-only   show only merged caches grouped by physical cache. with names, the groups of the matched caches are shown even if not merged.
  --meta              display offset information.
  -n, --no-pager      do not use the pager.
  -q, --quiet         show result only.
```

### Notes

```text
This command requires CONFIG_SLUB=y, CONFIG_SYSFS=y and v3.14 or later.
CONFIG_SLUB_TINY=y is unsupported because slab sysfs is unavailable.
```

## `kobj`

Identify an arbitrary kernel address: mapping, allocator, slab cache, object base/offset and a type candidate.

### Syntax

```text
usage: kobj [-h] [-v] [-r] [-q] ADDRESS

positional arguments:
  ADDRESS        target address.

options:
  -h, --help     show this help message and exit
  -v, --verbose  check the caches merged into the same physical cache for any cache (by default, only for a well-known cache outside KGDB).
  -r, --rescan   do not use cache in underlying commands.
  -q, --quiet    suppress progress messages, show result only.
```

### Examples

```gdb
kobj 0xffff888012345678
```

## `slab-contains`

Resolve the slab cache (kmem_cache) that an object belongs to (for slab/slub/slub-tiny).

- Alias: `xslab`

### Syntax

```text
usage: slab-contains [-h] [-r] [--meta] [-q] ADDRESS

positional arguments:
  ADDRESS       target address.

options:
  -h, --help    show this help message and exit
  -r, --rescan  do not use cache.
  --meta        display offset information.
  -q, --quiet   show result only.
```

### Notes

```text
Simplified page/slab structure:

+-kmem_cache-+
| cpu_slab   |--->+-kmem_cache_cpu-+
| ...        |    | page/slab      |--+
+------------+    | freelist       |  |
      ^           +----------------+  |   <---virt/page translate--->
      |                               v
      |                    +--->+-page/slab---+               +-0x1000-page-+ <--base (named by GEF)
      +--------------------|----|  slab_cache |               | chunk       |
                           |    +-tail page---+               | ...         |
                           +----|  (to head)  |               +-0x1000-page-+
                           |    +-tail page---+               | chunk       |
                           +----|  (to head)  |               | chunk       | <--user specified address
                                +-------------+               | ...         |
                                                              +-0x1000-page-+
                                                              | chunk       |
                                                              | ...         |
                                                              +-------------+
* A slab of two or more pages is resolved from any of its pages.
* The pages that are not of a slab (e.g., of a large kmalloc or a huge page) are not supported.
```

## `slab-dump`

Dump SLAB free-list reachable from slab_caches.

### Syntax

```text
usage: slab-dump [-h] [-hh] [-l] [-L] [--meta] [--cpu CPU] [-R] [-s] [--skip-partial] [--skip-full] [--skip-free] [--hexdump-used SIZE] [--hexdump-freed SIZE] [--telescope-used SIZE] [--telescope-freed SIZE] [-r] [-n] [-q] [SLAB_CACHE_NAME ...]

positional arguments:
  SLAB_CACHE_NAME       filter by specific slab cache name.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -l, --list            list all slab cache names.
  -L, --list-no-sort    list all slab cache names without sort.
  --meta                display offset information.
  --cpu CPU             filter array_cache by specific cpu.
  -R, --reverse-walk    reverse order walk for slab_caches->list_head.
  -s, --simple          skip displaying layout and freelist.
  --skip-partial        skip displaying slabs_partial.
  --skip-full           skip displaying slabs_full.
  --skip-free           skip displaying slabs_free.
  --hexdump-used SIZE   hexdump `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --hexdump-freed SIZE  hexdump `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-used SIZE
                        telescope `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-freed SIZE
                        telescope `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  -r, --rescan          do not use cached offset.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
slab-dump kmalloc-256          # dump kmalloc-256 from all cpus
slab-dump kmalloc-256 --cpu 1  # dump kmalloc-256 with only the array_cache of cpu 1
slab-dump --list               # list slab cache names
```

### Notes

```text
Simplified SLAB structure:

                         +-kmem_cache--+         +-kmem_cache--+   +-kmem_cache--+
                         | cpu_cache   |---+     | cpu_cache   |   | cpu_cache   |
                         | limit       |   |     | limit       |   | limit       |
                         | size        |   |     | size        |   | size        |
                         | flags       |   |     | flags       |   | flags       |
                         | num         |   |     | num         |   | num         |
                         | gfporder    |   |     | gfporder    |   | gfporder    |
       +-slab_caches-+   | name        |   |     | name        |   | name        |
 ...<->| list_head   |<->| list_head   |<------->| list_head   |<->| list_head   |<-> ...
       +-------------+   | object_size |   |     | object_size |   | object_size |
                         | node[]      |------+  | node[]      |   | node[]      |
                         +-------------+   |  |  +-------------+   +-------------+
    +-__per_cpu_offset-+                   |  |
    | cpu0_offset      |--+----------------+  |
    | cpu1_offset      |  |                   |
    | cpu2_offset      |  |                   v                  +-page/slab-+    +-page/slab-+
    | ...              |  |       +-kmem_cache_node-+      +---->| slab_list |--->| slab_list |-->...
    +------------------+  |       | slabs_partial   |------+     | freelist  |    | freelist  |
                          |       | slabs_full      |----->...   | s_mem     |-+  | s_mem     |-+
      +-------------------+       | slabs_free      |----->...   | active    | |  | active    | |
      |                           | shared          |-----+      +-----------+ |  +-----------+ |
      |                           | alien (NUMA)    |--+  +->array_cache       |                |
      |                           +-----------------+  +---->alien_cache[]     |                |
      v                                                                        |                |
    +-array_cache--------+                                         +-----------+    +-----------+
    | avail              |                                         |                |
    | limit              |                                         v                v
    | entry[]            |                                       +-chunk--+       +-chunk--+
    |   freed_chunk_ptr  |-------------------------------------->|        |       |        |
    |   freed_chunk_ptr  |----------------------------+          +-chunk--+       +-chunk--+
    |   freed_chunk_ptr  |                            |          |        |       |        |
    |   freed_chunk_ptr  |                            |          +-chunk--+       +-chunk--+
    |   freed_chunk_ptr  |                            +--------->|        |       |        |
    |   ...              |                                       +-...----+       +-...----+
    +--------------------+

* `struct page` has been split into `struct page` and `struct slab` since kernel 5.17.
  The structure name used for SLAB has been changed to `struct slab`.
* Before kernel 3.18, `kmem_cache.array[]` holds the pointer to the array_cache of each cpu.
* Before kernel 3.13, an older `struct slab` on the slab (or outside of it) is used instead of `struct page`.

* Chunks in array_cache are marked as in-use, even though they are actually reusable.
* Before kernel 3.10, the kmalloc caches are named `size-N` (e.g., `size-256` instead of `kmalloc-256`).
* SLAB was removed in kernel 6.8.
```

## `slob-dump`

Dump SLOB free-lists (free_slob_large/medium/small).

### Syntax

```text
usage: slob-dump [-h] [-hh] [-l] [-L] [--meta] [-R] [-s] [--large] [--medium] [--small] [-r] [-v] [-n] [-q] [SLOB_CACHE_NAME ...]

positional arguments:
  SLOB_CACHE_NAME     filter by specific slob cache name (need -v option).

options:
  -h, --help          show this help message and exit
  -hh, --help-simple  show help without ASCII diagram.
  -l, --list          list all slob cache names.
  -L, --list-no-sort  list all slob cache names without sort.
  --meta              display offset information.
  -R, --reverse-walk  reverse order walk for slab_caches->list_head.
  -s, --simple        skip showing freelist.
  --large             display only free_slob_large.
  --medium            display only free_slob_medium.
  --small             display only free_slob_small.
  -r, --rescan        do not use cached offset.
  -v, --verbose       enable verbose mode (print kmem_cache).
  -n, --no-pager      do not use the pager.
  -q, --quiet         enable quiet mode.
```

### Examples

```gdb
slob-dump -v task_struct  # dump task_struct kmem_cache and all freelists
slob-dump --list          # list slob cache names
```

### Notes

```text
Simplified SLOB structure:

                         +-kmem_cache--+   +-kmem_cache--+   +-kmem_cache--+
                         | object_size |   | object_size |   | object_size |
                         | size        |   | size        |   | size        |
                         | flags       |   | flags       |   | flags       |
       +-slab_caches-+   | name        |   | name        |   | name        |
 ...<->| list_head   |<->| list_head   |<->| list_head   |<->| list_head   |<-> ...
       +-------------+   +-------------+   +-------------+   +-------------+
* slab_caches is not used when traversing the freelist

   +-free_slob_large--+              +-page/slab-----+           +-page/slab-----+
   | list_head        |<---------+   | freelist      |-----+     | freelist      |
   +-free_slob_medium-+          |   | units (total) |     |     | units (total) |
   | list_head        |-->...    +-->| list_head     |<----|---->| list_head     |<->...
   +-free_slob_small--+              +---------------+     |     +---------------+
   | list_head        |-->...                              |
   +------------------+                      +-------------+
   small : size < 0x100                      |
   medium: 0x100 <= size < 0x400             |   +-chunk-----+   +-chunk-----+
   large : 0x400 <= size < PAGE_SIZE         +-->| units     |-->| -offset   |-->...
* size is only judged when first inserted,       | offset    |   +-----------+
  so the divided remainder stays on that list.   +-----------+   (when units=1, stored negative offset)

* `struct page` has been split into `struct page` and `struct slab` since kernel 5.17.
  The structure name used for SLOB has been changed to `struct slab`.

* Before kernel 3.7, SLOB does not link the caches, so `-l`, `-L`, `-v` and SLOB_CACHE_NAME are unavailable.
* SLOB was removed in kernel 6.4.
```

## `slub-dump`

Dump SLUB free-list reachable from slab_caches.

### Syntax

```text
usage: slub-dump [-h] [-hh] [-hs] [-l] [-L] [--meta] [--cpu CPU] [-R] [-s] [-v] [-vv] [--only-partial | --only-node] [--skip-sheaf] [--hexdump-used SIZE] [--hexdump-freed SIZE] [--telescope-used SIZE] [--telescope-freed SIZE] [--slub-debug-y] [-r] [-n] [-q] [--tlbflush-queue] [--skip-page2virt] [--no-xor] [--no-byte-swap] [--offset-random OFFSET_RANDOM] [--offset-node OFFSET_NODE] [SLUB_CACHE_NAME ...]

positional arguments:
  SLUB_CACHE_NAME       filter by specific slub cache name.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -hs, --help-for-slab-virtual
                        show ASCII diagram for CONFIG_SLAB_VIRTUAL=y.
  -l, --list            list all slub cache names.
  -L, --list-no-sort    list all slub cache names without sort.
  --meta                display offset information.
  --cpu CPU             filter by specific cpu.
  -R, --reverse-walk    reverse order walk for slab_caches->list_head.
  -s, --simple          skip displaying layout and freelist.
  -v, --verbose, --partial
                        kernel < 7.0: dump partial pages too. kernel >= 7.0: ignored.
  -vv, --vverbose, --node
                        kernel < 7.0: dump partial pages and node pages too. kernel >= 7.0: ignored.
  --only-partial        kernel < 7.0: dump only partial pages. kernel >= 7.0: ignored.
  --only-node           kernel < 7.0: dump only node pages. kernel >= 7.0: ignored.
  --skip-sheaf          skip dumping cpu_sheaves / slab_sheaf path (6.18+).
  --hexdump-used SIZE   hexdump `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --hexdump-freed SIZE  hexdump `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-used SIZE
                        telescope `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-freed SIZE
                        telescope `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --slub-debug-y        dump kmem_cache_node->full slabs (CONFIG_SLUB_DEBUG=y), which only the caches with SLAB_STORE_USER (e.g., `slub_debug=U`) link.
  -r, --rescan          do not use cached offset.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
  --tlbflush-queue      dump `slub_tlbflush_queue` (x86-64 only && CONFIG_SLAB_VIRTUAL=y).
  --skip-page2virt      [FOR DEVELOPER] find the virtual address of a slab from its freelist, not by page2virt.
  --no-xor              [FOR DEVELOPER] skip xor to chunk->next when `kmem_cache.random` is falsely detected.
  --no-byte-swap        [FOR DEVELOPER] skip byteswap to chunk->next when `kmem_cache.random` is falsely detected.
  --offset-random OFFSET_RANDOM
                        [FOR DEVELOPER] user-specified offsetof(kmem_cache, random) when `kmem_cache.random` is falsely detected.
  --offset-node OFFSET_NODE
                        [FOR DEVELOPER] user-specified offsetof(kmem_cache, node/per_node[0].node) when node is falsely detected.
```

### Examples

```gdb
slub-dump kmalloc-256             # <7.0: active pages; 7.0+: cpu sheaves and node slabs
slub-dump kmalloc-256 --cpu 1     # dump kmalloc-256 from cpu 1
slub-dump kmalloc-256 --partial   # <7.0 only: show active pages and partial pages
slub-dump kmalloc-256 --node      # <7.0 only: show active pages, partial pages and node pages
slub-dump --list                  # list slub cache names
slub-dump -vv --offset-node 0xc8  # user specified offsetof(kmem_cache, node)
```

### Notes

```text
Simplified SLUB structure:

                         +-kmem_cache----------+         +-kmem_cache--+   +-kmem_cache--+
                         | cpu_slab (~6.19)    |---+     | cpu_slab    |   | cpu_slab    |
                         | cpu_sheaves (6.18~) |---|-+   | cpu_sheaves |   | cpu_sheaves |
                         | flags               |   | |   | flags       |   | flags       |
                         | size                |   | |   | size        |   | size        |
                         | object_size         |   | |   | object_size |   | object_size |
                         | offset              |   | |   | offset      |   | offset      |
       +-slab_caches-+   | name                |   | |   | name        |   | name        |
 ...<->| list_head   |<->| list_head           |<------->| list_head   |<->| list_head   |<-> ...
       +-------------+   | random              |   | |   | random      |   | random      |
                         | node[] (~7.0)       |-+ | |   | node[]      |   | node[]      |
                         | per_node[] (7.1~)   | | | |   +-------------+   +-------------+
  +----------------------|   [0].barn          | | | |
  |                      |   [0].node          |-+ | |
  |                      +---------------------+ | | |
  |                                              | | |
  |                                              | | |     [sheaf/barn (the fastest path)]
  |  +-------------------------------------------+ | |                     +-->+-slab_sheaf-+
  |  |  +------------------------------------------+ |                     |   | barn_list  |
  |  |  |                               +------------+                     |   | size       |
  |  |  |     +-__per_cpu_offset-+      |                                  |   | objects[]  |
  |  |  +-----| cpu0_offset      |------+------->+-slub_percpu_sheaves-+   |   |  ptr       |->chunk
  |  |  |     | cpu1_offset      |               | main                |---+   |  ptr       |->chunk
  |  |  |     | cpu2_offset      |               | spare               |-->... |  ...       |
  |  |  |     | ...              |               | rcu_free            |-->... +------------+
  |  |  |     +------------------+               +---------------------+
  |  |  |                                                  [active page freelist (fast path)]
  |  |  |                                                    +-chunk---+  +-chunk---+
  |  |  |                                                    | ^       |  | ^       |
  |  |  |                                                    | |offset |  | |offset |
  |  |  |                                                    | v       |  | v       |
  |  |  |                  +-------------------------------->| next    |->| next    |->NULL
  |  |  v (~6.19)          |                                 +---------+  +---------+
  |  | +-kmem_cache_cpu-+  |
  |  | | freelist       |--+                               [active page freelist (slow path)]
  |  | | page/slab      |---->+-page/slab(active)--+         +-chunk---+  +-chunk---+
  |  | | partial        |--+  | freelist           |----+    | ^       |  | ^       |
  |  | +----------------+  |  |                    |    |    | |offset |  | |offset |
  |  |                     |  +--------------------+    |    | v       |  | v       |
  |  |                     |                            +--->| next    |->| next    |->NULL
  |  |                     |                                 +---------+  +---------+
  |  |                     |
  |  |                     |                               [partial page freelist]
  |  |                     +->+-page/slab(partial)-+         +-chunk---+  +-chunk---+
  |  |                        | freelist           |----+    | ^       |  | ^       |
  |  |                        | next               |--+ |    | |offset |  | |offset |
  |  |                        +--------------------+  | |    | v       |  | v       |
  |  |                                                | +--->| next    |->| next    |->NULL
  |  |                          +---------------------+      +---------+  +---------+
  |  |                          |
  |  |                          v
  |  +-+                       ...
  |    |                                                    [numa node partial page freelist]
  |    v                      +-page/slab(numa-node)+         +-chunk---+  +-chunk---+
  |   +-kmem_cache_node-+     | freelist            |----+    | ^       |  | ^       |
  |   | partial         |---->| next                |--+ |    | |offset |  | |offset |
  |   | (full)          |     +---------------------+  | |    | v       |  | v       |
  +---| barn (6.18~7.0) |                              | +--->| next    |->| next    |->NULL
  |   +-----------------+  +---------------------------+      +---------+  +---------+
  |   | ...             |  |
  |   |                 |  |                                [numa node partial page freelist]
  |   +-----------------+  |  +-page/slab(numa-node)+         +-chunk---+  +-chunk---+
  |                        |  | freelist            |----+    | ^       |  | ^       |
  |                        +->| next                |--+ |    | |offset |  | |offset |
  |                           +---------------------+  | |    | v       |  | v       |
  |                                                    | +--->| next    |->| next    |->NULL
  |                        +---------------------------+      +---------+  +---------+
  +----+                   |
       |                   v
       |                  ...
       v
      +-node_barn-----+         +-slab_sheaf-+    +-slab_sheaf-+
      | sheaves_full  |<------->| barn_list  |<-->| barn_list  |<-->
      | sheaves_empty |<-->...  | ...        |    | ...        |
      +---------------+         +------------+    +------------+

* `struct page` has been split into `struct page` and `struct slab` since kernel 5.17.
  The structure name used for SLUB has been changed to `struct slab`.
* `slab_sheaf`/`barn` was introduced in 6.18. `slab_sheaf.objects[]` is a stack that grows downwards
  and caches freed addresses. The top of the stack is represented by `slab_sheaf.size`.
* `kmem_cache_cpu` is removed from 7.0, and active/partial slabs no longer exist.
* To see the CONFIG_SLAB_VIRTUAL ASCII diagram, execute `slub-dump --help-for-slab-virtual`.

* A page (or slab) whose chunks are all in use is not displayed, except the active pages (kernel < 7.0) and
  the pages of `--slub-debug-y`. Use `slab-contains` (if you know the address) or `kvmmap` (if you want to
  see all slabs even if it takes time).
* In 6.18 and 6.19, sheaves are used only by the caches that enable them in `kmem_cache_create`.
  In kernel >= 7.0, most caches use them, and this command dumps the per-cpu sheaves and node slabs by default.
* `--partial`, `--node`, `--only-partial`, and `--only-node` affect only kernel < 7.0.
```

## `slub-tiny-dump`

Dump SLUB-TINY free-list reachable from slab_caches.

### Syntax

```text
usage: slub-tiny-dump [-h] [-hh] [-l] [-L] [--meta] [-R] [-s] [--hexdump-used SIZE] [--hexdump-freed SIZE] [--telescope-used SIZE] [--telescope-freed SIZE] [-r] [-n] [-q] [--skip-page2virt] [SLUB_CACHE_NAME ...]

positional arguments:
  SLUB_CACHE_NAME       filter by specific slub cache name.

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -l, --list            list all slub cache names.
  -L, --list-no-sort    list all slub cache names without sort.
  --meta                display offset information.
  -R, --reverse-walk    reverse order walk for slab_caches->list_head.
  -s, --simple          skip displaying layout and freelist.
  --hexdump-used SIZE   hexdump `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --hexdump-freed SIZE  hexdump `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-used SIZE
                        telescope `used chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  --telescope-freed SIZE
                        telescope `unused (freed) chunks` if layout is resolved (SIZE is hex, up to the chunk size).
  -r, --rescan          do not use cached offset.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
  --skip-page2virt      [FOR DEVELOPER] find the virtual address of a slab from its freelist, not by page2virt.
```

### Examples

```gdb
slub-tiny-dump kmalloc-256  # dump kmalloc-256
slub-tiny-dump --list       # list slub cache names
```

### Notes

```text
Simplified SLUB-TINY structure:

                         +-kmem_cache----------+     +-kmem_cache--+   +-kmem_cache--+
                         | cpu_sheaves (6.18~) |     | cpu_sheaves |   | cpu_sheaves |
                         | flags               |     | flags       |   | flags       |
                         | size                |     | size        |   | size        |
                         | object_size         |     | object_size |   | object_size |
                         | offset              |     | offset      |   | offset      |
       +-slab_caches-+   | name                |     | name        |   | name        |
 ...<->| list_head   |<->| list_head           |<--->| list_head   |<->| list_head   |<-> ...
       +-------------+   | node[] (~7.0)       |--+  | node[]      |   | node[]      |
                         | per_node[] (7.1~)   |  |  +-------------+   +-------------+
                         |   [0].node          |--+
                         +---------------------+  |
                                                  |
    +---------------------------------------------+
    |                                               [numa node partial page freelist]
    v                     +-slab-----------+          +-chunk---+  +-chunk---+
  +-kmem_cache_node-+     | freelist       |----+     | ^       |  | ^       |
  | partial         |---->| slab_list      |--+ |     | |offset |  | |offset |
  +-----------------+     +----------------+  | |     | v       |  | v       |
  | ...             |                         | +---->| next    |->| next    |->NULL
  +-----------------+  +----------------------+       +---------+  +---------+
                       |
                       |                            [numa node partial page freelist]
                       |  +-slab-----------+          +-chunk---+  +-chunk---+
                       |  | freelist       |----+     | ^       |  | ^       |
                       +->| slab_list      |--+ |     | |offset |  | |offset |
                          +----------------+  | |     | v       |  | v       |
                                              | +---->| next    |->| next    |->NULL
                       +----------------------+       +---------+  +---------+
                       |
                       v
                      ...

* SLUB-TINY was introduced in kernel 6.2.
* A slab whose chunks are all in use is not displayed. Use `slab-contains` (if you know the address) or
  `kvmmap` (if you want to see all slabs even if it takes time).
```

## `vmalloc-dump`

Dump vmalloc used list and freed list.

### Syntax

```text
usage: vmalloc-dump [-h] [-hh] [--only-used | --only-freed] [--meta] [--hexdump-used SIZE] [--telescope-used SIZE] [-r] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  --only-used           display only the areas of the vmap_area lists (in-use, unpurged and pooled).
  --only-freed          display only the free ranges of free_vmap_area_list (v5.2~).
  --meta                display offset information.
  --hexdump-used SIZE   hexdump the first SIZE bytes of each in-use area except VM_IOREMAP (SIZE is hex).
  --telescope-used SIZE
                        telescope the first SIZE bytes of each in-use area except VM_IOREMAP (SIZE is hex).
  -r, --rescan          do not use cache.
  -n, --no-pager        do not use the pager.
  -q, --quiet           show result only.
```

### Examples

```gdb
vmalloc-dump -q
```

### Notes

```text
Simplified vmalloc structure:

                                       +-vmap_area--+
                                       | va_start   |
                                       | va_end     |
+---------------------------------+    | ...        |
| vmap_area_list (~v6.8)          |--->| list       |--->...
| vmap_nodes[i].busy.head (v6.9~) |    | ...        |
+---------------------------------+    | vm         |---->+-vm_struct--+
                                       | ...        |     | ...        |
                                       +------------+     | flags      |
                                                          | ...        |
                                                          +------------+
+-pooled----------------------------+    +-vmap_area--+
| vmap_nodes[i].pool[].head (v6.9~) |    | va_start   |
+-unpurged--------------------------+    | va_end     |
| vmap_nodes[i].lazy.head (v6.9~)   |    | ...        |
| purge_vmap_area_list (v5.11~v6.8) |--->| list       |--->...
| vmap_purge_list (v4.7~v5.10)      |--->| purge_list |--->...
+-----------------------------------+    | ...        |
                                         +------------+
                           +-vmap_area--+
                           | va_start   |
(v5.2~)                    | va_end     |
+---------------------+    | ...        |
| free_vmap_area_list |--->| list       |--->...
+---------------------+    | ...        |
                           +------------+

`unpurged` is an area freed lazily but not purged yet, and `pooled` is a purged area kept for reuse.
`free` is a range that the vmalloc allocator does not use, not a history of vfree(). The allocator manages the
whole address space, so some ranges (e.g., the first and the last) are outside of the vmalloc space.

flags (`vm_struct.flags`, whose other bits depend on the kernel version):
  0x1: VM_IOREMAP, 0x2: VM_ALLOC, 0x4: VM_MAP, 0x8: VM_USERMAP
```

# 06-i. Qemu-system/KGDB Cooperation - Linux Dynamic Inspection

## `kmalloc-allocated-by`

Call predefined system-calls and print kmalloc-N chunks allocated and freed.

### Syntax

```text
usage: kmalloc-allocated-by [-h] [-f FILTER] [-N] [-t] [-d] [-p PID] [--meta]

options:
  -h, --help           show this help message and exit
  -f, --filter FILTER  filter specified name (e.g., kmalloc-XX)
  -N, --print-null     display kfree(NULL).
  -t, --backtrace      display backtrace.
  -d, --dump-chunk     dump the first 0x40 bytes of each chunk.
  -p, --pid PID        select the `sleep` process of this pid.
  --meta               display offset information before tracing.
```

### Examples

```gdb
kmalloc-allocated-by       # simple output
kmalloc-allocated-by -dt   # useful output
kmalloc-allocated-by -p 99 # select the `sleep` of pid 99 if there are multiple `sleep` processes
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system (#PF may occur).
Disable `-smp N` option for qemu-system (write memory error may occur).
Append `tsc=unstable` option for kernel cmdline.
This command requires CONFIG_RANDSTRUCT=n.
This command requires GDB 11 or later.
The test starts when the selected `sleep` wakes up, so start one of a short time (e.g., `/bin/sleep 5 &`).
The selected `sleep` runs the syscalls and exits at the end, so it must be a disposable one.
The syscalls on files are tested in /tmp of the guest, so `sleep` must be able to create a directory there.
`(softirq)` is shown if a softirq interrupted the syscall, e.g., RCU frees what the previous syscalls allocated.
What another task frees later (e.g., kfree_rcu() by kworker) is not shown. Use `kmalloc-tracer` to see it.
```

## `kmalloc-tracer`

Collect and display information when kmalloc/kfree is called.

### Syntax

```text
usage: kmalloc-tracer [-h] [-f FILTER] [-T TASK_NAME] [-N] [-t] [-d] [-p] [--meta]

options:
  -h, --help            show this help message and exit
  -f, --filter FILTER   filter specified slab name (e.g., kmalloc-XX)
  -T, --task-name TASK_NAME
                        filter specified task name (e.g., sh)
  -N, --print-null      display kfree(NULL).
  -t, --backtrace       display backtrace.
  -d, --dump-chunk      dump the first 0x40 bytes of each chunk.
  -p, --enable-page-allocator-trace
                        in addition to kmalloc and kfree, it also monitors the page allocator.
  --meta                display offset information before tracing.
```

### Examples

```gdb
kmalloc-tracer       # simple output
kmalloc-tracer -dt   # useful output
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system (#PF may occur).
Append `tsc=unstable` option for kernel cmdline.
The objects of the caches other than kmalloc-* (e.g., by kmem_cache_alloc) are not traced.
This command requires CONFIG_RANDSTRUCT=n.
Only resolved hooks are observed; nested wrappers (hooked functions calling each other) are folded.
Unknown tasks use CPU/thread and stack identity; non-local exits may leave returns unobserved.
kfree_rcu() of a cache with sheaves (v6.18~) returns the objects without the hooked functions.
```

## `kpage-watch`

Track the alloc/free/slab lifecycle of a physical page (PFN) for cross-cache analysis.

### Syntax

```text
usage: kpage-watch [-h] [-p PAGE] [--pfn PFN] [-s] [-t] [ADDRESS ...]

positional arguments:
  ADDRESS              the virtual address(es) whose backing page is watched.

options:
  -h, --help           show this help message and exit
  -p, --page PAGE      watch by `struct page` address instead of a virtual address (can be repeated).
  --pfn PFN            watch by page frame number (PFN) (can be repeated).
  -s, --stop-on-reuse  stop at the first reuse (a re-allocation after a free).
  -t, --backtrace      display a backtrace for each event.
```

### Examples

```gdb
kpage-watch 0xffff888012345600                           # watch the page backing this virtual address
kpage-watch 0xffff888012345600 0xffff888012346000        # watch several pages at once
kpage-watch -p 0xffffea000048d140 -p 0xffffea000048d180  # watch by struct page address
kpage-watch --pfn 0x12345 --pfn 0x12346                  # watch by PFN
kpage-watch 0xffff888012345600 -s                        # stop at the first reuse
timeout 60 kpage-watch 0xffff888012345600                # stop after 60 seconds
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system (#PF may occur).
Append `tsc=unstable` option for kernel cmdline.
This command requires CONFIG_RANDSTRUCT=n.
Ctrl-C may be lost while the hooks are hit one after another; use `timeout` to stop it.
The pages taken by alloc_contig_range (e.g., CMA, 1GB hugetlb) are not shown as ALLOC.
The memory compaction may take a free page and give it back, which is shown as FREE without ALLOC.
```

## `ktrace`

Trace arguments and returns of the specified kernel functions.

### Syntax

```text
usage: ktrace [-h] [--asmlinkage] [-T TASK_NAME] [-t] [-m MAX_COUNT] FUNCTION [FUNCTION ...]

positional arguments:
  FUNCTION              exact kernel function names (or MODULE.FUNCTION for the function of a module).

options:
  -h, --help            show this help message and exit
  --asmlinkage          use the i386 stack ABI for selected functions.
  -T, --task-name TASK_NAME
                        filter specified task name (e.g., sh)
  -t, --backtrace       display a backtrace for each call.
  -m, --max-count MAX_COUNT
                        stop at the entry of the N-th traced call (0: unlimited).
```

### Examples

```gdb
ktrace commit_creds prepare_kernel_cred
ktrace -T sh -m 10 do_sys_openat2   # trace the first 10 calls by `sh`
ktrace ko_test.my_ioctl             # trace a function of the module `ko_test`
timeout 30 ktrace do_sys_openat2    # stop after 30 seconds
```

### Notes

```text
The task name requires CONFIG_RANDSTRUCT=n.
Arguments are six guessed machine words; function prototypes and pt_regs syscall arguments are not decoded.
Tracing continues until interrupted or stopped by another breakpoint; tracing breakpoints are then removed.
Ctrl-C may be lost while the hooks are hit one after another; use `timeout` or `-m` to stop it.
```

## `kuaf-watch`

Track the alloc/free/reuse lifecycle of a slab object (or an entire cache) for UAF analysis.

### Syntax

```text
usage: kuaf-watch [-h] [-c CACHE] [-s] [-t] [-w] [ADDRESS ...]

positional arguments:
  ADDRESS              the slab object address(es) (or interior pointer) to watch.

options:
  -h, --help           show this help message and exit
  -c, --cache CACHE    follow an entire slab cache by name instead of specific objects.
  -s, --stop-on-reuse  stop at the first reuse (re-allocation) event.
  -t, --backtrace      display a backtrace for each event.
  -w, --watch-access   stop at the first access to the freed object (needs ADDRESS).
```

### Examples

```gdb
kuaf-watch 0xffff888012345600                     # watch one object's alloc/free/reuse
kuaf-watch 0xffff888012345600 0xffff888012345700  # watch several objects at once
kuaf-watch --cache kmalloc-256                    # watch every object of a cache
kuaf-watch 0xffff888012345600 -s                  # break at the first reuse
kuaf-watch 0xffff888012345600 -w                  # break at the use after free
timeout 60 kuaf-watch 0xffff888012345600          # stop after 60 seconds
```

### Notes

```text
Disable `-enable-kvm` option for qemu-system (#PF may occur).
Append `tsc=unstable` option for kernel cmdline.
This command requires CONFIG_RANDSTRUCT=n.
`-w` sets an access watchpoint from the return of the free to the allocation. The accesses in an allocation,
also by the code called from it (e.g., the shrinkers), do not stop it but are listed at the end. The others by
the allocator (e.g., deactivate_slab() of SLUB), by the RCU readers of a SLAB_TYPESAFE_BY_RCU cache, and the
reuse of the slab page are reported too.
The object of another cache that overlaps ADDRESS but starts at another address is not reported.
Ctrl-C may be lost while the hooks are hit one after another; use `timeout` to stop it.
```

## `thunk-tracer`

Collect and display the callers and targets of the indirect call thunks (x64/x86 only).

### Syntax

```text
usage: thunk-tracer [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
This command requires the retpoline mitigation on v5.16~ (and the stable kernels with the retbleed fixes).
Otherwise (e.g., eIBRS CPUs, `spectre_v2=off` and `mitigations=off`), most calls of the thunks are rewritten
to `call *%reg` or to the ITS thunks allocated at runtime, and they are not observed.
The assembly code before v5.9 has the retpoline inline, so its indirect calls (e.g., of the interrupt handlers
and the functions of the kernel threads) are not observed.
```

## `usermodehelper-tracer`

Collect and display the usermode helpers (path and argv) started via call_usermodehelper_setup.

### Syntax

```text
usage: usermodehelper-tracer [-h] [-e] [-t]

options:
  -h, --help       show this help message and exit
  -e, --envp       display the environment variables too.
  -t, --backtrace  display backtrace.
```

### Notes

```text
With CONFIG_STATIC_USERMODEHELPER=y (v4.11~), the kernel executes CONFIG_STATIC_USERMODEHELPER_PATH instead.
It is shown if the embedded kernel config is available or the code of x64/x86/ARM64/ARM32 tells it.
```

# 06-j. Qemu-system/KGDB Cooperation - TrustZone

## `bsm`

Set a breakpoint in virtual memory by specifying the physical memory of the secure world.

### Syntax

```text
usage: bsm [-h] [-v] PHYS_ADDRESS

positional arguments:
  PHYS_ADDRESS   the target physical address to set a breakpoint.

options:
  -h, --help     show this help message and exit
  -v, --verbose  verbose output.
```

### Examples

```gdb
bsm 0xe1008d8
```

## `optee-bget-dump`

Dump bget allocator of OPTEE-Trusted-App.

### Syntax

```text
usage: optee-bget-dump [-h] [-hh] [-m OFFSET_malloc_ctx | -a ADDRESS] [--ta-bits {32,64}] [--ta-base TA_BASE] [-n] [-v]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -m, --malloc_ctx OFFSET_malloc_ctx
                        The offset of `malloc_ctx` at OPTEE-TA.
  -a, --malloc-ctx-addr ADDRESS
                        the address of `malloc_ctx` (e.g., `malloc_ctx` or `nex_malloc_ctx` of OPTEE-OS).
  --ta-bits {32,64}     TA ABI width (required when the TA ABI cannot be read from user execution state).
  --ta-base TA_BASE     select the executable user mapping starting at this address.
  -n, --no-pager        do not use the pager.
  -v, --verbose         verbose output.
```

### Examples

```gdb
optee-bget-dump -m 0x2a408
optee-bget-dump -a 0x656e8148   # e.g., malloc_ctx of OPTEE-OS
```

### Notes

```text
This command requires OP-TEE 3.5.0 or later.
Stop in the TA (e.g., with optee-break-ta). For the heap of OPTEE-OS, stop in OPTEE-OS and use -a.
TA ABI is independent of the TEE core ABI. Use --ta-bits 32 for an AArch32 TA on an AArch64 core.
Without --ta-bits, the ABI is taken from the current user execution state; AArch64 core stops without -a require it.
Use --ta-base to select a mapping when ldelf is absent or more than two executable mappings are present.
If the TA uses a shared library, malloc_ctx may be in the library. The offset of -m is from the selected mapping,
so give the base of the library to --ta-base for it.

Simplified heap structure:

+-malloc_ctx----------------------+         +-freed chunk------------+
| bufsize prevfree                |<--+ +-->| bufsize prevfree       |= 0 (if upper chunk is used)  +--> ...
| bufsize bsize                   |   | |   | bufsize bsize          |= the size of this chunk      |
| struct bfhead *flink            |-----+   | struct bfhead *flink   |------------------------------+
| struct bfhead *blink            |   +-----| struct bfhead *blink   |
| (bufsize totalloc)              |         |                        |
| (long numget)                   |         |                        |
| (long numrel)                   |         |                        |
| (uint64_t free2_sum)            |         +-used chunk-------------+
| struct malloc_pool* pool        |         | bufsize prevfree       |= the size of upper chunk (if it is freed)
| size_t pool_len                 |         | bufsize bsize          |= the size of this chunk (negative number)
| (struct pta_stats_alloc mstats) |         | uchar user_data[]      |= -bsize - 2 * sizeof(bufsize) bytes
+---------------------------------+         |                        |
                                            |                        |
                                            +------------------------+
```

## `optee-break-ta`

Set a breakpoint to OPTEE-TA.

### Syntax

```text
usage: optee-break-ta [-h] [--ta-base TA_BASE] [--persistent] [-v] (-f TA_FILE | -r | TA_OFFSET)

positional arguments:
  TA_OFFSET             the breakpoint target offset of OPTEE-TA.

options:
  -h, --help            show this help message and exit
  -f, --ta-file TA_FILE
                        parse the TA file (or ELF file) and stop at the entry point.
  -r, --remove-breakpoint
                        remove the internal breakpoint.
  --ta-base TA_BASE     select the executable user mapping starting at this address.
  --persistent          arm a new temporary breakpoint on every TA entry.
  -v, --verbose         show memory map if stopped at __thread_enter_user_mode.
```

### Examples

```gdb
optee-break-ta 0x2784
optee-break-ta -f /path/to/deadbeef-dead-dead-dead-deaddeadbeef.ta
optee-break-ta -r   # remove the internal breakpoint (e.g., the one kept by --persistent)
```

### Notes

```text
It is not straightforward to set a breakpoint on a Trusted Application (TA) while you are still
in the normal world, because at that moment the TA has not yet been loaded into the secure world.

The TA is loaded only when the TEE OS routine thread_enter_user_mode stops for the second time.
 - At the 1st stop, only ldelf (the user-space loader that actually loads the TA) is executed,
   so the TA is still absent.
 - At the 2nd stop, ldelf has finished and the TA is finally present in memory.

With -f of a TA, the executable user mapping that has the UUID of the TA (in .ta_head) is selected,
so the entries of ldelf and other TAs are skipped until that TA is entered (use -r to give up waiting).
Otherwise, exactly two executable user mappings are required; the higher one is selected as the TA.
After two unsuccessful selections, execution stops and the internal breakpoint is deleted.
Use --ta-base when ldelf is absent or shared libraries add mappings. Offsets are relative to this mapping.
TEE OS which pages the TA (CFG_PAGED_USER_TA) splits its mappings, so either -f or --ta-base is needed.
With both -f and --ta-base, the mapping at the base must also have the UUID of the TA.
The internal breakpoint is deleted after arming the target once; --persistent keeps tracking TA entries.
It is neither shown by `info breakpoints` nor deleted by `delete`, so use -r to delete it.
```

## `optee-shm-list`

List dynamic shared-memory buffers currently registered in OP-TEE (for OP-TEE v3.9.0~).

### Syntax

```text
usage: optee-shm-list [-h] [--phys-bits {32,64}] [-n]

options:
  -h, --help           show this help message and exit
  --phys-bits {32,64}  paddr_t width of an ARM32 core (default: debug type, otherwise 32).
  -n, --no-pager       do not use the pager.
```

### Notes

```text
With CFG_CORE_FFA=y, the shared memory is `mobj_ffa`, which is not linked to `reg_shm_list`.
- state shows `guarded` (not registered by the normal world, e.g., the one for a call or an RPC),
  `releasing` (being unregistered), `release_frees` (to be freed), or `-` for none of them.
```

## `optee-smc-service-dump`

Dump the OPTEE SMC (EL3) service (specifically, the arm-trusted-firmware implementation).

### Syntax

```text
usage: optee-smc-service-dump [-h] [-n] [-v]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
  -v, --verbose   verbose output.
```

## `optee-ta-dump`

The base command to dump OPTEE Trusted Application.

### Syntax

```text
usage: optee-ta-dump [-h] {memory,dir} ...

options:
  -h, --help    show this help message and exit

command:
  {memory,dir}
```

## `optee-ta-dump dir`

Dump the OPTEE-Trusted-App list from host directory.

### Syntax

```text
usage: optee-ta-dump dir [-h] [-n] [-v] HOST_DIR

positional arguments:
  HOST_DIR        The host directory of the extracted guest rootfs or /lib/optee_armtz/ (searched recursively).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
  -v, --verbose   verbose output.
```

### Examples

```gdb
optee-ta-dump dir /path/to/rootfs/lib/optee_armtz
optee-ta-dump dir /path/to/rootfs  # search lib/optee_armtz/, vendor/lib/optee_armtz/, etc.
```

### Notes

```text
- Symlink: the symlink points outside HOST_DIR (e.g., an absolute path), so it is not followed.
- UUID mismatch: the UUID in the header differs from the filename, so OP-TEE refuses to load the TA.
```

## `optee-ta-dump memory`

Dump the OPTEE-Trusted-App list from OPTEE kernel memory.

### Syntax

```text
usage: optee-ta-dump memory [-h] [-hh] [-o] [-n]

options:
  -h, --help            show this help message and exit
  -hh, --help-simple    show help without ASCII diagram.
  -o, --for-old-version
                        for OP-TEE OS before v3.12.0.
  -n, --no-pager        do not use the pager.
```

### Notes

```text
Walk the global TEE context list (`tee_ctxes`) and print `struct tee_ta_ctx` currently linked to it.
- A context is added to this list when its TA starts to be loaded, before `ldelf` runs,
  and it is removed if the load fails. A TA still being loaded by `ldelf` has no flags (`none`) yet.
- A TA that has never been opened will therefore not appear here.
- The entry is removed when the last session is closed and the context is freed,
  so terminated TAs usually vanish from the list. Early TAs follow the same rule.
- Only a TA with both `TA_FLAG_SINGLE_INSTANCE` and `TA_FLAG_INSTANCE_KEEP_ALIVE` (e.g., most pseudo-TAs)
  stays linked. Even then, a panicked TA is removed unless it has `TA_FLAG_INSTANCE_KEEP_CRASHED`.
- ref_count shows the number of sessions currently open for that TA (the live open-session reference counter),
  not a cumulative load count.
- state shows `busy` (a session is running in the TA), `initializing` (the TA is being loaded by `ldelf`)
  and `panicked(CODE)` (the TA has panicked with CODE), or `-` for none of them.

Simplified structure (v3.12.0~):

+-tee_ctxes-+  +->+-tee_ta_ctx---------------------+  +->+-tee_ta_ctx----+
| tqh_first |--+  | uint32_t flags                 |  |  | ...           |
| tqh_last  |     | link.tqe_next                  |--+  | link.tqe_next |---> NULL
+-----------+     | link.tqe_prev                  |     | ...           |
                  | TEE_UUID ts_ctx.uuid           |     +---------------+
                  | ts_ops *ts_ctx.ops             |
                  | uint32_t panicked              |
                  | uint32_t panic_code            |
                  | uint32_t ref_count             |
                  | bool busy                      |
                  | bool is_initializing (v4.3.0~) |
                  | bool is_releasing (v4.0.0~)    |
                  | condvar busy_cv                |
                  +--------------------------------+

Simplified structure (~v3.11.0, for -o):

+-tee_ctxes-+  +->+-tee_ta_ctx------------------+  +->+-tee_ta_ctx----+
| tqh_first |--+  | TEE_UUID uuid               |  |  | ...           |
| tqh_last  |     | tee_ta_ops *ops             |  |  | link.tqe_next |---> NULL
+-----------+     | uint32_t flags              |  |  | ...           |
                  | link.tqe_next               |--+  +---------------+
                  | link.tqe_prev               |
                  | uint32_t panicked           |
                  | uint32_t panic_code         |
                  | uint32_t ref_count          |
                  | bool busy                   |
                  | bool initializing (v3.6.0~) |
                  | condvar busy_cv             |
                  +-----------------------------+
```

## `wsm`

Write secure memory via qemu-system memory map.

### Syntax

```text
usage: wsm [-h] (--phys | --off | --virt) [-v] {byte,short,dword,qword,string,hex} VALUE ADDRESS

positional arguments:
  {byte,short,dword,qword,string,hex}
                        the mode that represents the value of the argument.
  VALUE                 write value.
  ADDRESS               write target address.

options:
  -h, --help            show this help message and exit
  --phys                treat ADDRESS as a physical address.
  --off                 treat ADDRESS as an offset from the start of secure memory.
  --virt                treat ADDRESS as a virtual address.
  -v, --verbose         verbose output.
```

### Examples

```gdb
wsm dword 0x41414141 --phys 0xe11e3d0     # absolute (physical/non-ASLR) address of secure memory
wsm string "AA\\x41\\x41" --off 0x11e3d0  # the offset of secure memory
wsm hex "4141 4141" --off 0x11e3d0        # hex string is supported (invalid characters are ignored)
wsm byte 0x41 --virt 0x783ae3d0           # secure memory ASLR is supported
```

## `xsm`

Dump secure memory via qemu-system memory map.

### Syntax

```text
usage: xsm [-h] (--phys | --off | --virt) [-m MODE] [-v] /FMT ADDRESS

positional arguments:
  /FMT             output format: /[COUNT][x|i][b|h|w|g] (same as xp).
  ADDRESS          dump target address.

options:
  -h, --help       show this help message and exit
  --phys           treat ADDRESS as a physical address.
  --off            treat ADDRESS as an offset from the start of secure memory.
  --virt           treat ADDRESS as a virtual address.
  -m, --mode MODE  the instruction set for i: arm or thumb (same as xp).
  -v, --verbose    verbose output.
```

### Examples

```gdb
xsm /16xw --phys 0xe11e3d0   # absolute (physical/non-ASLR) address of secure memory
xsm /16xw --off 0x11e3d0     # the offset from secure memory area
xsm /16xw --virt 0x783ae3d0  # secure memory ASLR is supported
```

# 06-k. Qemu-system/KGDB Cooperation - SMM

## `smm-dump`

Dump the detected SMRAM range to a file.

### Syntax

```text
usage: smm-dump [-h] [-f] [-c]

options:
  -h, --help    show this help message and exit
  -f, --force   try to dump even when the current CPU is not in SMM.
  -c, --commit  actually perform the dump.
```

### Examples

```gdb
smm-dump
smm-dump --commit
smm-dump --commit --force
```

### Notes

```text
An in-SMM dump uses the current CPU's SMM address space.
A forced dump outside SMM is best-effort because chipset access controls may return masked bytes.
```

## `smm-status`

Display the current SMM status and an SMRAM preview.

### Syntax

```text
usage: smm-status [-h] [-q] [-n]

options:
  -h, --help      show this help message and exit
  -q, --quiet     print only in_smm, not_in_smm, or unknown.
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
smm-status
smm-status --quiet
```

### Notes

```text
The QEMU monitor SMM flag is preferred.
On older QEMU builds, the physical instruction address is compared with the detected SMRAM range.
The preview uses the physical instruction address in SMRAM, or the detected SMRAM base.
```

# 06-l. Qemu-system/KGDB Cooperation - Other

## `kdiff`

Compare kernel information at two points in time.

### Syntax

```text
usage: kdiff [-h] {save,list,diff,clear} ...

options:
  -h, --help            show this help message and exit

command:
  {save,list,diff,clear}
    save                append a snapshot.
    list                list saved snapshots.
    diff                compare snapshots or a snapshot with current state.
    clear               delete saved snapshots.

usage: kdiff save [-h] [-t {task,module,sysctl,irq,syscall,idt,gdt}] [-c COMMAND]

options:
  -h, --help            show this help message and exit
  -t, --target {task,module,sysctl,irq,syscall,idt,gdt}
                        target to snapshot; may be specified multiple times. (default: all, or none with -c)
  -c, --command COMMAND
                        additional GDB command to snapshot; may be specified multiple times.

usage: kdiff list [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.

usage: kdiff diff [-h] [-t {task,module,sysctl,irq,syscall,idt,gdt}] [-c COMMAND] [-n] [N ...]

positional arguments:
  N                     snapshot index.

options:
  -h, --help            show this help message and exit
  -t, --target {task,module,sysctl,irq,syscall,idt,gdt}
                        target to compare; may be specified multiple times. (default: saved targets, or none with -c)
  -c, --command COMMAND
                        additional GDB command to compare; may be specified multiple times.
  -n, --no-pager        do not use the pager.

usage: kdiff clear [-h] N|all [N|all ...]

positional arguments:
  N|all       snapshot index or all.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
kdiff save                         # append a snapshot
kdiff list                         # list saved snapshots
kdiff diff 0 2                     # compare two saved snapshots
kdiff diff 2                       # compare snapshot 2 with current state
kdiff diff                         # compare the latest snapshot of the current kernel with current state
kdiff clear 0 1                    # delete snapshots 0 and 1
kdiff clear all                    # delete all snapshots
kdiff save -t task -t syscall      # select targets
kdiff save -c 'kops file_operations 0xffffffff81000000'
```

### Notes

```text
Compare snapshots taken from the same kernel instance.
The names of the symbols are not compared for the targets, since they depend on the symbols loaded to gdb.
```

## `ksearch-code-ptr`

Search for code pointers in the kernel data area.

### Syntax

```text
usage: ksearch-code-ptr [-h] [-d DEPTH] [-r MAX_RANGE] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -d, --depth DEPTH     depth of reference, up to 100. (default: 1)
  -r, --max-range MAX_RANGE
                        allowable offset range for each reference after the first, a multiple of the pointer size up to 0x1000 (requires -d 2 or more). (default: 0)
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Examples

```gdb
ksearch-code-ptr                 # search .data/.bss for code pointers
ksearch-code-ptr -d 2 -r 0x100   # search .data/.bss for pointers to an object with a code pointer at +0x0-0x100
```

## `qemu-device-info`

Dump device information for qemu-escape.

### Syntax

```text
usage: qemu-device-info [-h] [-d DEVICE | -l] [--qemu-binary QEMU_BINARY] [-N | -A] [-n]

options:
  -h, --help            show this help message and exit
  -d, --device DEVICE   exact device name, id, or QOM path.
  -l, --list            list active devices and owner-linked memory entries.
  --qemu-binary QEMU_BINARY
                        path to the qemu-system binary.
  -N, --no-nm           do not show QEMU symbols from nm.
  -A, --all-nm          show all symbols from nm.
  -n, --no-pager        do not use the pager.
```

### Examples

```gdb
qemu-device-info -l                           # List devices and owner-linked entry counts
qemu-device-info -d cydf-vga                  # Select exact device name
qemu-device-info -d net0                      # Select exact device id
qemu-device-info -d /machine/peripheral/net0  # Select exact QOM path
qemu-device-info -d net0 -N                   # Skip nm symbols
qemu-device-info -d net0 -A                   # Show all nm symbols
```

### Notes

```text
The selection from the -device arguments (without -d) and the symbols of nm need qemu-system on the local host.
Through the gdbstub of a remote host, -l and -d work by the monitor (`info qtree`, `info mtree` and `info qdm`).
Use `qemu-system-memory-region-dump` for more detailed physical memory-region information,
from another GDB attached to the qemu-system process (not through the gdbstub).
```

## `uefi-ovmf-info`

Print UEFI OVMF info.

### Syntax

```text
usage: uefi-ovmf-info [-h] [--start START] [--end END] [--pei-bits {32,64}] [--dxe-bits {32,64}] [--images] [--hobs] [-n]

options:
  -h, --help          show this help message and exit
  --start START       physical search range start (inclusive).
  --end END           physical search range end (exclusive).
  --pei-bits {32,64}  override PEI table pointer width.
  --dxe-bits {32,64}  override DXE table pointer width.
  --images            also print the loaded images.
  --hobs              also print the HOB list.
  -n, --no-pager      do not use the pager.
```

# 07-a. Misc - Conversion

## `addressify`

Convert hex bytes to an address using the specified byte order.

### Syntax

```text
usage: addressify [-h] [-b {little,big}] VALUE [VALUE ...]

positional arguments:
  VALUE                 the string to convert.

options:
  -h, --help            show this help message and exit
  -b, --byte-order {little,big}
                        the input byte order (default: little, independent of the target).
```

### Examples

```gdb
addressify "00 30 e0 f7 ff 7f"
addressify 00 30 e0 f7 ff 7f
addressify --byte-order big 7f ff f7 e0 30 00
```

## `convert`

The base command to convert values to various formats.

### Syntax

```text
usage: convert [-h] {memory,value} ...

options:
  -h, --help      show this help message and exit

command:
  {memory,value}
```

## `convert memory`

Convert memory values to various formats.

### Syntax

```text
usage: convert memory [-h] [-n] [-v] LOCATION SIZE

positional arguments:
  LOCATION        start address to convert.
  SIZE            the size to convert (up to 1 MiB).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
  -v, --verbose   enable verbose mode for SIZE up to 0x1000.
```

### Examples

```gdb
convert memory $rsp 0x20
```

## `convert value`

Convert values to various formats.

### Syntax

```text
usage: convert value [-h] [--hex | -e] [-n] [-v] VALUE

positional arguments:
  VALUE           the value or string to convert.

options:
  -h, --help      show this help message and exit
  --hex           interpret VALUE as hex. Invalid characters are ignored.
  -e, --eval      evaluate VALUE as an expression (e.g., `$pc`), and convert the result as a number.
  -n, --no-pager  do not use the pager.
  -v, --verbose   enable verbose mode.
```

### Examples

```gdb
convert value 0xdeadbeef
convert value "\\x41\\x42\\x43\\x44" -v
convert value --hex "41 42 43 44" -v
convert value -e $pc
convert value -- -0x10  # `--` is needed for a negative value other than decimal
```

## `cpp-demangle`

Demangle C++ names by the Itanium C++ ABI.

### Syntax

```text
usage: cpp-demangle [-h] [-t] NAME [NAME ...]

positional arguments:
  NAME        the mangled name to demangle.

options:
  -h, --help  show this help message and exit
  -t, --type  demangle types such as RTTI names (e.g., `St9exception`).
```

### Examples

```gdb
cpp-demangle _ZNK2ns3Foo3barEiPKc
cpp-demangle _ZTV3Foo _ZTI3Foo
cpp-demangle -t N2ns3FooE
```

### Notes

```text
Uses the demangler of GDB (`demangle -l c++`).
```

## `cpp-mangle`

Mangle a C++ name by the Itanium C++ ABI.

### Syntax

```text
usage: cpp-mangle [-h] [-t] NAME [NAME ...]

positional arguments:
  NAME        the demangled name to mangle. The words are joined with a space into one name.

options:
  -h, --help  show this help message and exit
  -t, --type  mangle a type (the form of RTTI names) instead of a function or variable.
```

### Examples

```gdb
cpp-mangle 'ns::Foo::bar(int, char const*) const'
cpp-mangle 'std::vector<int, std::allocator<int> >::push_back(int const&)'
cpp-mangle 'vtable for ns::Foo'
cpp-mangle 'foo(int) [clone .cold]'
cpp-mangle -t 'ns::Foo*'
```

### Notes

```text
Uses the Itanium C++ ABI (Linux GCC/Clang). NAME is written in the form printed by `cpp-demangle`.
Typedefs and default template arguments are not expanded, except std::istream, std::ostream, std::iostream and
std::string (Ss, that of the old ABI. Write std::__cxx11::basic_string<...> for the new one).
Constructors and destructors are encoded as the complete object variants (C1/D1), and the others are also shown.
`decltype(nullptr)` in template arguments is a type, and the nullptr value of GCC (LDnE) is also shown.
A function named as its scope is a constructor unless the return type is written (e.g., `void fn2::fn2(int)`).
An operator with one parameter in a scope is treated as a binary member operator,
unless the scope is `std` or `(anonymous namespace)`.
`half` and `decimal32/64/128` as a type are the builtin ones, unless they are in a scope (e.g., `Imath_3_1::half`).
A name without the function is the local class if it appears before (e.g., `L` of `f()::L::L(L const&)`),
so write `::L` for a global class of the same name.
Template parameter references (T_), parameter packs and internal linkage are not recovered from the demangled form,
so function templates and such symbols may differ from the compiler output.
The 2nd and later local names of the same spelling are taken as the 1st (e.g., `_ZZ1fvE1x_0` as `_ZZ1fvE1x`),
and a local name of `main` or a C function as that of a namespace (e.g., `_ZZ4mainE1x` as `_ZN4main1xE`).
A function template needs its return type, also in a local name (e.g., `int lt<int>(int)::e` for `lt<int>(int)::e`).
Lambdas, unnamed types and expressions in template arguments are unsupported.
A local type of a function template is unsupported (e.g., `typeinfo for lt<int>(int)::Loc`).
Thunks and construction vtables are unsupported, since their offsets are not in the demangled form.
Names of a C++20 module are unsupported (e.g., `foo@mod(int)`), and `@mod` at the end is taken as a symbol version.
```

## `u2d`

Compare bit reinterpretation and numeric conversion for double/float and unsigned integers.

### Syntax

```text
usage: u2d [-h] VALUE

positional arguments:
  VALUE       an integer (decimal/hex/octal), a floating-point value or an expression (e.g., `$rax`).

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
u2d 0xdeadbeef
u2d 0.12345
u2d 1.2345e-1
u2d -- -1.5e-3
u2d $xmm0.v2_double[0]
```

### Notes

```text
Supports 32-bit float/uint and 64-bit double/ull (not 80-bit or 128-bit).
Integer inputs use their low 64/32 bits; use a decimal point or exponent for floating-point input.
Integer round trips outside the unsigned range are marked <out of range>.
```

## `unsigned`

Show the value as unsigned and signed in each width of 8, 16, 32 and 64 bits.

### Syntax

```text
usage: unsigned [-h] VALUE

positional arguments:
  VALUE       the value to convert.

options:
  -h, --help  show this help message and exit
```

### Examples

```gdb
unsigned -- -0xa0
```

### Notes

```text
In each width, a positive VALUE that fits with the MSB clear is taken as the absolute value of a negative number,
and the others are masked to the width.
```

# 07-b. Misc - Search

## `constgrep`

Grep for lines with #define in header files (default: host /usr/include).

### Syntax

```text
usage: constgrep [-h] [-r DIRECTORY] GREP_PATTERN

positional arguments:
  GREP_PATTERN          filter by regex, which is matched from within the macro name (not the value).

options:
  -h, --help            show this help message and exit
  -r, --root DIRECTORY  header search directory (e.g. SYSROOT/usr/include; default: host /usr/include).
```

### Examples

```gdb
constgrep '__NR_'
constgrep -r /path/to/sysroot/usr/include '__NR_'
```

### Notes

```text
The regex is of Python `re`, not of grep (e.g., `O_(RDONLY|WRONLY)$`, not `O_\(RDONLY\|WRONLY\)$`).
Enclose GREP_PATTERN in double quotes, and put a backslash before each backslash and double quote (e.g., "AT_\\w+").
A file over 64 MiB is skipped, since it is not a header.
```

# 07-c. Misc - Generation

## `bytearray`

Generate a bytearray to be compared with possible badchars (ported from mona.py).

### Syntax

```text
usage: bytearray [-h] [-b BADCHARS] [-d]

options:
  -h, --help   show this help message and exit
  -b BADCHARS  characters to exclude in hex (`\x` and `0x` are allowed), where `-` or `..` makes a range. may be specified multiple times.
  -d           dump to bytearray-*.{txt,bin} in /tmp/gef.
```

### Examples

```gdb
bytearray -b 414243 -b 51-53 -b 61..63
bytearray -b 0x00,0x0a,0x0d
```

## `pattern`

The base command to create or search for a de Bruijn cyclic pattern (compatible with pwntools).

- Alias: `cyclic`

### Syntax

```text
usage: pattern [-h] {create,search} ...

options:
  -h, --help       show this help message and exit

command:
  {create,search}
```

## `pattern create`

Generate a de Bruijn cyclic pattern.

- Alias: `pattc`

### Syntax

```text
usage: pattern create [-h] [-c CHARSET] [-n PERIOD] [SIZE]

positional arguments:
  SIZE                  the size of the pattern (up to 16 MiB). (default: pattern.length, up to the maximum)

options:
  -h, --help            show this help message and exit
  -c, --charset CHARSET
                        the charset of the pattern. (default: abc..z)
  -n, --period PERIOD   the length of each unique subsequence. (default: target pointer size)
```

## `pattern search`

Search for the cyclic de Bruijn pattern generated by `pattern create`.

- Alias: `patto`

### Syntax

```text
usage: pattern search [-h] [-c CHARSET] [-n PERIOD] [-w {1,2,4,8}] [-d] [PATTERN] [SIZE]

positional arguments:
  PATTERN               the value, address, or string to search for.
  SIZE                  the size of the pattern (up to 16 MiB), which comes first with --detect. (default: pattern.length * 64, up to the maximum)

options:
  -h, --help            show this help message and exit
  -c, --charset CHARSET
                        the charset of the pattern. (default: abc..z)
  -n, --period PERIOD   the length of each unique subsequence. (default: target pointer size)
  -w, --width {1,2,4,8}
                        the integer search width in bytes. (default: target pointer size, or PERIOD if shorter)
  -d, --detect          detect patterns in registers and their targets.
```

### Examples

```gdb
pattern search $pc
pattern search 0x61616164                # on 32-bit
pattern search 0x6161616161616164        # on 64-bit
pattern search -n 4 0x61616164           # on 64-bit, with `pattern create -n 4`
pattern search aaab                      # on 32-bit
```

## `print-format`

Print memory as hex or as data literals for Python, C, JavaScript, or assembly.

- Alias: `pf`, `gethex`

### Syntax

```text
usage: print-format [-h] [-f {py,c,js,asm,gas,hex,hexn,hexs,hexsn}] [-b {8,16,32,64}] [-l LENGTH | -t TO_ADDR] LOCATION

positional arguments:
  LOCATION              the address of data to dump.

options:
  -h, --help            show this help message and exit
  -f {py,c,js,asm,gas,hex,hexn,hexs,hexsn}
                        the output format. (default: hex)
  -b {8,16,32,64}       the bit width of each element, which must be 8 for the hex formats. (default: 8)
  -l LENGTH             the number of elements. (default: 256)
  -t TO_ADDR            the end address (exclusive) instead of the length.
```

### Examples

```gdb
print-format -f py -b 8 -l 256 $rsp
```

### Notes

```text
"hexn" means hex with a newline every 16 bytes.
"hexs" means hex with a space as the separator.
"hexsn" means both of them.
JavaScript uses BigInt for 64-bit values.
"asm" uses NASM directives (db/dw/dd/dq), and "gas" uses GNU as directives (.byte/.2byte/.4byte/.8byte).
On big-endian targets, use -f asm -b 8 to preserve the original byte order.
```

# 07-d. Misc - Show Example

## `ret2dl-hint`

Hint for return-to-dl-resolve of the dynamic loader of glibc.

### Syntax

```text
usage: ret2dl-hint [-h] [{x86,x64}]

positional arguments:
  {x86,x64}   the target architecture. (default: the current architecture)

options:
  -h, --help  show this help message and exit
```

## `srop-hint`

Hint for sigreturn oriented programming.

### Syntax

```text
usage: srop-hint [-h] [--abi {linux,linux-compat,qemu-user}] [{x86,x64,arm,aarch64,riscv32,riscv64,mips,mipsn32,mips64,ppc32,ppc64,s390x,loongarch64,sparc32,sparc64,sh4,m68k,alpha,hppa,or1k,microblaze,arc32,nios2}]

positional arguments:
  {x86,x64,arm,aarch64,riscv32,riscv64,mips,mipsn32,mips64,ppc32,ppc64,s390x,loongarch64,sparc32,sparc64,sh4,m68k,alpha,hppa,or1k,microblaze,arc32,nios2}
                        the target architecture.

options:
  -h, --help            show this help message and exit
  --abi {linux,linux-compat,qemu-user}
                        the signal frame ABI for PPC64, SH4, m68k or PA-RISC32. (default: detect QEMU-user, else Linux)
```

### Notes

```text
The memory after the template also needs to be readable, otherwise sigreturn causes SIGSEGV
(640 bytes for x86, and 4 KiB for x64, arm and aarch64 on QEMU-user), so do not put it at the end of a mapping.
```

# 07-e. Misc - Calculation

## `crc32rev`

Perform CRC32 reverse calculation that finds a bridge in an ASCII character set.

### Syntax

```text
usage: crc32rev [-h] [-p POLY] [--poly-reflected] [-i INIT_VALUE] [--init-reflected] [-o XOROUT] [--refin | --no-refin] [--refout | --no-refout] [--preset {,base,ieee,isohdlc,adccp,v42,xz,pkzip,ether,aixm,q,autosar,base91d,d,bzip2,aal5,dectb,b,cdromedc,cksum,posix,iscsi,base91c,castagnoli,interlaken,c,nvme,jamcrc,mef,mpeg2,xfer,koopman,k}] [-l] [--prefix PREFIX] [--suffix SUFFIX] [--prefix-hex PREFIX_HEX] [--suffix-hex SUFFIX_HEX] [--charset CHARSET] [-b BRIDGE_LENGTH] [-c] [-k IDX CHAR] [-K IDX HEX_CHAR] [WANTED_CRC]

positional arguments:
  WANTED_CRC            target CRC value (hex).

options:
  -h, --help            show this help message and exit
  -p, --poly POLY       generator polynomial in MSB form.
  --poly-reflected      treat --poly as already reflected (LSB form, e.g., 0xedb88320).
  -i, --init-value INIT_VALUE
                        initial CRC register value in MSB form.
  --init-reflected      treat --init-value as already reflected (LSB form of the right-shift register).
  -o, --xorout XOROUT   final XOR value applied after output reflection.
  --refin               enable input reflection (LSB-first).
  --no-refin            disable input reflection (MSB-first).
  --refout              enable output reflection.
  --no-refout           disable output reflection.
  --preset {,base,ieee,isohdlc,adccp,v42,xz,pkzip,ether,aixm,q,autosar,base91d,d,bzip2,aal5,dectb,b,cdromedc,cksum,posix,iscsi,base91c,castagnoli,interlaken,c,nvme,jamcrc,mef,mpeg2,xfer,koopman,k}
                        quick parameter presets, explicit flags override preset values.
  -l, --list            print CRC presets.
  --prefix PREFIX       prefix string (ASCII).
  --suffix SUFFIX       suffix string (ASCII).
  --prefix-hex PREFIX_HEX
                        prefix string (HEX). Invalid characters are ignored.
  --suffix-hex SUFFIX_HEX
                        suffix string (HEX). Invalid characters are ignored.
  --charset CHARSET     the character set (ASCII) for bruteforce (default: 0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz_).
  -b, --bridge-length BRIDGE_LENGTH
                        the bridge length (default: from 4 up to 10).
  -c                    search up to the length 10, not stopping at the length (>= 6) with bridges found.
  -k, --known IDX CHAR  specified known fixed value at IDX (0-origin) of the bridge.
  -K, --known-hex IDX HEX_CHAR
                        specified known fixed value (HEX) at IDX (0-origin) of the bridge. Invalid characters are ignored.
```

### Examples

```gdb
crc32rev --list
crc32rev 0x41414141
crc32rev 0x41414141 --prefix AAAA --suffix BBBB
crc32rev 0x41414141 --prefix flag{ --suffix-hex 7d00 -b 8 -k 1 A -k 3 A
crc32rev 0x41414141 --preset mpeg2
```

### Notes

```text
wanted_crc == crc(prefix + bridge + suffix).
The preset `cksum` (`posix`) does not append the length of the data, unlike the cksum command.
```

## `distance`

Calculate the offset from its base address.

### Syntax

```text
usage: distance [-h] ADDRESS_A [ADDRESS_B]

positional arguments:
  ADDRESS_A   the address to calculate the offset as (A - base_addr_of(A)).
  ADDRESS_B   the address to calculate the offset as abs(A - B).

options:
  -h, --help  show this help message and exit
```

# 07-f. Misc - Diff

## `diffo`

The base command to diff the command outputs.

### Syntax

```text
usage: diffo [-h] {colordiff,git-diff,list,clear} ...

options:
  -h, --help            show this help message and exit

command:
  {colordiff,git-diff,list,clear}
```

## `diffo clear`

Clear saved outputs.

### Syntax

```text
usage: diffo clear [-h] [--all] [N ...]

positional arguments:
  N           indexes (negative from the latest) or paths to be deleted.

options:
  -h, --help  show this help message and exit
  --all       delete everything.
```

## `diffo colordiff`

Diff the two outputs by colordiff.

### Syntax

```text
usage: diffo colordiff [-h] [-n] N M

positional arguments:
  N               first diff target got from `diffo list` (negative from the latest, or path).
  M               second diff target got from `diffo list` (negative from the latest, or path).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
diffo colordiff 0 1    # diff between 0 and 1
diffo colordiff -2 -1  # diff between the last 2 outputs
```

### Notes

```text
You can check the available indexes with `diffo list`.
The options of colordiff are set by `gef config diffo.colordiff_option`.
```

## `diffo git-diff`

Diff the two outputs by git.

### Syntax

```text
usage: diffo git-diff [-h] [-n] N M

positional arguments:
  N               first diff target got from `diffo list` (negative from the latest, or path).
  M               second diff target got from `diffo list` (negative from the latest, or path).

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

### Examples

```gdb
diffo git-diff 0 1    # diff between 0 and 1
diffo git-diff -2 -1  # diff between the last 2 outputs
```

### Notes

```text
You can check the available indexes with `diffo list`.
The external diff of the git config (e.g., `diff.external`) is also used, and GDB waits until it exits.
```

## `diffo list`

List saved outputs.

### Syntax

```text
usage: diffo list [-h]

options:
  -h, --help  show this help message and exit
```

## `saveo`

Save the command outputs.

### Syntax

```text
usage: saveo [-h] GDB_CMD [ARG ...]

positional arguments:
  GDB_CMD     gdb command.
  ARG         arguments of gdb command.

options:
  -h, --help  show this help message and exit
```

### Notes

```text
Saving the output of external commands is unsupported (e.g., pipe, !ls).
The stop messages of GDB (e.g., `Breakpoint 1, main ()`) and the output of the inferior are not saved.
Nothing is saved if the command fails or is interrupted, since GDB discards the output then.
```

# 07-g. Misc - Qemu-system

## `qemu-system-memory-region-dump`

Dump memory regions for qemu-system.

### Syntax

```text
usage: qemu-system-memory-region-dump [-h] [-s] [--meta] [--qemu-version VERSION] [-n] [-q]

options:
  -h, --help            show this help message and exit
  -s, --smart           show unique ops with read/write callbacks, including attribute-aware callbacks.
  --meta                display offset information.
  --qemu-version VERSION
                        QEMU version when debug information is unavailable.
  -n, --no-pager        do not use the pager.
  -q, --quiet           enable quiet mode.
```

### Notes

```text
Attach GDB to the qemu-system process (e.g., `gdb -p PID`), not to the gdbstub of its guest.
Without the debug information of QEMU, use --qemu-version if its version is not found (e.g., a core file).
Each region is shown as `info mtree` of the monitor, with the host address of RAM and the ops of MMIO.
```

# 99. GEF Maintenance Command

## `aliases`

The base command to add, remove or list aliases.

### Syntax

```text
usage: aliases [-h] {add,rm,ls} ...

options:
  -h, --help   show this help message and exit

command:
  {add,rm,ls}
```

## `aliases add`

Add a command alias.

### Syntax

```text
usage: aliases add [-h] [-r] ALIAS ...

positional arguments:
  ALIAS         the name of the new alias.
  COMMAND       the command to run through the new alias.

options:
  -h, --help    show this help message and exit
  -r, --repeat  enable repetition of the alias (place before ALIAS).
```

### Examples

```gdb
aliases add scope telescope
```

## `aliases ls`

List command aliases.

### Syntax

```text
usage: aliases ls [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `aliases rm`

Remove a command alias.

### Syntax

```text
usage: aliases rm [-h] ALIAS

positional arguments:
  ALIAS       the name of the alias to remove.

options:
  -h, --help  show this help message and exit
```

## `gef`

The base command of GEF maintenance.

### Syntax

```text
usage: gef [-h] {help,config,save,restore,missing,reload,reset-cache,reset-breakpoint,arch-list,raise-exception,pyobj-list,avail-comm-list,dump-commands,set-arch,status,version,check-update,tmux-setup} ...

options:
  -h, --help            show this help message and exit

command:
  {help,config,save,restore,missing,reload,reset-cache,reset-breakpoint,arch-list,raise-exception,pyobj-list,avail-comm-list,dump-commands,set-arch,status,version,check-update,tmux-setup}
```

## `gef arch-list`

Display defined architecture information.

### Syntax

```text
usage: gef arch-list [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `gef avail-comm-list`

List command availability, with the reasons and requirements for unavailable commands.

### Syntax

```text
usage: gef avail-comm-list [-h] [-s] [-a | -u] [-v] [-A] [-M] [-n]

options:
  -h, --help            show this help message and exit
  -s, --sort            sort by command name.
  -a, --only-available  show only available commands.
  -u, --only-unavailable
                        show only unavailable commands.
  -v, --verbose         show full reasons and deferred checks.
  -A, --arch-table      show the table of supported architectures. (-a and -v are ignored)
  -M, --mode-table      show the table of supported GDB modes. (-a and -v are ignored)
  -n, --no-pager        do not use the pager.
```

## `gef check-update`

Check for GEF updates.

### Syntax

```text
usage: gef check-update [-h]

options:
  -h, --help  show this help message and exit
```

## `gef config`

Display or change GEF configuration.

### Syntax

```text
usage: gef config [-h] [-s] [SETTING_NAME] [SETTING_VALUE]

positional arguments:
  SETTING_NAME          setting name.
  SETTING_VALUE         setting value.

options:
  -h, --help            show this help message and exit
  -s, --show-only-changes
                        show only changed settings.
```

### Examples

```gdb
gef config context                    # show the settings starting with `context`
gef config context_stack.nb_lines 16  # set the value
gef config gef.less_option -- -R      # use `--` for the value starting with `-`
gef config context.redirect ""        # set an empty string
```

## `gef dump-commands`

Dump GEF command documentation as Markdown.

### Syntax

```text
usage: gef dump-commands [-h] [OUTPUT]

positional arguments:
  OUTPUT      output file path. (default: COMMANDS.md)

options:
  -h, --help  show this help message and exit
```

## `gef help`

Display GEF command list.

### Syntax

```text
usage: gef help [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `gef missing`

Display the GEF commands that could not be loaded with the reason.

### Syntax

```text
usage: gef missing [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
This command only detects commands that could not be loaded when GEF started.
To speed up startup, some commands lazily load required modules and dependencies.
These commands cannot be detected. Use `gef avail-comm-list -u` to check them.
```

## `gef pyobj-list`

Display defined global Python objects.

### Syntax

```text
usage: gef pyobj-list [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `gef raise-exception`

Raise an exception for development.

### Syntax

```text
usage: gef raise-exception [-h]

options:
  -h, --help  show this help message and exit
```

### Notes

```text
It shows the report of an unexpected exception of GEF (stacktrace, last GDB commands and runtime environment).
GDB goes on to the next command after it, as after the real exception.
```

## `gef reload`

Reload GEF.

### Syntax

```text
usage: gef reload [-h]

options:
  -h, --help  show this help message and exit
```

## `gef reset-breakpoint`

Show and reset all breakpoints (including GEF's internal breakpoints).

- Alias: `reset-breakpoint`

### Syntax

```text
usage: gef reset-breakpoint [-h] [-c]

options:
  -h, --help    show this help message and exit
  -c, --commit  actually delete them.
```

## `gef reset-cache`

Reset all caches.

- Alias: `reset-cache`

### Syntax

```text
usage: gef reset-cache [-h] [--hard]

options:
  -h, --help  show this help message and exit
  --hard      also delete the files under /tmp/gef.
```

### Notes

```text
`--hard` keeps the temporary files that the commands (e.g., of other GDB sessions) are using now,
but deletes the others, including the files they reuse (e.g., the outputs of rp).
```

## `gef restore`

Load settings from '~/.gef.rc'.

### Syntax

```text
usage: gef restore [-h] [-q]

options:
  -h, --help   show this help message and exit
  -q, --quiet  quiet execution.
```

### Notes

```text
If `$GEF_RC` is set when GDB starts, that file is used instead.
The settings and the aliases not in the file keep their current values.
```

## `gef save`

Save the current settings to '~/.gef.rc'.

### Syntax

```text
usage: gef save [-h] [-c] [-q]

options:
  -h, --help          show this help message and exit
  -c, --only-changes  save only the settings changed from the default.
  -q, --quiet         quiet execution.
```

### Notes

```text
If `$GEF_RC` is set when GDB starts, that file is used instead.
```

## `gef set-arch`

Set GEF's target architecture.

### Syntax

```text
usage: gef set-arch [-h] (-l | ARCH)

positional arguments:
  ARCH        target architecture, or `auto` to detect it.

options:
  -h, --help  show this help message and exit
  -l, --list  show supported architecture words.
```

### Notes

```text
The architecture is detected again when the inferior or its architecture in GDB changes.
```

## `gef status`

Display current gef status.

- Alias: `arch-info`

### Syntax

```text
usage: gef status [-h]

options:
  -h, --help  show this help message and exit
```

## `gef tmux-setup`

Split the tmux pane of GDB and redirect the context to the new pane.

- Alias: `tmux-setup`

### Syntax

```text
usage: gef tmux-setup [-h] [-r]

options:
  -h, --help   show this help message and exit
  -r, --reset  kill the panes split by GEF and reset the redirects to them.
```

### Notes

```text
- `screen` is no longer supported.

- `tmux` settings are predefined and cannot be customized in this command.
- If you want to customize it, edit `tmux_setup.py` and run `source /path/to/tmux_setup.py`.
- It can be found in https://github.com/bata24/gef/blob/dev/dev/tmux/tmux_setup.py.

- There is experimental support for `zellij` using a similar script.
- Try starting `zellij-wrapper.py` in your shell (before starting `zellij` and `gdb`).
- It can be found in https://github.com/bata24/gef/blob/dev/dev/zellij/zellij-wrapper.py.
```

## `gef version`

Display GEF version info.

- Alias: `version`

### Syntax

```text
usage: gef version [-h] [--compact]

options:
  -h, --help  show this help message and exit
  --compact   show compact style.
```

## `history`

Show all entries of the GDB command history in memory, with their numbers.

### Syntax

```text
usage: history [-h] [-n]

options:
  -h, --help      show this help message and exit
  -n, --no-pager  do not use the pager.
```

## `theme`

Customize GEF appearance.

### Syntax

```text
usage: theme [-h] [-c] [-r] [-n] [KEY] [VALUE ...]

positional arguments:
  KEY                 color theme key.
  VALUE               color theme value.

options:
  -h, --help          show this help message and exit
  -c, --color-sample  print available color names.
  -r, --reset         reset KEY (or all keys) to the default.
  -n, --no-pager      do not use the pager.
```

### Examples

```gdb
theme                         # show all theme settings
theme address_code            # show specified theme setting
theme address_code bold cyan  # set the color for code addresses
theme address_code ""         # clear the color
theme -r address_code         # reset the color to the default
```

### Notes

```text
--color-sample explicitly emits ANSI colors even when gef.disable_color or NO_COLOR is set.
```
