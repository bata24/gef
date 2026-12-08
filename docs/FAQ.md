# FAQ

## Table of Contents
- [About GEF's Files or Directories](#about-gefs-files-or-directories)
- [About the Installation](#about-the-installation)
- [About the Host Environment](#about-the-host-environment)
- [About the Guest (Debugged) Environment](#about-the-guest-debugged-environment)
- [About GEF Settings](#about-gef-settings)
- [About Commands](#about-commands)
- [About the Internal Mechanism](#about-the-internal-mechanism)
- [About the Python Interface](#about-the-python-interface)
- [About the Development Schedule](#about-the-development-schedule)
- [About Reporting, etc.](#about-reporting-etc)
- [About Orynth](#about-orynth)


# About GEF's Files or Directories

## Where is `gef.py`?
By default, GEF (`gef.py`) is placed at `$HOME/.gef/gef.py`.
If `$HOME` is unset, root uses `/root`; installation stops for other users.

GEF is primarily a single file (`gef.py`). Optional configuration and helper files may accompany it.

## What is `~/.gef.rc`?
This is the GEF configuration file. It is not present by default.

Executing the `gef save` command saves the current settings to disk (`~/.gef.rc`).
The next time GEF starts, it will automatically load this file and apply the saved settings.
This includes the current values of items configurable with `gef config` and user-defined command aliases.

## What is `~/.gdbinit`?
This is the command file that GDB will execute when it starts up.

Add one of the following commands to `.gdbinit` to load GEF automatically.
You can import GEF with Python or source `gef.py` directly.
```
# New style
python sys.path.insert(0, "/home/user/.gef"); from gef import *; Gef.main()

# Old style
source /home/user/.gef/gef.py

# Another old style
source /home/user/.gdbinit-gef.py  # In the old installer, GEF was located here
```

Notes:
- The former (new style) imports GEF using Python. Because a `*.pyc` file is generated and cached, subsequent startups are faster. This is the default setting in recent versions of GEF.
- The latter (old style) is the traditional method, where GEF is loaded directly. It takes longer to load each time, but the command is simpler.

## What is `/tmp/gef`?
This is the directory where GEF temporarily stores files.

Since it is used for caching, deleting it does not cause any issues.
It will be created automatically the next time GEF starts.

The variable `GEF_TEMP_DIR` is defined in `gef.py` and can be changed if necessary.

## What is `install-uv.sh`?
This is the new installer that creates and uses a Python virtual environment (`venv`) with `uv`.

It installs the same packages as `install-no-uv.sh` (previously named simply `install.sh`).
The key difference is that Python packages are installed into the virtual environment.

By default, it installs into `$HOME/.gef/venv-gef`.
The installer creates a CPython environment matching GDB's Python major and minor version.
An existing environment must match too; otherwise, installation stops and asks you to recreate it.
This directory contains only the Python environment. External tools go in `$HOME/.gef/bin`, with Ruby gems in `$HOME/.gef/gems` (see below).

Usage:
```
# Recommended
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sudo sh

# For non-root user
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sh

# Install GEF in a different directory
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | env GEF_INSTALL_DIR="/path/to/gef" sh
```

`GEF_INSTALL_DIR` must be an absolute path.
It changes the location of `gef.py`, the virtual environment, external tools, and Ruby gems;
system packages, the `uv` executable, and `$HOME/.gdbinit` remain in their default locations.

When run as a non-root user, the installer uses `sudo` only for system packages.

## What is `install-no-uv.sh`?
This is the old installer that was used before the `uv`-based installation became available.

This installer is not currently recommended, but it still works.
On systems protected by PEP 668, it automatically passes `--break-system-packages` to pip.
Python packages are installed system-wide; external tools and Ruby gems use the same local directories as `install-uv.sh`.
The installer uses `/usr/bin/python3` and checks that its major and minor version matches GDB's Python.
If they differ, use `install-uv.sh` to create a matching environment.

Usage:
```
# Recommended
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-no-uv.sh -O- | sudo sh

# For non-root user
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-no-uv.sh -O- | sh

# Install GEF in a different directory
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-no-uv.sh -O- | env GEF_INSTALL_DIR="$HOME/gef" sh
```

## What is `install-minimal.sh`?
This is an installer for running GEF in restricted environments where required packages cannot be installed due to various limitations.

Most core features work, but commands that depend on extra Python packages or external tools will be unavailable.

Usage:
```
# Recommended
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-minimal.sh -O- | sudo sh

# For non-root user
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-minimal.sh -O- | sh

# Install GEF in a different directory
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-minimal.sh -O- | env GEF_INSTALL_DIR="$HOME/gef" sh
```

Notes:
- The process is straightforward: download `gef.py`, place it in the appropriate location, and add a line to `.gdbinit` to load it. You can also do the same thing manually.
- Because it does not install any Python packages, it does not create a `venv`.
- A standalone `python3` command is optional as long as GDB has Python support.

## What is `gef.venv.conf`?
Older installers generated this file to save Python search paths in `GEF_VENV_SYS_PATH`.
GEF no longer reads it, and the installers no longer generate it. You can delete an existing copy.
Restart GDB after upgrading from a version that loaded this file.

GEF first uses `venv-gef/bin/python` beside `gef.py`, or `python3` from `PATH` if that environment is absent.
It queries that Python once at startup and imports only its `site-packages` and `dist-packages` directories.
The Python major and minor version must match GDB's Python; otherwise, extra packages are skipped with a warning.
There is no need to activate the dedicated environment or regenerate search-path files after updating packages.
Manual installations can use an activated environment or `uv run`, including packages added with `--with`.
The dedicated environment takes priority when present. Old `skip-venv-check` files are also ignored.

To add a package to the default dedicated environment:
```
uv pip install --python "$HOME/.gef/venv-gef" gmpy2
```
Use the corresponding `venv-gef` path if you set `GEF_INSTALL_DIR`.

## Where are external tools installed?
Both full installers install `one_gadget` and `rp-lin` under `$GEF_INSTALL_DIR/bin` (by default, `$HOME/.gef/bin`) unless they are already available on `PATH`.
Ruby gems are installed under `$GEF_INSTALL_DIR/gems`.

The `bin/one_gadget` launcher sets `GEM_HOME` and `GEM_PATH` only for its own process.
GEF leaves GDB's Ruby environment and `PATH` unchanged.
To find a tool, GEF searches `PATH`, then `/usr/local/bin` if needed, then the `bin` directory beside `gef.py`.
No virtual environment activation or shell setup is needed.

Older installations kept these tools in `venv-gef` and used `GEF_VENV_BIN_PATH` and `GEF_VENV_GEM_HOME`.
Those settings are no longer read.
Upgrading `gef.py` alone does not move the old tools; use a fresh full installation to get the new layout, or provide the tools on `PATH`.


# About the Installation

## How many ways are there to install GEF?
There are three installers.

All three refuse to overwrite an existing `gef.py` or add a different GEF startup command alongside an existing one.
For a reinstall, remove or rename the old installation and remove its GEF startup line from `$HOME/.gdbinit` first.
For a code-only update, use `python3 /path/to/gef.py --upgrade`, then restart GDB.

- `uv`-based install
    - This is the installation method provided by `install-uv.sh`.
    - This uses `uv` to install Python packages into an isolated environment.
    - This is a full installation, so you can use almost all the features that GEF provides.
    - This is the currently recommended installer for GEF.
- Minimal install
    - This is the installation method provided by `install-minimal.sh`.
    - Simply download `gef.py` and place it in the appropriate location.
    - Because this method is very simple, it can also be performed manually.
- Normal install
    - This is the installation method provided by `install-no-uv.sh`.
    - This uses `python3-pip` to install Python packages system-wide.
    - This is a full installation, so you can use almost all the features that GEF provides.
    - This installer is not currently recommended, but it still works.
    - This method was used before the `uv`-based installation became available.

For an explanation of each installer, see [About GEF's Files or Directories](#about-gefs-files-or-directories).

## Why might GEF need to run as `root`?
Some GDB stubs require GEF to gather information and to read or write process memory through `/proc`, which typically needs root privileges.

Examples:
- Resolving the real PID during remote debugging (e.g., when connecting to `localhost`):
    - GEF may search across `/proc` to identify the target process and determine details about the remote network endpoint.
- Gathering attachment details for a process running in a container (e.g., namespaces, real file paths).
- Intel Pin / SDE: Reads memory via `/proc/<PID>/mem` for performance.
- qemu-user etc.: Applies patches at addresses that are not writable.
- qemu-system: Reads physical memory via `/proc/<PID>/mem` for performance.
    - If this is unavailable, GEF falls back to slower memory access through `gdb`.
- qemu-system (ARM32/ARM64): Reads and writes secure-world memory.

GEF itself and its installers can run as a normal user. The features above may
need elevated privileges, depending on process ownership and ptrace restrictions.

## How to change the location of GEF?
Set `GEF_INSTALL_DIR` to an absolute path when running any of the installers:

```
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | env GEF_INSTALL_DIR="$HOME/gef" sh
```

This controls the GEF files stored together under one directory. It does not
relocate system packages, the `uv` executable, or `$HOME/.gdbinit`.

## How can I run GEF as a non-`root` user?
Run an installer normally, without wrapping the whole command in `sudo`:

```
wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sh
```

The full installers use `sudo` for APT or pacman and other system-wide tools.
APT cannot install packages for only one user. If Debian does not have `sudo`,
install it as root first. `install-minimal.sh` does not need `sudo`.

## If I do not install external tools, which commands will no longer be available?
The following is a breakdown. It may not be comprehensive.

To use these commands fully, you need to manually install the necessary packages and tools.

|GEF command/feature|Required system package|Required python3 package|Required other tools|
|:---|:---|:---|:---|
|(`gef`)|`gdb` or `gdb-multiarch`|-|-|
|`got`|`binutils` (`objdump`, `readelf`)|-|-|
|`got --cppfilt`|`binutils` (`c++filt`)|-|-|
|`ksymaddr-remote --vmlinux-file`|`binutils` (`nm`)|-|-|
|`vmlinux-to-elf-apply`|-|`vmlinux-to-elf`|-|
|`vmlinux-to-elf-apply` (RISC-V)|`binutils` (`objcopy`)|-|-|
|`ktypes`|`bpftool` (Debian/Ubuntu), `bpf` (Arch)|-|-|
|`ktypes-load`|`bpftool`,`gcc` (Debian/Ubuntu), `bpf`,`gcc` (Arch), and the cross compiler for a non-x86 target (e.g., `gcc-aarch64-linux-gnu`)|-|-|
|`qemu-device-info`|`binutils` (`nm`)|-|-|
|`rp`|-|-|`rp++`|
|`rp --kernel`|`binutils` (`nm`), `grep`|`vmlinux-to-elf`|`rp++`|
|`binwalk-memory`|`binwalk`|-|-|
|`diffo colordiff`|`colordiff`|-|-|
|`diffo git-diff`|`git`|-|-|
|`tmux-setup`|`tmux`|-|-|
|`ps`|`procps`|-|-|
|`proc-info`|`procps`|-|-|
|`proc-dump`|`bsdextrautils` (`hexdump`, `column`)|-|-|
|`heap dump-image`|`imagemagick`|-|-|
|`vdump`|`imagemagick`|-|-|
|`sixel-memory`|`imagemagick`|-|-|
|`sixel-memory -b`|-|`pillow`, `pyzbar`|-|
|`ktask -S`|-|-|`ceccomp` or `seccomp-tools`|
|`seccomp`|-|-|`ceccomp` or `seccomp-tools`|
|`onegadget`|-|-|`one_gadget`|
|`angr`|-|`angr`|-|
|`asm-list`|-|`capstone`|-|
|`capstone-disassemble`|-|`capstone`|-|
|`dasm`|-|`capstone`|-|
|`i8086` mode|-|`capstone`|-|
|`unicorn-emulate`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`unicorn-emulate-script`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`future-calls`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`heap try-free`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`heap try-malloc`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`heap try-realloc`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`heap try-calloc`|-|`capstone`, `unicorn`, `setuptools`(python 3.12+)|-|
|`asm`|-|`keystone-engine`|-|
|`hash`(FSB hash) |-|`gmpy2`|-|
|`hash`(for faster) |-|`cffi`|-|
|`filetype-memory`|`file`|`magika`|-|
|`ropper`|-|`ropper`|-|
|`vmlinux-to-elf-apply`|-|`vmlinux-to-elf`|-|

Notes:
- To save installation time, the GEF installer does not install `binwalk` by default. This is because it has many package dependencies.
- The GEF installer no longer installs `bpftool` when run inside a Docker container because `bpftool` is intended to run on the host.
- The full installers prefer prebuilt `ceccomp` packages and never build it from source. Ubuntu 26.04 and Arch use their native package; APT systems without a native package and with glibc 2.38 or newer try Debian's binary package for the host architecture, skipping it if unavailable. On older systems, neither `ceccomp` nor `seccomp-tools` is installed.
- The GEF installer no longer installs `vmlinux-to-elf` because in many cases you can use `ks-apply` instead.
- `unicorn-emulate-script` runs the generated script by `venv-gef/bin/python` beside `gef.py`, or `python3` from `PATH`
  if that environment is absent. That Python also needs `capstone` and `unicorn`.

## Is there a lighter version with fewer features?
There is no such version. But you can adjust it yourself.

1. Split into classes using `dev/split/split.py`
2. Edit `dev/split/save/gef-splitted.py` and remove unnecessary commands and architectures
3. Recombine with `dev/split/de-split.py`
4. `dev/split/gef-reconstructed.py` is generated


# About the Host Environment

## Does GEF work properly on operating systems other than Ubuntu?
Yes, it generally works on most standard Linux distributions; however, not every command is validated on every distribution.

The installers support Ubuntu, Debian, and Arch Linux. They use `apt-get` on Debian-based systems and `pacman` on Arch Linux.
On Arch Linux, they run a full `pacman -Syu` upgrade because partial upgrades are not supported.

It also seems to be working fine on WSL2 (Ubuntu) so far.
However, I have not confirmed that all commands work correctly.

## Will this GEF work as a plugin for `hugsy/gef`?
No, it does not work as a plugin. It replaces `hugsy/gef`.

Compatibility with `hugsy/gef` has already been lost, as well as with `hugsy/gef-extras`.
It should be considered an entirely separate product.

Similarly, this GEF cannot be used at the same time as `peda` or `pwndbg`.
Make sure you only load one of them.

## GDB will not load GEF.
Make sure GDB is run by the same user who installed GEF.
The installer writes to that user's `$HOME/.gdbinit` and installs GEF under `$HOME/.gef` by default.

## GDB still does not load GEF, even as the `root` user.
It is likely that your GDB does not support integration with `python3`.

This can happen if you are not using the GDB provided by your distribution's package manager. For example:
- You built it yourself from source code
- You are using a version that someone else prepared for a specific architecture

Consider rebuilding GDB from the latest tarball or from the Git repository.

## How to build GDB?
- From a source tarball:
    - Download a GDB source tarball from https://ftp.gnu.org/gnu/gdb/ (the example below uses 18.1).
    ```
    tar xf gdb-18.1.tar.xz && cd gdb-18.1
    ./configure --enable-targets=all --with-python=/usr/bin/python3
    make && make install
    ```
- From Git:
    ```
    apt install -y libdebuginfod-dev libreadline-dev
    git clone --depth 1 https://gnu.googlesource.com/binutils-gdb && cd binutils-gdb
    ./configure --disable-{binutils,ld,gold,gas,sim,gprof,gprofng} --enable-targets=all \
    --with-python=/usr/bin/python3 --with-debuginfod --with-system-{zlib,readline} \
    --disable-{dependency-tracking,gdbtk,unit-tests} --without-{tcl,tk,x,guile,babeltrace,intel-pt,xx-hash}
    make && make install
    ```

## When debugging with GDB, how can I display the source code of preinstalled libraries and commands?
For Ubuntu 22.10 and later, it is recommended to use `debuginfod`.

- Enable `debuginfod` (Ubuntu 22.10 and later)
    ```
    export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com"
    echo "set debuginfod enabled on" >> ~/.gdbinit
    ```

- If you are unable to use `debuginfod`, please set up the symbols manually.
    ```
    # Not necessary if debuginfod is enabled
    apt install libc6-dbg
    echo "set debug-file-directory /usr/lib/debug" >> ~/.gdbinit
    ```

However, `debuginfod` often does not provide `glibc` source files.
Fetch and place the `glibc` sources locally as shown below.

- Get the `glibc` source
    ```
    # Ubuntu 24.04 or later
    sed -i -e 's/^Types: deb$/Types: deb deb-src/g' /etc/apt/sources.list.d/ubuntu.sources

    # Ubuntu 23.10 or before
    sed -i -e 's/^# deb-src/deb-src/g' /etc/apt/sources.list

    # common
    cd /usr/lib/debug && apt update && apt source libc6
    echo "directory $(ls -d /usr/lib/debug/glibc-2.??)" >> ~/.gdbinit
    # You need to adjust the version for your environment.
    ```


# About the Guest (Debugged) Environment

## What Linux kernel versions does GEF support as guests in qemu-system?
Most commands have been validated on kernels from 3.x up to 7.0.x. Newer kernels may work but are not fully validated.

However, I have not verified every kernel version.
For example, certain symbols in some versions may not be supported by heuristic symbol detection.
Also, the structure may differ depending on the build configuration and the compiler used to build the kernel.
Therefore, there may be environments where GEF does not work.
If you encounter any issues, please report them on the issue page.

## Is there a way to get a prebuilt kernel for each version?
I use [https://kernel.ubuntu.com/](https://kernel.ubuntu.com/mainline).

Download the desired `linux-image-unsigned-*_amd64.deb` and extract `/boot/vmlinuz-*` from it (e.g., with `dpkg-deb -x`).
No filesystem image is provided. Please use one created with `buildroot` or one provided in past CTF challenges.

Download the `linux-modules-*_amd64.deb` package for `System.map` and `config`.

Another option is [COPR of Fedora](https://download.copr.fedorainfracloud.org/results/%40kernel-vanilla/fedora/fedora-rawhide-x86_64/).

## Will each GEF command be more accurate if I have `vmlinux` with debug symbols?
Let's consider debug information and debug symbols separately.

- Debug information
    - Partially yes, partially no.
        - Some commands (e.g.; `slub-dump`, `buddy-dump`, `ktask`, `kmod`, etc.) use type information, if available, to speed up offset calculation.
        - However, there are still not many commands that implement this kind of optimization.
- Debug symbols
    - Yes.
        - If the `vmlinux` is the main symbol file (e.g., `gdb vmlinux` or `file vmlinux`):
            - The `ksymaddr-remote` command will automatically use offsets read from the `vmlinux` file (with rebasing).
        - If the symbols are not loaded yet:
            - Load the `vmlinux` symbols using `kload <vmlinux>`, which resolves the KASLR offset (`add-symbol-file -o`).
            - `ksymaddr-remote` still reads `kallsyms` in memory, since it uses only the main symbol file.
    - Note:
        - GEF internally uses the addresses resolved with `ksymaddr-remote`, and these results are cached.
        - If `vmlinux` is the main symbol file, the results of `ksymaddr-remote` can be replaced with accurate values (with rebasing) and cached.

## Does GEF support i386 16-bit mode (real mode)?
Yes, GEF supports real mode experimentally.

Use `qemu-system-i386`, and do NOT use `qemu-system-x86_64`.
Explicitly specify the i8086 architecture before connecting: `gdb -ex 'set architecture i8086' -ex 'target remote localhost:1234'`.

GEF automatically handles transitions between 16-bit real mode and 32-bit protected mode, but expect limitations compared to 32/64-bit workflows.

## Does GEF support ARM Cortex-M?
Yes, GEF supports ARM Cortex-M.

You can debug microcontrollers, but the memory map cannot be enumerated via GDB; consult vendor documentation or SVD files for layout details.

## Is it possible to debug userland with GEF when using qemu-system?
Partially, yes.

This can be useful for tracing execution before and after a system call.
For extended userland debugging, many commands are restricted.
Consider setting up `gdbserver` in the guest and connecting from the outside.

Note:
- If KPTI is enabled, many kernel-related commands cannot be used in userland. This is because most memory access to kernel space is unavailable if KPTI is enabled.

## How do I break in userland when using qemu-system?
Use a hardware breakpoint.

When execution is stopped in the kernel, first ensure you are in the intended process context. If so, you can set a `break *ADDRESS` as usual.
If execution stopped in the kernel context of a different user process than you expected, or in a kernel thread like `swapper/0`, the virtual address of the process you want is not mapped.
For this reason, software breakpoints that embed `0xcc` in virtual memory cannot be used in some situations.
Hardware breakpoints avoid this mapping problem when the target supports them.

## Does GEF support debugging the Android kernel?
Yes, it is supported, but not fully.

When I tried using `Android Studio`, most commands seemed to work.
- I used `Android Studio` on Windows and connected from Linux.
- Refer to [docs/SUPPORTED-MODE.md](SUPPORTED-MODE.md) for the commands I used.

However, the QEMU in `Android Studio` is based on an older version, 2.12.0, and seems to have compatibility issues with recent GDB versions (16.x and later).
Specifically, repeated memory reads may cause QEMU's GDB stub to return incorrect results.
This is especially noticeable for commands that perform repeated memory access, such as `ktask` and `kchecksec`.

## Does GEF support debugging Android userland binaries?
Yes, it is supported, but not fully.

When I tried using `Android Studio`, most commands seemed to work.
- I used `Android Studio` on Windows and connected from Linux.
- Refer to [docs/SUPPORTED-MODE.md](SUPPORTED-MODE.md) for the commands I used.

However, Android does not use glibc (it uses the Bionic C library).
Therefore, be aware that all `glibc`-specific commands, such as the `heap` command, cannot be used.

## Does GEF support TEE OSs other than OP-TEE?
No, GEF does not support them.


# About GEF Settings

## I prefer the AT&T syntax.
You can set the AT&T syntax for each session using the `set disassembly-flavor att` command.

Alternatively, since the `set disassembly-flavor intel` command is executed in the main function of GEF, you may want to comment it out.
However, as GEF is not optimized for AT&T syntax parsing, some commands may not function correctly.
If you find a case where it does not work, please report it on the issue page.

## I don't like the color scheme.
Customize it using the `theme` command, then run `gef save`.
This will save the configuration to `~/.gef.rc`.

Another option is to disable colors. Try `gef config gef.disable_color True`.

## I don't want to add `-n` to every command to disable pager.
To permanently disable the pager, use the command `gef config gef.always_no_pager True` followed by `gef save`.


# About Commands

## Which command should I start with when debugging the kernel?
Try `pagewalk`, `ks-apply`, and `kchecksec`.
After that, try `slub-dump`, `ktask` and `ksysctl` as well.

Other commands are less important, so check them with `gef help` if necessary.

## Is it possible for GEF to re-display the results of a command (for using the `less` pager)?
In general, no.

If you need to keep output while the `less` pager is active, use `|$cat > /tmp/foo.txt`.

Alternatively, set `gef config gef.keep_pager_result True` and then `gef save`.
From the next time onwards, temporary files will no longer be deleted.

## Is it possible for GEF to pass the result of a command to a shell command?
Yes, you can use the built-in `pipe` command.

For example, `pipe elf-info -n | grep .data` or `|pdisas | grep call`.

## `ktask` (or other kernel-related commands) does not work.
The kernel you are debugging may have been built with `CONFIG_RANDSTRUCT=y`.

In this case, except for a few commands, most will not work correctly.
Currently, at least the following commands do not work:
- `ktask`
- `kmod`
- `kbdev`
- `kcdev`
- `kops`
- `kpipe`
- `ksysctl`
- `kmalloc-tracer`
- `kmalloc-allocated-by`
- `kfiles`
- `kregs`
- `ksighands`
- `kpcidev`
- `knamespaces`
- `kipcs`
- `kfilesystems`

If it does not work properly even though `CONFIG_RANDSTRUCT=n`, GEF may be failing to parse due to a change in `struct task_struct` or similar.
If you think there is a problem with GEF, please report it on the issues page.

## The `vmlinux-to-elf-apply` command causes an error when creating an ELF file.
Please update `vmlinux-to-elf` to the latest version.

If the problem persists, try using the `ks-apply` command.
The logic is slightly different, so it might work.
If it still does not work, please report it on the issue page.

## If I have a `vmlinux` with debuginfo, how can I use `ks-apply`?
The `ks-apply` command is unnecessary. Run `kload <vmlinux_path>`.

Below is a summary of each.
|Component|How GDB uses it|How GEF uses it|Recommended command|
|:---|:---|:---|:---|
|`vmlinux` debuginfo|- Loaded via `add-symbol-file`<br>- Or `kload` (resolves the KASLR offset)<br>- Essential for source-level debugging|- Used by some commands if available<br>- Can be viewed with `dt`|`kload <vmlinux>`|
|`vmlinux` symbols|- Loaded via `add-symbol-file`<br>- Or `kload` (resolves the KASLR offset)<br>- Provides kernel symbol resolution|- Used by `ks` if it is the main symbol file (e.g., `gdb vmlinux`)<br>- Addresses will be automatically rebased|`kload <vmlinux>`|
|Memory-resident `debuginfo`<br>(if `CONFIG_DEBUG_INFO_BTF=y`)|- Not available by default<br>- Accessible via `kt-load`|- Used by some commands if available after `kt-load`<br>- Can be viewed with `dt`|`kt-load`|
|Memory-resident `kallsyms`<br>(if `CONFIG_KALLSYMS=y`)|- Not available by default<br>- Accessible via `ks-apply`|- Accessible after `ks`<br>- Used by various GEF commands internally|`ks-apply`|

- `ks`: the alias for `ksymaddr-remote`
- `ks-apply`: the alias for `ksymaddr-remote-apply`
- `kt-load`: the alias for `ktypes-load`

## The kernel-related commands are unstable; sometimes they work fine, sometimes they don't. / The output of `ksymaddr-remote` seems odd.
This may be due to GEF's caching mechanism.

GEF resolves kernel symbols using the `ksymaddr-remote` command.
This command caches the offsets (needed for parsing) under the `/tmp/gef` directory.
At that time, it uses the kernel version string (its hash) as the cache key.

GEF checks cached offsets against the running kernel and rescans when they do not match.
The same cache can be shared in a situation like the following:
- You have built and debugged multiple kernels with slightly different build configs (same kernel version)

If symbol resolution still looks wrong, force a fresh scan before continuing.

To resolve this, after attaching with GDB, execute either of the following:
- `gef reset-cache --hard` (clears the cache)
- `ks -rv` (resolves symbols ignoring the cache)
    - Once symbols are resolved, it remains in effect for the duration of that GDB (GEF) debug session.

## The `got` command does not display PLT addresses.
This problem is probably caused by an outdated version of `binutils`.

The `got` command uses `objdump` internally to obtain the PLT addresses.
However, with certain combinations of `binutils` and `glibc` versions, `objdump` does not display the PLT addresses.

The currently known combinations are as follows:
- `binutils 2.38` (Ubuntu 22.04 default) + `glibc 2.37 or later`

This problem occurs when you try to use a newer `glibc` in an Ubuntu 22.04 environment using `patchelf` etc.
The workaround is to build and install a newer version of `binutils` from source code.

## Can I switch to a mode that references physical memory?
Yes, when using qemu-system. Switch with `pi enable_phys()` and revert with `pi disable_phys()`.
GEF uses this internally; if a command is interrupted mid-execution, you may need to revert manually.

## The `magic` command produces few valid results.
This is because libc symbols are not loaded.

Unlike kernel symbols, userland symbols do not undergo heuristic detection (with some special exceptions).
Therefore, missing symbols may not be detected by the `magic` command.

If you are referring to system-wide `glibc`, you can resolve this with the following steps:
1. Install the symbols with `apt install libc6-dbg`.
2. Add `set debug-file-directory /usr/lib/debug` to `~/.gdbinit`.

## The command to get the source (e.g., `ptr-mangle --source`) does not work.
Do not use `~` in paths that point to the `gef.py` directory in `.gdbinit`.

Python's `inspect` may not expand tildes reliably; use absolute paths instead.
I encountered this behavior in Python 3.9.2 on Debian 11.


# About the Internal Mechanism

## How does GEF implement kernel analysis-related commands without symbols?
Internally, this process consists of several steps:
1. Enumerate memory map information from the page table structure.
2. Detect the `.rodata` area of the kernel from the memory map information.
3. Scan `.rodata` to identify the kernel version.
4. Parse the structure of `kallsyms` in `.rodata` and obtain all "symbol and address" pairs.
5. If global variable symbols are available at this point, use them (= `CONFIG_KALLSYMS_ALL=y`).
    - If not, GEF disassembles the function that uses the specified global variable.
    - By parsing the result, GEF obtains the address of the required global variable.
    - This is implemented in `KernelAddressHeuristicFinder` and `KernelAddressHeuristicFinderUtil` classes.
6. Detect the offset of the structure member, if necessary.
    - To identify it heuristically, GEF uses facts such as whether a value in memory is an address or whether a structure in memory has a specific layout.
    - At this time, GEF takes into account the presence or absence of members and changes in their order due to differences in kernel versions.
7. Parse and display the value in memory using all the information detected so far.

As you can see, this does not work well if structure members are arranged randomly (`CONFIG_RANDSTRUCT=y`).
Also, depending on the assembly output by the compiler, it may not be possible to parse correctly.

## How does GEF achieve the conversion from `page` to `virt` (or `phys`)?
GEF achieves this by using the parsed results of allocator structures.

If you are interested in this question, you probably know how difficult this conversion formula is.
As you can see, this conversion (`page <-> virt`) is very difficult.

This is because several values are needed to convert `page` to `virt` (or vice versa), two of which are hard to obtain without symbols and type information:
- `vmemmap`
- `sizeof(struct page)`

GEF calculates these values backwards from valid `page` and `virt` pairs.

These pairs can be found while parsing the active allocator's structures.
GEF calls `slub-dump`, `slub-tiny-dump`, `slab-dump`, or `slob-dump` internally, depending on the allocator, and uses the result to infer the values needed for the conversion.

This is why the first `page2virt` call may take time: it parses page tables, identifies function symbols, and inspects allocator data when needed.

Note:
- The SLUB and SLUB-TINY dump commands also use the `page` to `virt` conversion function. Internal queries use `--skip-page2virt` to avoid a circular reference.


# About the Python Interface

## Can I access each GEF command or alias instance from `python-interactive`?
Yes, you can access them via `GCI` or `GAI`.

For example, `pi GCI["vmmap"]` or `pi GAI["us"]`.
- `GCI` stands for Gef Command Instances.
- `GAI` stands for Gef Alias Instances.

## The class name `KernelAddressHeuristicFinder` is too long.
You can access it using `KF`.

For example, use `pi KF.get_slab_caches()` instead of `pi KernelAddressHeuristicFinder.get_slab_caches()`.

## Can I revert the output of `python-interactive` back to decimal from hex?
Yes, you can do so by executing `pi hexoff()`.

## How can I get the instruction object?
You can get the instruction object with `pi get_insn(addr=None)`.

There are also similar functions. Here is the list:
- `get_insn(addr=None)`
- `get_insn_next(addr=None)`
- `get_insn_prev(addr=None)`

## Are there any other globally accessible functions that are useful?
- Memory access
    - `write_memory(addr, data)`, `read_memory(addr, length, safe=False)`
    - `read_int_from_memory(addr, safe=False, signed=False)` # Uses the target pointer size
        - `read_int8_from_memory(addr, safe=False, signed=False)`
        - `read_int16_from_memory(addr, safe=False, signed=False)`
        - `read_int32_from_memory(addr, safe=False, signed=False)`
        - `read_int64_from_memory(addr, safe=False, signed=False)`
    - `read_cstring_from_memory(addr, max_length=None, safe=False)`
    - `read_physmem(paddr, size, already_physmode=False)`, `write_physmem(paddr, data, already_physmode=False)`
    - `is_valid_addr(addr)`
    - `is_single_link_list(addr)`, `is_double_link_list(addr, min_len=0)`
    - `is_ascii_string(addr)`
- Register access
    - `get_register(regname, use_mbed_exec=False, use_monitor=False)`
- Calculating a minor hash function (100+ variants)
    - `Hash.SHA0`, `Hash.Whirlpool`, etc.
- Value manipulation
    - `String.str2bytes(x)`, `String.bytes2str(x)`
    - `slicer(data, n)`, `slice_unpack(data, n)`
    - `p8`, `p16`, `p32`, `p64`
    - `u8`, `u16`, `u32`, `u64`, `u128`
    - `byteswap(x, byte_size=None)`, `xor(a, b=None)`,
    - `ror(val, bits, arch_bits=64)`, `rol(val, bits, arch_bits=64)`,
    - `align(value, align)`, `align_to_ptrsize(addr)`, `align_to_pagesize(addr)`,
- Other
    - `get_pagesize()`, `get_pagesize_mask_low()`, `get_pagesize_mask_high()`
    - `Syscall.get_syscall_table(arch=None, mode=None, current_insn=False)`

If you want the complete list, run `gef pyobj-list`.

## I want to add a command. How do I get started?
Copy and paste the `TemplateCommand` class and edit it as you like.

Here are some notes:
- Class name
    - Rename the newly added command class to any name you like.
    - Make sure it ends with `...Command`.
- Inheritance
    - Make sure you inherit from the `GenericCommand` class.
    - This is required for the command to be registered.
- Important attributes
    - `_cmdline_`: used to invoke the command.
    - `_aliases_`: used to create command aliases.
    - `_category_`, `_syntax_`, `_example_` and `_note_`: used by `gef help`.
    - `_repeat_`: enables command repetition.
- `__init__()`
    - This method is executed only once, when GEF starts.
    - There is usually no need to override this method.
    - Delete it if you do not need to do anything special.
- `do_invoke()`
    - It is important to override this method.
    - When a command is executed, it starts from this method.
- Command arguments
    - They should be handled with the `argparse` module.
    - They are managed by the `parse_args` decorator of the `do_invoke()` method.
- Command execution conditions
    - Add decorators to the `do_invoke()` method as needed.
    - You can check the list of available decorators with `gef pyobj-list`.
- Other
    - Use the `gef_print()` function instead of the `print()` function whenever possible.
    - The function named `complete()` is reserved.

## `pi current_arch` is always `None`.
Use `pi get_current_arch()`.

## Is there an easy way to get an overview of the code?
Try splitting it by class with `dev/split/split.py`.

`dev/split/save/gef-splitted.py` is broken and doesn't work as a python script, but it is very useful for getting an overview of the code.


# About the Development Schedule

## Are there any plans to support kernels for other architectures?
There are no plans.

## Are there any plans to support more architectures with qemu-user?
Yes. However, it is becoming difficult to find new targets to support.

This is because three things are required:
1. Toolchain
    - `linux-headers`, `binutils`, `gcc`, `glibc` (or `uClibc`) are needed.
    - A prebuilt tarball is preferred.
2. Qemu-user
    - It needs an implementation of GDB stub.
3. GDB
    - It needs `python3` support.


# About Reporting, etc.

## After upgrading GEF, it stopped working.
The configuration file format may have changed. Try renaming `~/.gef.rc` (for the `root` user this is `/root/.gef.rc`).

## I found a bug.
Please feel free to report it on the issue page. I will respond as soon as possible.

## Can you please add this feature? / I don't like a certain feature, so please fix it.
I will consider it, so please report it on the issue page.

However, this is a personal project, so I have the final decision. I appreciate your understanding.

## What information should I provide when reporting an issue?
Please provide a screenshot or a copy of the terminal output when the issue occurred.

- Additionally, include the results of the `gef version` and `gef status` commands.
- If the issue is related to kernel debugging, please also provide your environment files (such as `run.sh`, `bzImage`, etc.) or information on where they can be obtained.

## Is it okay to fork and modify?
Yes, please follow the license terms and preserve copyright and attribution notices.


# About Orynth

## Is this project listed on Orynth?
Yes. This project is listed on Orynth for discovery: https://www.orynth.dev/projects/bata24-gef-8901

## What is `B24G`?
`B24G` is the market token symbol shown on the Orynth project page.
- Using this project does NOT require token.
- This is just fan token and no utility.
- Orynth markets are optional and do not represent equity/ownership/rights.

## Official token address
- Symbol: B24G
- Address: cox9QpSKymFq1oQc8Pm1KZpAcK82RMQNvu846WSYory
