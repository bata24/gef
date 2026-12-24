![](images/logo.png)

![](images/context.png)

# Table of Contents
- [What Is This?](#what-is-this)
- [Setup](#setup)
    - [Supported Environment](#supported-environment)
    - [Install](#install)
    - [Upgrade](#upgrade)
    - [Uninstall](#uninstall)
    - [Dependencies](#dependencies)
    - [Supported Modes](#supported-modes)
- [Added / Improved Features](#added--improved-features)
    - [Qemu-system/KGDB Cooperation](#qemu-systemkgdb-cooperation)
    - [Heap Dump Features](#heap-dump-features)
    - [Qemu-user Cooperation](#qemu-user-cooperation)
    - [Debugging Support](#debugging-support)
    - [Process Information](#process-information)
    - [Memory](#memory)
    - [Register](#register)
    - [Misc](#misc)
    - [GEF Maintenance](#gef-maintenance)
    - [Other](#other)
- [FAQ](#faq)
- [Links](#links)

# What Is This?
This is a fork of [GEF](https://github.com/hugsy/gef) that includes three major improvements:
1. Adds [heuristic commands for kernel debugging](#qemu-systemkgdb-cooperation) __without requiring a symbolized `vmlinux`__ (for `qemu-system`, supports Linux kernel 3.x-7.x).
2. Expands support to [many architectures](docs/QEMU-USER-SUPPORTED-ARCH.md) (for `qemu-user`).
3. Provides [heap dump commands](#heap-dump-features) for multiple memory allocators.

Numerous other commands have been added and enhanced. Enjoy!

# Setup

## Supported Environment
- Recommended: Ubuntu 24.04-26.04, Debian stable, and Arch Linux.
- May work, but not recommended: Ubuntu 20.04-23.10.

## Install
__The installer has been refactored. I recommend re-installing.__ (2026-10-17)

- Run the following command:
    ```bash
    # For various reasons, I recommend installing it as the root user
    wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sudo sh

    # For non-root user
    wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sh

    # Install GEF in a different directory
    wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | sudo env GEF_INSTALL_DIR="/path/to/gef" sh
    wget -q https://raw.githubusercontent.com/bata24/gef/dev/install-uv.sh -O- | env GEF_INSTALL_DIR="/path/to/gef" sh
    ```
    - Notes
        - By default, `gef.py` is installed to `$HOME/.gef/gef.py`.
        - The required Python packages are installed to `$HOME/.gef/venv-gef`.
        - GEF's installation directory is registered in `$HOME/.gdbinit`.
        - For more installation options and non-`root` user's limitations, see [docs/FAQ.md](docs/FAQ.md).

- Or, quick trial (no installation):
    ```bash
    wget https://raw.githubusercontent.com/bata24/gef/dev/gef.py
    echo "source $(pwd)/gef.py" >> ~/.gdbinit
    ```
    - Notes
        - Most features work fine even without external tools.
        - Extra Python packages are optional; commands requiring them remain unavailable until installed.

## Upgrade
```bash
python3 "$HOME/.gef/gef.py" --upgrade
```

- Note
    - If you get errors after upgrading, it may be due to old config. Try renaming `$HOME/.gef.rc`.
    - Restart GDB after upgrading. Old `gef.venv.conf` and `skip-venv-check` files are no longer used.
    - If GDB's Python major or minor version changes, recreate `venv-gef` with a matching Python and reinstall its packages.

## Uninstall
```bash
rm -rf "$HOME/.gef"
rm -f "$HOME/.gef.rc"
rm -rf /tmp/gef
sed -i -e '/from gef import/d' "$HOME/.gdbinit"
```

If you used `GEF_INSTALL_DIR`, remove that directory instead of `$HOME/.gef`.

## Dependencies
Please refer to [install-uv.sh](install-uv.sh) for installation requirements.

## Supported Modes
- Standard debugging
- Attaching to a running process
- Attaching to a process in an isolated namespace (e.g., attaching from outside a **Docker** container)
- Connecting to **Gdbserver**
- Connecting to the GDB stub of **Qemu-system**
- Connecting to the GDB stub of **Qemu-user**
- Connecting to the GDB stub of **Intel Pin**
- Connecting to the GDB stub of **Intel SDE**
- Connecting to the GDB stub of **Qiling framework**
- Connecting to the GDB stub of **KGDB** (requires GDB version 12 or later)
- Connecting to the GDB stub of **VMWare**
- Connecting to the GDB stub of **Wine**
- Debugging with **Record and replay** (`rr replay`)

For a comprehensive list and additional details, see [docs/SUPPORTED-MODE.md](docs/SUPPORTED-MODE.md).

# Added / Improved Features

For the usage and options of each command, see [docs/COMMANDS.md](docs/COMMANDS.md).

## Qemu-system/KGDB Cooperation

### Memory Map

<details>
<summary><code>pagewalk</code>, <code>kvmmap</code></summary>

- `pagewalk`: dumps page tables.
    - x64 (Supported: 4-Level/5-Level Paging)
        - The page tables of a nested guest of KVM are also supported (`--eptp` or `--ncr3` with the root of `kkvm`).
        - ![](images/pagewalk-x64.png)
    - x86 (Supported: PAE/Non-PAE)
        - ![](images/pagewalk-x86.png)
    - ARM64 (Supported: Cortex-A only, EL0-EL3, Stage1-2)
        - ARM v8.7 base. 32bit mode is NOT supported.
        - ![](images/pagewalk-arm64.png)
        - Here is a sample of each level pagewalk from HITCON CTF 2018 `super_hexagon`.
        - ![](images/pagewalk-arm64-el123.png)
        - Secure memory scanning is also supported, but you have to break in the secure world.
        - ![](images/pagewalk-arm64-secure.png)
        - Pseudo memory map without detailed flags and permissions can be output even in the normal world (when OP-TEE).
        - ![](images/pagewalk-arm64-secure-pseudo.png)
    - ARM (Supported: Cortex-A only, LPAE/Non-LPAE, PL0/PL1/PL2)
        - ARM v7 base.
        - ![](images/pagewalk-arm.png)
        - Secure memory scanning is also supported, and you don't have to break in the secure world (unlike ARM64).
        - ![](images/pagewalk-arm-secure.png)
    - RISCV64 / RISCV32
        - Two-stage translation (VS-stage and G-stage) is also supported.
    - MIPS32 / MIPS64 (Supported: Linux only, 2-Level to 4-Level, 4KB/16KB/64KB page)
        - 64-bit PTE on MIPS32 (XPA, etc.), EVA, microMIPS, and a 32-bit kernel on `qemu-system-mips64` are NOT supported.
    - PPC32 / PPC64 (Supported: POWER Radix/Hash, 970, 603, G3/G4, e500, 44x, 4KB/64KB page)
        - POWER Hash, e500 and 44x are Linux only. 603 and G3/G4 also show the page tables of Linux,
          and otherwise only the pages in the hash table.
        - Two-stage translation of the guest of KVM-HV (Radix) is also supported.
    - S390X (Supported: 2-Level to 5-Level, 4KB/1MB/2GB page)
        - The kernel and user address spaces overlap, so both are shown.
    - LOONGARCH64 (Supported: 2-Level to 5-Level, 4KB/16KB/64KB page, DMW)
    - SPARC32 (Supported: SRMMU, 4KB/256KB/16MB page)
- `kvmmap`: prints kernel memory map.
    - ![](images/kvmmap.png)

</details>

### Register

<details>
<summary><code>qreg</code>, <code>msr</code>, <code>cet</code>, <code>vbar</code>, <code>gdtinfo</code>, <code>idtinfo</code>, <code>read-system-register-for-qemu-arm</code>, <code>read-system-register-for-kgdb</code>, <code>switch-el</code></summary>

- `qreg`: displays the register values from qemu-monitor (allows getting values like `$cs` even under qemu 2.x).
    - It is a shortcut for `monitor info registers`.
    - It also prints the details of each bit of the system register when x64/x86.
    - ![](images/qreg.png)
- `msr`: reads/writes MSR (Model Specific Registers) value by embedding/executing dynamic assembly.
    - Supported on x64 and x86.
    - ![](images/msr.png)
- `cet`: displays Intel CET settings.
- `vbar`: displays ARM/ARM64 vector table.
    - ![](images/vbar.png)
- `gdtinfo`: pretty prints GDT entries. If userland, show sample entries (the real ones under Qiling framework), or the LDT by `modify_ldt` with `--only-ldt`.
    - ![](images/gdtinfo.png)
- `idtinfo`: pretty prints IDT entries. If userland, show sample entries.
    - ![](images/idtinfo.png)
- `read-system-register-for-qemu-arm`: reads system register for old `qemu-system-arm`.
- `read-system-register-for-kgdb`: reads system register for kgdb (x86/x64/ARM32/ARM64/RISC-V only).
- `switch-el`: switches EL (Exception Level).
    - Supported on ARM64.

</details>

### Linux Basic

<details>
<summary><code>kbase</code>, <code>kversion</code>, <code>kcmdline</code>, <code>kcurrent</code>, <code>kchecksec</code>, <code>kmagic</code>, <code>kpercpu</code>, <code>ks-selftest</code></summary>

- `kbase`: displays the kernel base address.
- `kversion`: displays or overrides the kernel version.
- `kcmdline`: displays the kernel cmdline used at boot time.
- `kcurrent`: displays current task address.
    - ![](images/kbase-kversion-kcmdline-kcurrent.png)
- `kchecksec`: checks kernel security.
    - ![](images/kchecksec.png)
- `kmagic`: displays useful addresses in the kernel.
    - ![](images/kmagic.png)
- `kpercpu`: resolves the per-cpu variables and the per-cpu areas.
    - ![](images/kpercpu.png)
- `ks-selftest`: compares the results of kernel-address heuristic finders with kallsyms.

</details>

### Virt/Phys/Page

<details>
<summary><code>v2p</code>, <code>p2v</code>, <code>xp</code>, <code>page</code>, <code>slab-virtual</code>, <code>pageinfo</code>, <code>highmem-dump</code></summary>

- `v2p`/`p2v`: displays the transformation between virtual addresses and physical addresses.
    - ![](images/v2p-p2v.png)
- `xp`: is a shortcut for physical memory dump.
    - ![](images/xp.png)
- `page`: displays the transformation between a `struct page` and its virtual/physical address.
    - ![](images/page.png)
    - There are shortcuts: `virt2page`, `page2virt`, `phys2page` and `page2phys`.
- `slab-virtual`: displays the transformation between slab-meta and its slab-data/`struct page` address (for `CONFIG_SLAB_VIRTUAL=y`).
    - ![](images/slab-virtual.png)
- `pageinfo`: dumps `struct page->{flags,page_type}`.
    - ![](images/pageinfo.png)
- `highmem-dump`: dumps `HighMem` mappings.
    - ![](images/highmem-dump.png)

</details>

### Linux Symbol/Type

<details>
<summary><code>ksymaddr-remote</code>, <code>ksymaddr-remote-apply</code>, <code>vmlinux-to-elf-apply</code>, <code>ktypes</code>, <code>ktypes-load</code>, <code>kload</code>, <code>kmod-load</code></summary>

- `ksymaddr-remote`: displays kallsyms information from scanning kernel memory.
    - Supported kernel versions: 3.x to 7.x.
    - ![](images/ksymaddr-remote.png)
- `ksymaddr-remote-apply`/`vmlinux-to-elf-apply`: applies kallsyms information obtained by `ksymaddr-remote` or `vmlinux-to-elf` to gdb.
    - ![](images/ksymaddr-remote-apply.png)
    - ![](images/vmlinux-to-elf-apply.png)
    - Once you get a symbolized pseudo ELF file, you can reuse and apply it automatically even after rebooting qemu-system.
    - `vmlinux-to-elf-apply` and `ksymaddr-remote-apply` provide almost the same functionality.
        - `vmlinux-to-elf-apply`: Requires installation of external tools. Create `vmlinux` with symbols.
        - `ksymaddr-remote-apply`: Requires no external tools. Create a blank ELF with embedded symbols only.
- `ktypes`: displays kernel type information from scanning kernel memory.
    - ![](images/ktypes.png)
- `ktypes-load`: loads kernel type information from scanning kernel memory.
    - ![](images/ktypes-load.png)
- `kload`: loads `vmlinux` without a load address.
    - It is useful if you have a `vmlinux` with `debuginfo` at hand.
- `kmod-load`: loads the symbols of a kernel module file at the addresses of the loaded module.
    - It is useful if you have a kernel module with `debuginfo` at hand.

</details>

### Linux Task

<details>
<summary><code>ktask</code>, <code>ksched</code>, <code>kcred</code>, <code>kmem-task</code>, <code>kbt</code></summary>

- `ktask`: displays each task's address.
    - ![](images/ktask.png)
    - It also displays the memory map of the userland process.
    - ![](images/ktask-maps.png)
    - It also displays the register values saved on the kstack of the userland process.
    - ![](images/ktask-regs.png)
    - It also displays the file descriptors of the userland process.
    - ![](images/ktask-fd.png)
    - It also displays the signal handlers of the userland process.
    - ![](images/ktask-sighands.png)
    - It also displays the namespaces of the userland process.
    - ![](images/ktask-namespaces.png)
    - It also displays the seccomp-filter.
    - ![](images/ktask-seccomp.png)
- `ksched`: dumps the scheduler state of each task (cpu, state, class, priority, policy).
    - ![](images/ksched.png)
- `kcred`: dumps the credentials of each task.
    - ![](images/kcred.png)
- `kmem-task`: dumps the userland memory of the specified process through its own page table, like `x` or `telescope`.
    - ![](images/kmem-task.png)
- `kbt`: scans inactive tasks' kernel stacks from the saved stack pointer for text addresses.
    - ![](images/kbt.png)

</details>

### Linux Advanced

<details>
<summary><code>kconfig</code>, <code>ksyscalls</code>, <code>ksysctl</code>, <code>kmod</code>, <code>kops</code>, <code>kcdev</code>, <code>kbdev</code>, <code>kfilesystems</code>, <code>kmount</code>, <code>kclock-source</code>, <code>kdmesg</code>, <code>kpipe</code>, <code>kpagecache</code>, <code>kbpf</code>, <code>ktimer</code>, <code>kpcidev</code>, <code>kipcs</code>, <code>kdevio</code>, <code>kdmabuf</code>, <code>kirq</code>, <code>knetdev</code>, <code>kworkqueue</code>, <code>kwalk</code>, <code>kpath</code>, <code>kvfs</code>, <code>ksock</code>, <code>kskb</code>, <code>kpacket</code>, <code>klsm</code>, <code>knft</code>, <code>kio-uring</code>, <code>kuffd</code>, <code>kepitem</code>, <code>krefs</code>, <code>kkeyring</code>, <code>kcfi-hash</code>, <code>kprocfs</code>, <code>kcgroup</code>, <code>kbinder</code>, <code>klocks</code>, <code>krcu</code>, <code>kkvm</code></summary>

- `kconfig`: dumps the kernel config if available.
    - ![](images/kconfig.png)
- `ksyscalls`: displays the system call table.
    - ![](images/ksyscalls.png)
    - It also dumps the ia32/x32 syscall table under x64.
    - It also dumps the compat syscall table under ARM64.
- `ksysctl`: dumps the sysctl parameters.
    - ![](images/ksysctl.png)
- `kmod`: displays each module's address.
    - ![](images/kmod.png)
    - It also displays the symbols of each module.
    - ![](images/kmod-syms.png)
    - It also adds them to gdb without the `.ko` files (`-a`).
- `kops`: displays each operation's member.
    - ![](images/kops.png)
- `kcdev`: displays information for each character device.
    - ![](images/kcdev.png)
- `kbdev`: displays information for each block device.
    - Block devices are not managed in one place, so it collects them from `bdev_cache` of the slab allocator,
      the mounted filesystems and the device list (or from `blockdev_superblock` if `vmlinux` with debuginfo is loaded).
    - ![](images/kbdev.png)
- `kfilesystems`: dumps supported file systems.
    - ![](images/kfilesystems.png)
- `kmount`: dumps the mount tree of each mount namespace.
    - ![](images/kmount.png)
- `kclock-source`: dumps the clocksource list.
    - ![](images/kclock-source.png)
- `kdmesg`: dumps the ring buffer of the dmesg area.
    - ![](images/kdmesg.png)
- `kpipe`: displays information for each pipe.
    - ![](images/kpipe.png)
- `kpagecache`: dumps file contents from the page cache.
    - ![](images/kpagecache.png)
- `kbpf`: dumps the BPF information.
    - ![](images/kbpf.png)
- `ktimer`: dumps the classic timers and the hrtimers.
    - ![](images/ktimer.png)
- `kpcidev`: dumps the PCI devices.
    - ![](images/kpcidev.png)
- `kipcs`: dumps IPC information (System V semaphores, message queues and shared memory).
    - ![](images/kipcs.png)
- `kdevio`: dumps I/O-port and I/O-memory information.
    - ![](images/kdevio.png)
- `kdmabuf`: dumps DMA-BUF information.
    - ![](images/kdmabuf.png)
- `kirq`: dumps irq information.
    - ![](images/kirq.png)
- `knetdev`: displays net devices.
    - ![](images/knetdev.png)
- `kworkqueue`: dumps workqueue items and inspects embedded work_struct objects.
    - ![](images/kworkqueue.png)
- `kwalk`: dumps the entries held by the well-known kernel data structures.
    - ![](images/kwalk.png)
- `kpath`: reconstructs the pathname of a dentry, path, file, mount or inode.
    - ![](images/kpath.png)
- `kvfs`: displays the VFS object graph of a file descriptor or VFS object.
    - ![](images/kvfs.png)
- `ksock`: walks from a file descriptor (or a raw struct sock) through socket, sock and its skb queues.
- `kskb`: parses a single sk_buff and shows its buffer layout, refcount and fragment information.
    - ![](images/ksock-kskb.png)
- `kpacket`: displays the rings (pg_vec) of AF_PACKET sockets and the AF_NETLINK sockets.
    - ![](images/kpacket.png)
- `klsm`: dumps the registered Linux Security Module hooks.
    - ![](images/klsm.png)
- `knft`: dumps the nftables (netfilter) object graph.
    - ![](images/knft.png)
- `kio-uring`: displays the kernel-side io_uring object graph.
    - ![](images/kio-uring.png)
- `kuffd`: displays the kernel-side userfaultfd object graph (registered ranges and the threads waiting on faults).
    - ![](images/kuffd.png)
- `kepitem`: walks the epitems of epoll instances, and shows the counters of the watched eventfd and timerfd.
    - ![](images/kepitem.png)
- `krefs`: searches for kernel pointers that reference the specified address.
    - ![](images/krefs.png)
- `kkeyring`: displays the keyrings referenced by tasks or every key (like /proc/keys), or inspects an arbitrary struct key.
    - ![](images/kkeyring.png)
- `kcfi-hash`: lists the functions that share a kCFI type hash with a call target.
    - ![](images/kcfi-hash.png)
- `kprocfs`: displays the proc_dir_entry tree. It helps to find the entries a rootkit hides from /proc.
    - ![](images/kprocfs.png)
- `kcgroup`: displays the cgroup hierarchies, the cgroups of each task and the settings of the main controllers.
    - ![](images/kcgroup.png)
- `kbinder`: displays the binder_proc, thread, node, ref, buffer and transaction of Android binder.
    - ![](images/kbinder.png)
- `klocks`: lists task lock records and automatically resolves mutex/rwsem owners and waiters.
    - It also lists file locks like `/proc/locks`.
    - ![](images/klocks.png)
- `krcu`: displays the RCU callbacks waiting for a grace period. It helps to trace delayed frees.
- `kkvm`: lists the KVM VMs, vcpus, VMCS (VMCB) and EPT (NPT) roots of the L1 kernel, and passes the roots to `pagewalk --ept`.

</details>

### Linux Allocator

<details>
<summary><code>slub-dump</code>, <code>slab-dump</code>, <code>slob-dump</code>, <code>slub-tiny-dump</code>, <code>slab-contains</code>, <code>kmem-cache-alias</code>, <code>buddy-dump</code>, <code>buddy-contains</code>, <code>vmalloc-dump</code>, <code>kobj</code></summary>

- `slub-dump`: dumps slub free-list.
    - Supported on `SLUB` + no-symbol + kASLR.
    - Supported regardless of whether `CONFIG_SLAB_FREELIST_HARDENED` is `y` or `n`.
    - Supported regardless of whether `CONFIG_SLAB_VIRTUAL` is `y` or `n` (x64 only).
    - It supports dumping partial pages (`-v`) and NUMA node pages (`-vv`).
    - The virtual address of a slab is calculated as `page_to_virt` does, or heuristically determined from the free-list if it fails.
    - ![](images/slub-dump.png)
    - It supports `sheaf/barn` mechanism for linux 6.18~.
    - ![](images/slub-dump-sheaves.png)
- `slab-dump`: dumps slab free-list.
    - Supported on `SLAB` + no-symbol + kASLR.
    - ![](images/slab-dump.png)
- `slob-dump`: dumps slob free-list.
    - Supported on `SLOB` + no-symbol + kASLR.
    - ![](images/slob-dump.png)
- `slub-tiny-dump`: dumps slub-tiny free-list.
    - Supported on `SLUB-TINY` + no-symbol + kASLR.
    - ![](images/slub-tiny-dump.png)
- `slab-contains`: resolves the slab cache (`kmem_cache`) that a certain address (object) belongs to (for `SLUB`/`SLUB-TINY`/`SLAB`).
    - ![](images/slab-contains.png)
    - For `SLUB`/`SLUB-TINY`, if all chunks belonging to a certain `page` are in use, they will not be displayed by `slub-dump`/`slub-tiny-dump`.
    - Even with such an address (object), this command may be able to resolve `kmem_cache`.
- `kmem-cache-alias`: dumps `kmem_cache` alias name.
    - ![](images/kmem-cache-alias.png)
- `buddy-dump`: dumps the free lists of the zones of the page allocator (buddy allocator).
    - ![](images/buddy-dump.png)
- `buddy-contains`: resolves which buddy allocator block contains the given address.
    - ![](images/buddy-contains.png)
- `vmalloc-dump`: dumps `vmalloc` used-list and freed-list.
    - ![](images/vmalloc-dump.png)
- `kobj`: identifies an arbitrary kernel address.
    - ![](images/kobj.png)

</details>

### Linux Dynamic Inspection

<details>
<summary><code>ktrace</code>, <code>thunk-tracer</code>, <code>usermodehelper-tracer</code>, <code>kmalloc-tracer</code>, <code>kmalloc-allocated-by</code>, <code>kuaf-watch</code>, <code>kpage-watch</code></summary>

- `ktrace`: traces arguments and returns of the specified kernel functions.
    - ![](images/ktrace.png)
- `thunk-tracer`: collects and displays the callers and targets of the indirect call thunks (x64/x86 only).
    - If this address comes from RW area, this is useful for getting RIP.
    - ![](images/thunk-tracer.png)
- `usermodehelper-tracer`: collects and displays the usermode helpers (path and argv) that the kernel starts, and the tasks that request them.
    - ![](images/usermodehelper-tracer.png)
- `kmalloc-tracer`: collects and displays information when `kmalloc`/`kfree` is called.
    - ![](images/kmalloc-tracer.png)
- `kmalloc-allocated-by`: calls a predefined set of system calls and prints structures allocated by `kmalloc` or freed by `kfree`.
    - ![](images/kmalloc-allocated-by.png)
- `kuaf-watch`: tracks the alloc/free/reuse lifecycle of a slab object (or an entire cache) for UAF analysis.
    - ![](images/kuaf-watch.png)
- `kpage-watch`: tracks the alloc/free/slab lifecycle of a physical page (PFN) for cross-cache analysis.
    - ![](images/kpage-watch.png)

</details>

### TrustZone

<details>
<summary><code>xsm</code>, <code>wsm</code>, <code>bsm</code>, <code>optee-{break-ta,smc-service-dump,ta-dump,shm-list,bget-dump}</code></summary>

- `xsm`: dumps secure memory when gdb is in normal world.
    - Supported on ARM64 and ARM.
    - ![](images/xsm.png)
- `wsm`: writes the value to secure memory when gdb is in normal world.
    - Supported on ARM64 and ARM.
    - ![](images/wsm.png)
- `bsm`: sets the breakpoint to secure memory when gdb is in normal world.
    - Supported on ARM64 and ARM.
    - ![](images/bsm.png)
- `optee-break-ta`: sets the breakpoint to the offset of OPTEE-Trusted-App when gdb is in normal world.
    - Supported on ARM64 and ARM.
    - ![](images/optee-break-ta.png)
- `optee-smc-service-dump`: dumps OPTEE SMC services.
    - Supported on ARM64.
    - ![](images/optee-smc-service-dump.png)
- `optee-ta-dump`: dumps the information of OPTEE-Trusted-Apps from the memory or specified host directory.
    - Supported on ARM64 and ARM.
    - ![](images/optee-ta-dump.png)
- `optee-shm-list`: shows the information of dynamic shared-memory buffers.
    - Supported on ARM64 and ARM.
    - ![](images/optee-shm-list.png)
- `optee-bget-dump`: dumps bget allocator of OPTEE-Trusted-App.
    - Supported on ARM64 and ARM.
    - ![](images/optee-bget-dump.png)

</details>

### SMM

<details>
<summary><code>smm-status</code>, <code>smm-dump</code></summary>

- `smm-status`: displays the current SMM status and an SMRAM preview.
    - ![](images/smm-status.png)
- `smm-dump`: dumps the detected SMRAM range to a file.
    - ![](images/smm-dump.png)

</details>

### Other

<details>
<summary><code>ksearch-code-ptr</code>, <code>kdiff</code>, <code>uefi-ovmf-info</code>, <code>qemu-device-info</code></summary>

- `ksearch-code-ptr`: searches for code pointers in the kernel data area, or for chains of pointers that lead to them.
    - ![](images/ksearch-code-ptr.png)
- `kdiff`: compares kernel information (function pointers, etc.) at two points in time.
    - ![](images/kdiff.png)
- `uefi-ovmf-info`: dumps addresses of some important structures in each boot phase of UEFI when OVMF is used.
    - Supported on x64, x86, ARM64, RISCV64 and LOONGARCH64.
    - ![](images/uefi-ovmf-info.png)
- `qemu-device-info`: dumps device information for qemu-escape.
    - ![](images/qemu-device-info.png)

</details>

## Heap Dump Features

### Glibc

<details>
<summary><code>heap {arena,arenas,bins,bins-simple,calc-protected-fd,chunk,chunks,dump-image,extract-heap-addr,find-fake-fast,parse,snapshot,snapshot-compare,tcache-index-helper,timeline,top,tracer,try-calloc,try-free,try-malloc,try-realloc,visual-heap}</code></summary>

- Glibc heap commands have been improved. Supports up to glibc 2.44.
    - It changes the color and prints a symbol if it exists.
        - ![](images/heap-bins.png)
    - They print bins information if the chunk is in free-list.
        - ![](images/heap-if-in-freelist.png)
    - Thread arena is supported for all `heap` commands.
        - Use `-a` option.
    - It supports some new sub-commands.
        - `heap arenas`
            - ![](images/heap-arenas.png)
        - `heap bins-simple`: displays the heap like pwndbg style.
            - ![](images/heap-bins-simple.png)
        - `heap parse`: displays the heap in the style of Pwngdb/angelheap.
            - ![](images/heap-parse.png)
        - `heap calc-protected-fd`: calculates a valid value as protected fd.
            - ![](images/heap-calc-protected-fd.png)
        - `heap dump-image`: visualizes chunks on a heap as a composition image.
            - ![](images/heap-dump-image.png)
        - `heap extract-heap-addr`: analyzes tcache-protected-fd introduced from glibc-2.32.
            - ![](images/heap-extract-heap-addr.png)
        - `heap find-fake-fast`: searches for a memory with a size-like value that can be linked to the fastbin free-list.
            - ![](images/heap-find-fake-fast.png)
        - `heap snapshot`: takes a snapshot of the heap.
        - `heap snapshot-compare`: compares current heap with a previously saved heap-snapshot.
            - ![](images/heap-snapshot-compare.png)
        - `heap tcache-index-helper`
            - ![](images/heap-index-helper.png)
        - `heap timeline` (x86/x64/ARM32/ARM64, glibc): records heap states at `http://0.0.0.0:61234/`.
            - ![](images/heap-timeline.png)
        - `heap top`
            - ![](images/heap-top.png)
        - `heap tracer`: has been integrated from `heap-analysis-helper` and rewritten.
            - ![](images/heap-tracer.png)
        - `heap try-malloc`
            - ![](images/heap-try-malloc.png)
        - `heap try-free`
            - ![](images/heap-try-free.png)
            - You can also execute any command on the memory status after emulation is completed.
                - ![](images/heap-try-free-bs.png)
        - `heap try-realloc`
        - `heap try-calloc`
        - `heap visual-heap`: is a colorized heap viewer.
            - ![](images/heap-visual-heap.png)

</details>

### uClibc-ng

<details>
<summary><code>uclibc-ng-{heap-dump,visual-heap,top,arena,chunk,chunks,parse,bins-simple,dump-image,snapshot,snapshot-compare}</code></summary>

- `uclibc-ng-heap-dump`: dumps uClibc-ng heap chunks.
    - Based on uClibc-ng malloc-standard, without an architecture restriction.
        - Tested on x64, x86, ARM, ARM64, MIPS, PPC, RISC-V, Alpha, SPARC64 and OR1K.
    - ![](images/uclibc-ng-heap-dump.png)
    - How to test (x64):
        - Download and extract `x86-64--uclibc--stable-2025.08-1.tar.xz` from https://toolchains.bootlin.com/
        - Add `/PATH/TO/x86-64--uclibc--stable-2025.08-1/bin` to `$PATH`, then build as `x86_64-linux-gcc test.c`.
        - Fix interpreter by `patchelf --set-interpreter /PATH/TO/x86-64--uclibc--stable-2025.08-1/x86_64-buildroot-linux-uclibc/sysroot/lib/ld64-uClibc.so.0 a.out`.
- `uclibc-ng-visual-heap`: is a colorized heap viewer for uClibc-ng.
    - ![](images/uclibc-ng-visual-heap.png)
- `uclibc-ng-top`, `uclibc-ng-arena`, `uclibc-ng-chunk`, `uclibc-ng-chunks`, `uclibc-ng-parse`, `uclibc-ng-bins-simple`,
  `uclibc-ng-dump-image`, `uclibc-ng-snapshot`, `uclibc-ng-snapshot-compare`: are ports of the same-name `heap` sub-commands.

</details>

### Chromium/V8

<details>
<summary><code>partition-alloc-dump</code>, <code>v8</code>, <code>cage</code>, <code>v8-list-maps</code>, <code>v8-dump-space</code></summary>

- `partition-alloc-dump`: dumps Partition-Alloc free-list for chromium.
    - ![](images/partition-alloc-dump.png)
    - This command is reserved for the implementation of the latest version of Chromium.
        - Currently tested: v160.x (x64) / [1742397](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Linux_x64/1742397/) / 473f38565a3a1d796d7bf99ff39152800c81213f
    - Supported on Linux x64, x86, ARM64 and ARM32.
    - Prebuilt sources: official Chromium (Linux x64 / Android ARM32, ARM64) and Debian (all four architectures).
      Android heap parsing is unverified.
    - It will try heuristic search if the binary has no symbol.
    - How to test:
        - See [dev/partition-alloc-dump/downloader.py](dev/partition-alloc-dump/downloader.py).
- `v8`: displays V8 (Chromium and `d8`) tagged object.
    - ![](images/v8.png)
    - It also loads more commands from latest gdbinit for V8.
    - ![](images/v8-load.png)
- `cage`: displays V8 (Chromium and `d8`) ubercage.
    - ![](images/cage.png)
- `v8-list-maps`: lists V8 (Chromium and `d8`) built-in maps.
    - ![](images/v8-list-maps.png)
- `v8-dump-space`: dumps V8 (Chromium and `d8`) heap objects in each space.
    - ![](images/v8-dump-space.png)

</details>

### Other

<details>
<summary><code>{tcmalloc,musl,go,tlsf,hoard,mimalloc,scalloc,snmalloc,ssmalloc,jemalloc,sfmalloc,rpmalloc,tbbmalloc,zig,mesh,streamflow,supermalloc,dlmalloc,scudo,mozjemalloc,bmalloc,libpas,zend,obmalloc,newlib}-heap-dump</code></summary>

- `tcmalloc-heap-dump`: dumps TCMalloc (gperftools, formerly google-perftools, v0.1~) free-list.
    - ![](images/tcmalloc-heap-dump.png)
    - How to test:
        - Run your test program with `LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libtcmalloc.so ./a.out`.
- `musl-heap-dump`: dumps Musl-Libc v0.5.0~ heap chunks (mallocng of v1.2.1~, and the legacy malloc).
    - ![](images/musl-heap-dump.png)
    - How to test:
        - Get and extract the upstream source from https://musl.libc.org/
        - Build with `./configure && make install`.
            - For the legacy malloc, use v1.2.0 or earlier, or build with `./configure --with-malloc=oldmalloc && make install`.
        - Then build with `/usr/local/musl/bin/musl-gcc test.c`.
- `go-heap-dump`: dumps Go Language v1.7~ mheap.
    - ![](images/go-heap-dump.png)
- `tlsf-heap-dump`: dumps TLSF (Two-Level Segregated Fit) v2.2.0 (2006/06/30) ~ v2.4.6 (2009/09/10) free-list.
    - ![](images/tlsf-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from http://www.gii.upv.es/tlsf/
        - Build with `cd TLSF-2.4.6/src && make && cd ../examples && make` then use `test1` etc.
- `hoard-heap-dump`: dumps Hoard v3.10 (2013/10/18) ~ v3.2 (2025/12/31) free-list.
    - ![](images/hoard-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/emeryberger/Hoard
        - Build with `cd Hoard/src && make`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libhoard.so ./a.out`.
- `mimalloc-heap-dump`: dumps mimalloc v1.6.1~ free-list.
    - ![](images/mimalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/microsoft/mimalloc
        - Build with `mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=Debug .. && make`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libmimalloc-debug.so ./a.out`.
- `scalloc-heap-dump`: dumps scalloc free-list (x64 only).
    - ![](images/scalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/cksystemsgroup/scalloc
        - Fix the bug with `sed -i -e 's/\(strncat(.*\), 1);/\1, 2);/' src/log.h`.
        - Build with `gyp --depth . scalloc.gyp && make`.
        - Enable overcommit with `echo 1 > /proc/sys/vm/overcommit_memory`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libscalloc.so ./a.out`.
- `snmalloc-heap-dump`: dumps snmalloc v0.7.2~ free-list.
    - Use `-r` to display remote message links and the retained tail.
    - ![](images/snmalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/microsoft/snmalloc
        - Build with `mkdir build && cd build && cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Debug && ninja`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libsnmallocshim.so ./a.out`.
- `ssmalloc-heap-dump`: dumps ssmalloc free-list (x64 only).
    - ![](images/ssmalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/Naruil/SSMalloc
        - Patch `new_delete.cpp` because the original source uses dynamic exception specifications, which are rejected by C++17 and later:
            - `sed -i -e 's/ throw *(std::bad_alloc)//g' -e 's/^void operator delete(void \*ptr)$/void operator delete(void *ptr) noexcept/' -e 's/^void operator delete\[\](void \*ptr)$/void operator delete[](void *ptr) noexcept/' new_delete.cpp`
        - Build with `make`
        - Run your test program with `LD_PRELOAD=/PATH/TO/libssmalloc.so ./a.out`.
- `jemalloc-heap-dump`: dumps jemalloc v3.0~ arenas, slabs and tcache.
    - ![](images/jemalloc-heap-dump.png)
    - How to test (x64):
        - Install `libjemalloc2` (e.g. `apt install libjemalloc2`), or get and extract the upstream source from https://github.com/jemalloc/jemalloc/releases
        - Build with `./configure && make build_lib_shared`.
        - Run your test program with `LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2 ./a.out` (or `/PATH/TO/lib/libjemalloc.so.2`).
- `sfmalloc-heap-dump`: dumps sfmalloc free-list (x64 only).
    - ![](images/sfmalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/jeffhammond/sfmalloc
        - Build with `cd sfmalloc && make CXX='g++ -std=gnu++03' DEFS='-D_REENTRANT -include stddef.h'`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libsfmalloc.so ./a.out`.
- `rpmalloc-heap-dump`: dumps rpmalloc free-list.
    - ![](images/rpmalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/mjansson/rpmalloc
        - Build with `cd rpmalloc && git switch main && python3 configure.py && ninja`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/bin/linux/release/x86-64/librpmalloc.so ./a.out`.
- `tbbmalloc-heap-dump`: dumps tbbmalloc free-list.
    - ![](images/tbbmalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/uxlfoundation/oneTBB
        - Build with `mkdir build && cd build && cmake .. && make`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libtbbmalloc_proxy.so ./a.out`.
- `zig-heap-dump`: dumps Zig Language v0.11~ heap.
    - ![](images/zig-heap-dump.png)
- `mesh-heap-dump`: dumps Mesh free-list (x64/ARM64 only).
    - ![](images/mesh-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/plasma-umass/Mesh
        - Build with `make build BAZEL_CONFIG='--config=modern-amd64 --linkopt=-fuse-ld=bfd'`.
            - The default gold linker is no longer provided by recent binutils, so the bfd linker is used.
            - To include debug symbols: `make build BAZEL_CONFIG='--config=modern-amd64 --linkopt=-fuse-ld=bfd --copt=-g'`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/bazel-bin/src/libmesh.so ./a.out`.
- `streamflow-heap-dump`: dumps StreamFlow free-list (x64/x86/PPC64 only).
    - ![](images/streamflow-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/scotts/streamflow
        - Create an empty `numa.h` with `cd streamflow && touch numa.h`, because only the NUMA build uses libnuma.
        - Build with `make libstreamflow.so CXX='g++ -std=gnu++98 -include stddef.h' GCC_OPT='-O3 -ggdb -fpermissive -I. -fno-builtin'`.
            - The original source is rejected by recent compilers, so the old C++ standard and `-fpermissive` are used.
            - Without `-fno-builtin`, GCC may turn `malloc()` + `memset()` in `calloc()` into a recursive `calloc()` call.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libstreamflow.so ./a.out`.
            - Common commands such as `/bin/ls` do not work. When `realloc()` of StreamFlow shrinks an object,
              it copies the old size into the new object, so they abort with `buffer overflow detected`
              (or corrupt the heap if `_FORTIFY_SOURCE` is disabled).
- `supermalloc-heap-dump`: dumps SuperMalloc free-list (x64 only).
    - ![](images/supermalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from https://github.com/kuszmaul/SuperMalloc
        - Build with `cd SuperMalloc/release && make`.
        - Run your test program with `LD_PRELOAD=/PATH/TO/release/lib/libsupermalloc.so ./a.out`.
- `dlmalloc-heap-dump`: dumps dlmalloc (Doug Lea's malloc) v2.8.x free-list.
    - ![](images/dlmalloc-heap-dump.png)
    - How to test (x64):
        - Get the upstream source from https://gee.cs.oswego.edu/pub/misc/malloc.c
        - Build with `gcc -O2 -g -fno-builtin -shared -fPIC malloc.c -o libdlmalloc.so`.
            - Without `-fno-builtin` (and `_FORTIFY_SOURCE`), GCC may turn `malloc()` + `memset()` in `calloc()` into a recursive `calloc()` call.
        - Run your test program with `LD_PRELOAD=/PATH/TO/libdlmalloc.so ./a.out`.
- `scudo-heap-dump`: dumps Scudo (the standalone allocator of LLVM 11~) free-list.
    - ![](images/scudo-heap-dump.png)
    - How to test (x64):
        - Get and extract the upstream source from
          https://github.com/llvm/llvm-project/releases/download/llvmorg-21.1.8/compiler-rt-21.1.8.src.tar.xz
        - Build with `cd compiler-rt-21.1.8.src/lib/scudo/standalone && clang++ -std=c++17 -O2 -fPIC -shared`
          `-ftls-model=initial-exec -nostdinc++ -nostdlib++ -fno-exceptions -fno-rtti -I . -I include *.cpp -o libscudo.so`.
        - Or use `libclang_rt.scudo_standalone-x86_64.so` of the distribution (e.g. `libclang-rt-21-dev` of Ubuntu).
        - Run your test program with `LD_PRELOAD=/PATH/TO/libscudo.so ./a.out`.
- `mozjemalloc-heap-dump`: dumps mozjemalloc (the allocator of Firefox 58~) arenas, runs, large and huge allocations.
    - ![](images/mozjemalloc-heap-dump.png)
    - How to test (x64):
        - Get and extract the official JS shell, e.g.
          https://archive.mozilla.org/pub/firefox/releases/159.0/jsshell/jsshell-linux-x86_64.zip
        - Save the following as `test.js`. It allocates 100 buffers of 0x300 bytes and frees half of them with `gc()`.
          `a=[];for(i=0;i<100;i++)a.push(new ArrayBuffer(0x300));for(i=0;i<100;i+=2)a[i]=null;gc();print(1)`
        - Run `LD_LIBRARY_PATH=. gdb --args ./js -f test.js`, `catch syscall write` and then `run`.
- `bmalloc-heap-dump`: dumps the old WebKit bmalloc (before it was replaced by mimalloc in 2026/01) free lists and per-thread `Cache` objects.
    - ![](images/bmalloc-heap-dump.png)
    - How to test:
        - bmalloc is part of WebKit, so check out the last commit that still has the old allocator and build it alone:
          `git clone --filter=blob:none --sparse https://github.com/WebKit/WebKit.git && cd WebKit`,
          `git checkout 0a23246677 && git sparse-checkout set Source/bmalloc && cd Source/bmalloc`.
        - Compile its core as a freestanding library with libpas disabled (GCC needs `-O2`, not `-O0`/`-O1`):
          `for f in $(ls bmalloc/*.cpp | grep -vE 'TZone|mbmalloc|Zone'); do clang++ -std=c++20 -O2 -g -mcx16
          -Ibmalloc -I. -DBENABLE_LIBPAS=0 -DBUSE_LIBPAS=0 -c $f -o $f.o; done`.
        - Build the test program (`g_config` is normally provided by WTF, so `-DBMALLOC_STANDALONE` defines it here):
          `clang++ -std=c++20 -O0 -g -mcx16 -Ibmalloc -I. -DBENABLE_LIBPAS=0 -DBUSE_LIBPAS=0 -DBMALLOC_STANDALONE
          /PATH/TO/tests/test.cpp bmalloc/*.o -lpthread -ldl -latomic`.
        - Run `gdb ./a.out`.
- `libpas-heap-dump`: dumps libpas (the WebKit allocator that replaced the old bmalloc), the per-thread caches,
  the small and medium size-class free objects and the large free ranges.
    - ![](images/libpas-heap-dump.png)
    - How to test:
        - libpas is part of WebKit; a release branch works too (`webkitglib/2.50` .. `webkitglib/2.54`, or `main`):
          `git clone --filter=blob:none --sparse https://github.com/WebKit/WebKit.git && cd WebKit`,
          `git sparse-checkout set Source/bmalloc`.
        - Build libpas with the bmalloc glue as a static library (clang; GCC also works with `-latomic`):
          `cd Source/bmalloc`, then for every `libpas/src/libpas/*.c` and `bmalloc/*.cpp` named in `CMakeLists.txt`
          except `Zone.cpp` (Darwin only): `clang++ -std=c++20 -O2 -g -Ibmalloc -I. -Ilibpas/src/libpas -D_GNU_SOURCE
          -DPAS_BMALLOC=1 -DNDEBUG -DBUILDING_bmalloc -c <file>` (compile the `.c` files the same way), and `ar rcs libbmalloc.a *.o`.
        - Build the test program against it: `clang++ -O0 -g /PATH/TO/tests/test.cpp libbmalloc.a -lpthread -latomic`.
        - Run `gdb ./a.out`.
- `zend-heap-dump`: dumps Zend MM (the PHP allocator of PHP 7.0~) free lists, chunks and huge blocks.
    - ![](images/zend-heap-dump.png)
    - How to test:
        - Install `php-cli` (e.g. `apt install php-cli`), or get and extract the upstream source from
          https://www.php.net/downloads and build with `./configure --disable-all --enable-cli && make` (the binary is `sapi/cli/php`).
        - Save the following as `test.php`. It allocates 100 strings of 0x100 bytes and frees half of them.
          `<?php $a=[];for($i=0;$i<100;$i++)$a[]=str_repeat("A",0x100);for($i=0;$i<100;$i+=2)unset($a[$i]);echo 1;`
        - Run `gdb --args php -n test.php`, `catch syscall write` then `run`.
- `obmalloc-heap-dump`: dumps obmalloc (pymalloc, the small object allocator of CPython) arenas, pools and free blocks.
    - ![](images/obmalloc-heap-dump.png)
    - How to test:
        - Install `python3` (e.g. `apt install python3`), or get and extract the upstream source from
          https://www.python.org/downloads/source/ and build with `./configure && make python`.
        - Save the following as `test.py`. It allocates 1000 bytes objects of 0x40 bytes and frees half of them.
          `import os,signal;a=[b"A"*n for n in [0x40]*1000];del a[::2];os.kill(os.getpid(),signal.SIGTRAP)`
        - Run `gdb --args python3 test.py` then `run`.
- `newlib-heap-dump`: dumps the free chunks of newlib (the C library for bare-metal and embedded systems),
  for both the default malloc (based on dlmalloc 2.6.4) and the nano malloc.
    - ![](images/newlib-heap-dump.png)
    - How to test:
        - Get and extract the Arm GNU Toolchain for `arm-none-eabi` from https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads.
        - Save the following 2 lines as `test.c`. It allocates 100 chunks of 0x40 bytes and frees half of them.
          `#include <stdlib.h>`
          `int main(){void*a[100];for(int i=0;i<100;i++)a[i]=malloc(64);for(int i=1;i<100;i+=2)free(a[i]);__builtin_trap();}`
        - Build with `arm-none-eabi-gcc --specs=rdimon.specs -g test.c` (add `--specs=nano.specs` for the nano malloc).
        - Run `qemu-arm -g 1234 ./a.out` and `gdb-multiarch ./a.out -ex 'target remote :1234'` then `c`.

</details>

## Qemu-user Cooperation

For the supported architectures, see [docs/QEMU-USER-SUPPORTED-ARCH.md](docs/QEMU-USER-SUPPORTED-ARCH.md).

<details>
<summary><code>si</code>, <code>ni</code>, <code>c</code></summary>

- `si`/`ni`: are wrappers for native `si`/`ni` if OpenRISC 1000 or CRIS.
    - On OpenRISC 1000 architecture, branch operations don't work well, so GEF puts breakpoints and runs native `stepi`/`nexti`.
    - On CRIS architecture, `stepi`/`nexti` commands don't work well, so GEF puts breakpoints and runs `c` instead.
    - If you want to use native `si`/`ni`, use the full form `stepi`/`nexti`.
- `c` wraps GDB's continue command for `qemu-user`, `Intel Pin`, and `Intel SDE`.
    - GDB cannot interrupt their GDB stubs by Ctrl+C, so GEF sends `SIGTRAP` to the local target process instead.
    - If you want to use native `c`, use the full form `continue`.

</details>

## Debugging Support

### Context

<details>
<summary><code>context</code>, <code>registers</code>, <code>telescope</code></summary>

- `context` *(improved)*
    - It supports automatic display of system call arguments when calling a system call.
        - ![](images/context-syscall-args.png)
    - It supports new commands: `context on`, `context off`.
    - It supports automatic display of address and value when accessing memory.
        - ![](images/context-memory-access.png)
    - It supports smart symbol printing for C++ function.
        - ex: `std::map<int, std::map<int, int>>` will be replaced by `std::map<...>`.
        - ![](images/smart-cpp-function-name.png)
        - command: `gef config context.smart_cpp_function_name true` or `smart-cpp-function-name` (latter is used to toggle).
- `registers` *(improved)*
    - It also shows raw values of the flag register, the current ring, the exception level, the secure state, etc.
        - ![](images/registers-x64.png)
        - ![](images/registers-arm64.png)
        - ![](images/registers-arm.png)
- `telescope` *(improved)*
    - It displays ordinal numbers as well as offsets.
    - It displays if there are canaries and return addresses in the target area.
        - ![](images/telescope.png)
    - It supports blacklist address features (to avoid dying when touching the address mapped to the serial device).
    - It supports some new options:
        - `--is-addr`, `--is-not-addr`
        - `--perm`
        - `--is-zero`, `--is-not-zero`
        - `--mask-hits`, `--no-mask-hits`
        - `--tag`, `--tag-offset`
        - `--variables`
        - `--frame-split`
        - `--uniq`
        - `--interval`
        - `--depth`, `--depth-nb-lines`
        - `--phys`
        - `--list-head`, `--slab-contains`, `--slab-contains-unaligned`

</details>

### Breakpoint

<details>
<summary><code>break-rva</code>, <code>command-break</code>, <code>main-break</code>, <code>entry-break</code>, <code>load-break</code>, <code>regdump-break</code>, <code>multi-break</code>, <code>break-if-taken</code>, <code>break-if-not-taken</code></summary>

- `break-rva`: sets a breakpoint at a relative offset from the codebase.
    - ![](images/break-rva.png)
- `command-break`: sets a breakpoint which executes a user-defined command if hit.
    - ![](images/command-break.png)
- `main-break`: sets a breakpoint at `main` with or without symbols, then continues.
    - This is useful when you just want to run to `main` using `qemu-user` or `pin`, or debugging no-symbol ELF.
- `entry-break`: runs the program (kills it first if running) and stops at a suitable entry point.
- `load-break`: breaks if something is loaded.
- `regdump-break`: sets a breakpoint which dumps specified registers if hit.
- `multi-break`: sets multiple breakpoints easily.
- `break-if-taken`/`break-if-not-taken`: sets a breakpoint which breaks if the branch is taken (or not taken).

</details>

### Basic Command Extension

<details>
<summary><code>up</code>, <code>down</code>, <code>time</code>, <code>timeout</code>, <code>multi-line</code>, <code>stepi-for-kgdb</code></summary>

- `up`/`down`: are wrappers for native `up`/`down`.
    - They also show the backtrace.
- `time`: measures how long a GDB command takes.
    - ![](images/time.png)
- `timeout`: aborts the GDB command if it does not finish within the specified seconds.
- `multi-line`: executes multiple GDB commands in sequence.
    - ![](images/multi-line.png)
- `stepi-for-kgdb`: is a wrapper for ARM32 (ARM state)/AArch64 KGDB that avoids stepping into pending IRQ handlers.

</details>

### Execution

<details>
<summary><code>exec-until</code>, <code>call-trace</code>, <code>xuntil</code>, <code>strings-continue</code>, <code>xskip</code>, <code>interrupt-after</code>, <code>continue-after</code></summary>

- `exec-until`: executes until specified operation.
    - Supports the following patterns: call, jmp, syscall, ret, indirect-branch (x64/x86 only), all-branch (call || jmp || ret), memory-access, specified-keyword-regex, specified-condition (expressions using register or memory values), user-code, libc-code, secure-world, region-change.
    - ![](images/exec-until.png)
- `call-trace`: traces call, ret, and syscall instructions.
    - ![](images/call-trace.png)
- `xuntil`: executes until specified address.
    - It is slightly easier to use than the original until command.
- `strings-continue`: single-steps and prints ASCII strings referenced by general-purpose registers.
- `xskip`: skips instructions easily.
- `interrupt-after`: continues and interrupts after the specified seconds.
- `continue-after`: continues after the specified seconds.

</details>

### Assemble

<details>
<summary><code>ii</code>, <code>asm</code>, <code>dasm</code>, <code>capstone-disassemble</code>, <code>asm-list</code></summary>

- `ii`: is a shortcut for `x/50i $pc` with opcode bytes.
    - It prints the value if it is memory access operation.
    - ![](images/ii.png)
- `asm`: assembles instructions using Keystone.
- `dasm`: disassembles the code using Capstone.
    - ![](images/dasm.png)
- `capstone-disassemble`: disassembles instructions at the current PC or a specified address using Capstone.
- `asm-list`: lists instructions. (x64/x86 only)
    - ![](images/asm-list.png)
    - This command uses x86data.js from https://github.com/asmjit/asmdb
    - It reads `asmdb/x86data.js` next to `gef.py` (e.g., offline), or downloads it at the first use.

</details>

### Context Extension

<details>
<summary><code>extra</code>, <code>comment</code>, <code>highlight</code>, <code>memory</code>, <code>smart-cpp-function-name</code></summary>

- `extra`: manages user-specified commands to execute each time the context is displayed.
- `comment`: manages user-specified temporary comments.
- `highlight`: highlights matching text in GEF output.
- `memory`: manages memory ranges displayed in the context.
- `smart-cpp-function-name`: toggles `context.smart_cpp_function_name` setting.

</details>

### Syscall

<details>
<summary><code>mprotect</code>, <code>hijack-fd</code>, <code>call-syscall</code>, <code>mmap</code>, <code>munmap</code>, <code>kill-threads</code>, <code>syscall-search</code>, <code>xtap</code></summary>

- `mprotect` *(improved)*
    - Rewritten to use `call-syscall`.
- `hijack-fd` *(improved)*
    - It supports more architectures.
    - ![](images/hijack-fd.png)
- `call-syscall`: calls system call with specified values.
    - ![](images/call-syscall.png)
- `mmap`: allocates new memory by `call-syscall`.
- `munmap`: unmaps a memory by `call-syscall`.
- `kill-threads`: kills specific or all threads (for `pthread`).
- `syscall-search`: searches for system call by regex.
    - ![](images/syscall-search.png)
- `xtap`: taps read/write syscalls on specific file descriptors and hexdumps the transferred data.

</details>

### Emulation

<details>
<summary><code>unicorn-emulate</code>, <code>unicorn-emulate-script</code>, <code>angr</code>, <code>future-calls</code></summary>

- `unicorn-emulate` *(improved)*
    - It reads and writes correctly to the address pointed to by `$fs`/`$gs`.
    - It supports a new mode to stop after executing N instructions (`-g`).
    - It shows changed memories.
        - ![](images/unicorn-emulate.png)
    - It supports replacing the GOT of string functions using avx2, NEON or SVE, which unicorn does not support, with slower original functions.
- `unicorn-emulate-script`: generates and runs a standalone script that emulates the binary by Unicorn-Engine.
- `angr`: finds simple constraints by `angr`.
    - ![](images/angr.png)
- `future-calls`: displays future function calls from the current function.
    - ![](images/future-calls.png)

</details>

### Other

<details>
<summary><code>ropper</code>, <code>format-string-helper</code>, <code>add-symbol-temporary</code>, <code>seccomp</code>, <code>onegadget</code>, <code>rp</code>, <code>follow</code></summary>

- `ropper` *(improved)*
    - It does not reset autocomplete settings after calling imported `ropper`.
- `format-string-helper` *(improved)*
    - It supports more `printf`-like functions.
- `add-symbol-temporary`: adds symbol information from command-line.
    - ![](images/add-symbol-temporary.png)
- `seccomp`: invokes `ceccomp` or `seccomp-tools`.
- `onegadget`: invokes `one_gadget`.
    - ![](images/onegadget.png)
- `rp`: invokes `rp++` with commonly used options.
- `follow`: changes `follow-fork-mode` and `detach-on-fork` settings.
    - ![](images/follow.png)

</details>

## Process Information

### General

<details>
<summary><code>proc-info</code>, <code>elf-info</code>, <code>fds</code>, <code>proc-dump</code>, <code>ps</code></summary>

- `proc-info` *(improved)*
    - It displays some additional information.
        - ![](images/proc-info.png)
- `elf-info` *(improved)*
    - It displays Program Header and Section Header.
    - It supports parsing from memory.
    - It supports parsing remote binary (if download feature is available).
        - ![](images/elf-info.png)
- `fds`: shows opened file descriptors.
- `proc-dump`: dumps each file under `/proc/PID/`.
    - ![](images/proc-dump.png)
- `ps`: lists processes and can filter the results.

</details>

### Base Address

<details>
<summary><code>tls</code>, <code>fsbase</code>, <code>gsbase</code>, <code>libc</code>, <code>ld</code>, <code>heapbase</code>, <code>codebase</code></summary>

- `tls`: pretty prints TLS area.
    - ![](images/tls.png)
- `fsbase`/`gsbase`: pretty prints `$fs_base`, `$gs_base`.
    - ![](images/fsbase_gsbase.png)
- `libc`/`ld`/`heapbase`/`codebase`: displays each of the base address.
    - ![](images/base.png)

</details>

### Memory/Section

<details>
<summary><code>vmmap</code>, <code>xinfo</code>, <code>xfiles</code></summary>

- `vmmap` *(improved)*
    - It displays the memory map information even when connecting to gdb stub of `qemu-user`.
        - ![](images/vmmap-qemu-user.png)
    - It also supports `Intel Pin`.
        - ![](images/vmmap-pin.png)
    - It also supports `Intel SDE`.
        - ![](images/vmmap-sde.png)
    - It is redirected to `kvmmap` when connecting to gdb stub of `qemu-system`.
    - It supports detection and coloring of `Writable`, `ReadOnly`, `None` and `RWX` regions.
    - It shows the area each register points to.
- `xinfo` *(improved)*
    - It shows more information.
        - ![](images/xinfo.png)
    - It also supports kernel debugging.
- `xfiles`: lists loaded files and the address ranges of their sections.

</details>

### Trivial Information

<details>
<summary><code>pid</code>, <code>tid</code>, <code>filename</code>, <code>auxv</code>, <code>argv</code>, <code>envp</code>, <code>dumpargs</code>, <code>vdso</code>, <code>vvar</code>, <code>errno</code>, <code>stack-frame</code></summary>

- `pid`/`tid`: prints pid and tid.
- `filename`: prints filename.
- `auxv`: pretty prints ELF auxiliary vector.
    - Supported also under `qemu-user`.
    - ![](images/auxv.png)
- `argv`/`envp`: pretty prints argv and envp.
    - ![](images/argv-envp.png)
- `dumpargs`: dumps arguments of current function.
    - ![](images/dumpargs.png)
- `vdso`: disassembles the `.text` section of the vDSO.
    - ![](images/vdso.png)
- `vvar`: dumps the area of vvar.
    - This area is mapped to userland, but cannot be accessed from gdb.
    - Therefore, it executes the assembly code and retrieves the contents.
    - ![](images/vvar.png)
- `errno`: displays the errno of the current thread, the specified errno (by number or name), or the errno list.
    - ![](images/errno.png)
- `stack-frame`: displays the stack contents of the selected frame.

</details>

### Complex Structure Information

<details>
<summary><code>got</code>, <code>got-all</code>, <code>dwarf-exception-handler</code>, <code>dynamic</code>, <code>link-map</code>, <code>dtor-dump</code>, <code>iouring-dump</code>, <code>stdio-dump</code>, <code>fpchain</code>, <code>unwind-info</code>, <code>cpp-vtable</code></summary>

- `got` *(improved)*
    - It displays not only GOT address but also PLT address.
        - ![](images/got.png)
    - It scans `.plt.sec` section if Intel CET is enabled.
    - It can also display the GOT of the library.
        - ![](images/got-libc.png)
    - It can also display `type`, `offset`, `reloc_arg`, `section` and `permission`.
        - ![](images/got-v.png)
- `got-all`: shows got entries for all libraries.
- `dwarf-exception-handler`: dumps the DWARF exception handler information.
    - ![](images/dwarf-exception-handler.png)
- `dynamic`: dumps the `_DYNAMIC` area.
    - ![](images/dynamic.png)
- `link-map`: dumps useful members of each `link_map` by iterating over the chain.
    - ![](images/link-map.png)
- `dtor-dump`: dumps some destructor functions list.
    - ![](images/dtor-dump.png)
- `iouring-dump`: dumps the userland io_uring rings.
    - If gdb cannot read the rings, it copies them by running code in the inferior.
    - It also searches writable memory for the rings set up with `IORING_SETUP_NO_MMAP` (`--no-scan` skips it).
    - `--rings` and `--sqes` specify the address of those rings and their SQEs.
    - ![](images/iouring-dump.png)
- `stdio-dump`: dumps members of stdin/stdout/stderr.
    - ![](images/stdio-dump.png)
- `fpchain`: dumps chains from `_IO_list_all`.
    - ![](images/fpchain.png)
- `unwind-info`: shows the effective DWARF unwind rules at the current or specified PC.
    - ![](images/unwind-info.png)
- `cpp-vtable`: dumps C++ virtual tables and RTTI from an object or base subobject.
    - ![](images/cpp-vtable.png)

</details>

### Security

<details>
<summary><code>checksec</code>, <code>aslr</code>, <code>exploitable</code>, <code>canary</code>, <code>capability</code>, <code>ptr-mangle</code>, <code>ptr-demangle</code>, <code>search-mangled-ptr</code>, <code>mte-tags</code>, <code>sighands</code></summary>

- `checksec` *(improved)*
    - It shows additional information.
        - Static or Dynamic or Static-PIE
        - Stripped or not
        - Debuginfo or not
        - Intel CET IBT/SHSTK
        - ARMv8 PAC, ARMv8 MTE
        - RPATH, RUNPATH
        - Clang CFI/SafeStack
        - System ASLR, GDB ASLR setting
    - It supports parsing remote binary (if download feature is available).
    - ![](images/checksec.png)
- `aslr`: shows or changes GDB's ASLR setting.
- `exploitable`: classifies the current crash using heuristics for user-space debugging.
- `canary` *(improved)*
    - It displays the canary and the candidates of its copies in the writable memory.
        - ![](images/canary.png)
- `capability`: shows the capabilities of the debugged process.
    - ![](images/capability.png)
- `ptr-mangle`: shows the mangled value that will be mangled by `PTR_MANGLE`.
- `ptr-demangle`: shows the demangled value of the value mangled by `PTR_MANGLE`.
    - ![](images/ptr-mangle-demangle.png)
- `search-mangled-ptr`: searches for the mangled value from RW memory.
    - ![](images/search-mangled-ptr.png)
- `mte-tags`: displays the MTE tags for the specified address.
    - Supported on ARM64.
    - ![](images/mte-tags.png)
- `sighands`: displays the signal dispositions of the current process.
    - ![](images/sighands.png)

</details>

### Symbol

<details>
<summary><code>magic</code>, <code>symbols</code></summary>

- `magic`: displays useful addresses in glibc etc.
    - ![](images/magic.png)
- `symbols`: lists all symbols with coloring.
    - ![](images/symbols.png)

</details>

### Type

<details>
<summary><code>types</code>, <code>dt</code></summary>

- `types`: lists all types with compaction.
    - ![](images/types.png)
- `dt`: makes it easier to use `ptype /ox TYPE` and `p ((TYPE*) ADDRESS)[0]`.
    - ![](images/dt.png)
    - This command is designed for several purposes.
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
    - The offset of a bit-field is `byte:bit`, its size is that of the declared type, and `: N` is its width in bits.
    - Unlike `p`, the value is not recorded in the value history (e.g., `$`).
    - TYPE of a pointer or an array means its element, so ADDRESS is that of the struct, not of a pointer to it.

</details>

## Memory

### Search

<details>
<summary><code>search-pattern</code>, <code>scan-section</code>, <code>strings</code>, <code>search-cfi-gadgets</code>, <code>find-syscall</code>, <code>value-scan</code></summary>

- `search-pattern` *(improved)*
    - It is supported under qemu-system (in short, it works without `/proc/self/maps`)
    - It supports some new options: `--hex`, `--hex-regex`, `--aligned`, `--perm`, `--interval`, `--limit`, `--max-region-size`, `--phys`.
    - It also searches for UTF-16 string if target string is ASCII.
    - ![](images/search-pattern.png)
- `scan-section`: searches a memory region for pointers into another region.
- `strings`: searches for ASCII strings recursively from a location or all userland regions.
    - ![](images/strings.png)
- `search-cfi-gadgets`: searches for CFI-valid (for CET IBT) and generally controllable gadgets in the executable area.
    - ![](images/search-cfi-gadgets.png)
- `find-syscall`: searches the syscall gadget.
    - ![](images/find-syscall.png)
- `value-scan`: narrows down the addresses by the value changes, like Cheat Engine.
    - ![](images/value-scan.png)

</details>

### View

<details>
<summary><code>hexdump</code>, <code>hexdump-flexible</code>, <code>json</code>, <code>xs</code>, <code>xc</code>, <code>sigreturn</code>, <code>ucontext</code>, <code>jmpbuf</code></summary>

- `hexdump` *(improved)*
    - It supports physical memory if under qemu-system, vmware or kgdb.
    - It will retry with adjusting read size if reading memory fails.
    - By default, the same line is omitted.
    - ![](images/hexdump.png)
- `hexdump-flexible`: displays the hexdump with user defined format.
    - ![](images/hexdump-flexible.png)
- `json`: pretty prints JSON.
    - ![](images/json.png)
- `xs`: dumps string like `x/s` command, but with hex-string style.
    - ![](images/xs.png)
- `xc`: dumps address like `x/x` command, but with coloring at some intervals.
    - ![](images/xc.png)
- `sigreturn`: displays stack values for sigreturn syscall.
    - ![](images/sigreturn.png)
- `ucontext`: displays the register state saved in a `ucontext_t` or `mcontext_t`.
    - ![](images/ucontext.png)
- `jmpbuf`: displays the registers saved in a `jmp_buf` or `sigjmp_buf` of glibc, musl or uClibc-ng, with `PTR_MANGLE` decoded.
    - ![](images/jmpbuf.png)

</details>

### Compare

<details>
<summary><code>memcmp</code></summary>

- `memcmp`: compares the contents of the address A and B, whether virtual or physical.
    - ![](images/memcmp.png)

</details>

### Patch

<details>
<summary><code>patch</code>, <code>stub</code>, <code>memset</code>, <code>memcpy</code>, <code>memswap</code>, <code>meminsert</code></summary>

- `patch` *(improved)*
    - It supports physical memory if under qemu-system or vmware.
    - Added some new modes: `patch hex`, `patch pattern`, `patch nop`, `patch inf`, `patch trap`, `patch ret`, `patch syscall`, `patch history`, `patch revert`, `patch range-replace`, `patch undo`, `patch redo`.
    - `nop` command has been integrated into `patch` as sub-command.
    - ![](images/patch.png)
- `stub`: skips a function and supplies a return value during debugging.
- `memset`: sets the value to the memory range, whether virtual or physical.
- `memcpy`: copies the contents of FROM_ADDRESS to TO_ADDRESS, whether virtual or physical.
- `memswap`: swaps the contents of the address A and B, whether virtual or physical.
- `meminsert`: inserts the contents of FROM_ADDRESS into TO_ADDRESS, whether virtual or physical.
    - ![](images/meminsert.png)

</details>

### Calculation

<details>
<summary><code>hash</code>, <code>crc</code>, <code>xor</code>, <code>base-n-decode</code>, <code>base-n-encode</code>, <code>morse-decode</code>, <code>morse-encode</code>, <code>strlen</code>, <code>is-mem-zero</code>, <code>seq-length</code></summary>

- `hash`: calculates various (450+) hashes, or shows known collisions.
    - ![](images/hash.png)
- `crc`: calculates various CRCs.
    - ![](images/crc.png)
- `xor`: applies XOR to memory or files.
- `base-n-decode`/`base-n-encode`: decodes/encodes various baseN.
    - ![](images/base-n-decode.png)
- `morse-decode`/`morse-encode`: decodes/encodes Morse code.
    - ![](images/morse-decode.png)
- `strlen`: detects the length of the string.
    - ![](images/strlen.png)
- `is-mem-zero`: checks if all the memory in the address range is 0x00 or 0xff.
    - ![](images/is-mem-zero.png)
- `seq-length`: detects the length of the same values repeated from the address.
    - ![](images/seq-length.png)

</details>

### Dump/Load

<details>
<summary><code>smart-memory-dump</code>, <code>load-file</code>, <code>load-file-mmap</code></summary>

- `smart-memory-dump`: dumps all regions of the memory to each file.
    - ![](images/smart-memory-dump.png)
- `load-file`: loads the file into memory.
- `load-file-mmap`: loads the file into memory that is allocated by `mmap`.

</details>

### Investigation

<details>
<summary><code>binwalk-memory</code>, <code>filetype-memory</code>, <code>lsix</code>, <code>peek-pageframe</code>, <code>peek-pageflags</code>, <code>vdump</code>, <code>freq-analysis</code>, <code>stack-recover</code></summary>

- `binwalk-memory`: scans memory with `binwalk`.
    - ![](images/binwalk-memory.png)
- `filetype-memory`: scans memory with `file` and `magika`.
    - ![](images/filetype-memory.png)
- `lsix`: shows images in the terminal by `imagemagick`.
    - ![](images/lsix.png)
    - If you have `pillow` and `pyzbar` installed, a barcode detection option is also available.
- `peek-pageframe`: reads page frame data.
    - ![](images/peek-pageframe.png)
- `peek-pageflags`: reads page flags of a page frame.
    - ![](images/peek-pageflags.png)
- `vdump`: visualizes memory data like an image.
    - ![](images/vdump.png)
- `freq-analysis`: visualizes the frequency of occurrence of each byte.
    - ![](images/freq-analysis.png)
- `stack-recover`: heuristically recovers the call chain from the stack when `bt` is unusable.
    - ![](images/stack-recover.png)

</details>

## Register

### View

<details>
<summary><code>sysreg</code>, <code>pac-keys</code>, <code>fpu</code>, <code>mmx</code>, <code>sse</code>, <code>avx</code>, <code>avx512</code>, <code>cpuid</code></summary>

- `sysreg`: pretty prints system registers.
    - It shows `info registers` results, excluding general registers.
    - ![](images/sysreg.png)
- `pac-keys`: pretty prints ARM64 PAC keys.
    - Supported on ARM64.
    - ![](images/pac-keys.png)
- `fpu`/`mmx`/`sse`/`avx`/`avx512`: pretty prints FPU/MMX/SSE/AVX/AVX512 registers.
    - ![](images/fpu-mmx-sse-avx.png)
- `cpuid`: shows the result of cpuid(eax=0,1,2...).
    - ![](images/cpuid.png)

</details>

### Modify

<details>
<summary><code>edit-flags</code>, <code>xmmset</code>, <code>mmxset</code></summary>

- `edit-flags` *(improved)*
    - It displays the meaning of each bit if `-v` option is provided.
        - ![](images/edit-flags-x64.png)
        - ![](images/edit-flags-arm.png)
        - ![](images/edit-flags-arm64.png)
- `xmmset`: sets the value of an XMM/YMM/ZMM/k register.
    - ![](images/xmmset.png)
- `mmxset`: sets the value of an MMX register.
    - ![](images/mmxset.png)

</details>

## Misc

### Conversion

<details>
<summary><code>u2d</code>, <code>unsigned</code>, <code>convert</code>, <code>addressify</code>, <code>cpp-mangle</code>, <code>cpp-demangle</code></summary>

- `u2d`: shows cast/convert u64 <-> double/float.
    - ![](images/u2d.png)
- `unsigned`: shows the value as unsigned and signed in each width.
    - ![](images/unsigned.png)
- `convert`: shows various conversions.
    - ![](images/convert.png)
- `addressify`: converts reverse-order hex values to address.
    - ![](images/addressify.png)
- `cpp-mangle`/`cpp-demangle`: mangles/demangles a C++ name by the Itanium C++ ABI.

</details>

### Search

<details>
<summary><code>constgrep</code></summary>

- `constgrep`: searches the macro names of `#define` in header files by Python regex (default: host `/usr/include/`).
    - ![](images/constgrep.png)

</details>

### Show Example

<details>
<summary><code>ret2dl-hint</code>, <code>srop-hint</code></summary>

- `ret2dl-hint`: shows the structure used by return-to-dl-resolve as hint.
    - ![](images/ret2dl-hint.png)
- `srop-hint`: shows the code for sigreturn-oriented-programming as hint.
    - ![](images/srop-hint.png)

</details>

### Generation

<details>
<summary><code>print-format</code>, <code>pattern</code></summary>

- `print-format`: formats memory as hexadecimal or as data literals for Python, C, JavaScript, or assembly.
- `pattern`: generates de Bruijn sequences and finds offsets within them.

</details>

### Calculation

<details>
<summary><code>distance</code>, <code>crc32rev</code></summary>

- `distance`: calculates the offset from its base address, or between two addresses.
    - ![](images/distance.png)
- `crc32rev`: performs CRC32 reverse calculation that finds a bridge in an ASCII character set.
    - ![](images/crc32rev.png)

</details>

### Diff

<details>
<summary><code>saveo</code>, <code>diffo</code></summary>

- `saveo`/`diffo`: saves and diffs the command outputs.
    - ![](images/saveo-diffo.png)

</details>

### Qemu-system

<details>
<summary><code>qemu-system-memory-region-dump</code></summary>

- `qemu-system-memory-region-dump`: dumps memory regions for `qemu-system`.
    - ![](images/qemu-system-memory-region-dump.png)

</details>

## GEF Maintenance

<details>
<summary><code>theme</code>, <code>reset-cache</code>, <code>tmux-setup</code>, <code>gef version</code>, <code>gef status</code>, <code>gef reset-breakpoint</code>, <code>gef arch-list</code>, <code>gef pyobj-list</code>, <code>gef avail-comm-list</code>, <code>gef set-arch</code>, <code>gef check-update</code>, <code>gef dump-commands</code>, <code>aliases</code>, <code>history</code></summary>

- `theme` *(improved)*
    - Supports many colors.
    - ![](images/theme.png)
    - ![](images/theme-colors-sample.png)
- `reset-cache` *(improved)*
    - It has been integrated into `gef` as sub-command.
    - The cache structure within GEF has changed significantly. This command corresponds to them.
- `tmux-setup` *(improved)*
    - It has been integrated into `gef` as sub-command.
    - `screen` is no longer supported.
    - `tmux` settings are predefined and cannot be customized.
    - If you want to customize it, edit [dev/tmux/tmux_setup.py](dev/tmux/tmux_setup.py) and run `source /path/to/tmux_setup.py`.
    - If you're a `zellij` user, you can use [dev/zellij/zellij-wrapper.py](dev/zellij/zellij-wrapper.py). Run this script before starting `gdb` or `zellij`.
- `gef version`: shows software versions that GEF uses.
    - ![](images/gef-version.png)
- `gef status`: shows architecture information used in GEF.
    - ![](images/gef-status.png)
- `gef reset-breakpoint`: shows and resets all breakpoints.
- `gef arch-list`: displays defined architecture information.
    - ![](images/gef-arch-list.png)
- `gef pyobj-list`: displays defined global Python objects.
    - ![](images/gef-pyobj-list.png)
- `gef avail-comm-list`: displays a list of commands which are available or not for the current architecture and gdb execution mode.
    - ![](images/gef-avail-comm-list.png)
- `gef set-arch`: sets GEF's target architecture.
- `gef check-update`: checks for GEF updates.
- `gef dump-commands`: dumps GEF command documentation as Markdown.
- `aliases`: manages GEF command aliases.
- `history`: shows all entries of the GDB command history in memory, with their numbers.
    - ![](images/history.png)

</details>

## Other

<details>
<summary><code>gef help</code>, etc.</summary>

- The category is introduced in `gef help`.
    - ![](images/gef-help.png)
- Combined into one file (from `gef-extras`). The following are moved from `gef-extras`.
    - `current-stack-frame` (renamed to `stack-frame`), `xref-telescope`, `bytearray`, and `bincompare`.
    - This is because a single file is more attractive for me than ease of maintenance.
- The system-call table used by `syscall-args` is moved from `gef-extras`.
    - It was updated up to Linux kernel 7.x for each architecture.
- Removed some features that I don't use: `$`, `ida-interact`, `gef-remote`, `pie`, `pcustom`, `ksymaddr`, `trace-run`, `shellcode`.
- Many bug fixes / formatting improvements / usability enhancements (made it easy for me to use).

</details>

# FAQ
- See [docs/FAQ.md](docs/FAQ.md).

# Links
- Why I decided to make this
    - [gefを改造した話](https://hackmd.io/@bata24/rJVtBJsrP)
- The story behind each command, etc.
    - [bata24/gefの機能紹介とか](https://hackmd.io/@bata24/SycIO4qPi)
- The story behind each command, etc. 2024 Edition
    - [bata24/gefの機能紹介とか 2024](https://hackmd.io/@bata24/SJOzjzqQ1e)
- The story behind each command, etc. 2025 Edition
    - [bata24/gefの機能紹介とか 2025](https://hackmd.io/@bata24/rkut9rU7Zg)
- Orynth project page
    - https://www.orynth.dev/projects/bata24-gef-8901
    - Fan token symbol: `B24G` (details in [docs/FAQ.md](docs/FAQ.md))
