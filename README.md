# xcyOS kernel

The Linux kernel of [xcyOS](https://github.com/xcyOS), and the place where
its optimisations are tried out. This repository holds the recipe the
kernel is built from and, as releases, the built packages.

Current: **7.3.9-xcyos_1** (standard build), on the CachyOS source tree
`cachyos-7.3.9-1`.

## What the kernel is

| | |
|---|---|
| Base | Linux 7.3.9 with the CachyOS tree (ADIOS, AMD P-state fixes, the `-O3` option) |
| Compiler | clang, ThinLTO, `-O3` |
| Scheduler | BORE, full preemption, 1000 Hz, idle tickless, lazy RCU; sched_ext with BTF for scx schedulers at runtime |
| I/O and network | ADIOS as the default I/O scheduler, BBR as the default TCP congestion control |
| Memory | multi-gen LRU, zram with zstd, transparent huge pages on request (madvise), zstd-compressed modules |
| Gaming | NTSYNC, the dmem cgroup |
| GPU | amdgpu, i915, xe and nouveau as modules, simpledrm for early display |
| AMD | amd-pstate (CPPC), preferred-core scheduling, the 3D V-Cache driver |
| Sensors | nct6775, nct6683, it87, k10temp, asus-ec, asus-wmi |
| Debug policy | the self-checks that cost every machine are off; BTF stays for sched_ext |

Every group of options, with the reason beside it, is in
[`srcpkgs/xcyos-kernel/files/xcyos-tweaks.cfg`](srcpkgs/xcyos-kernel/files/xcyos-tweaks.cfg).
The build stops when one of the key options is missing after
`olddefconfig`. The configuration the 7.3.9-xcyos_1 package was built
with, whole, is [`config/config-7.3.9-xcyos_1`](config/config-7.3.9-xcyos_1).

## Patches

Beside the CachyOS tree: the BORE scheduler and `dkms-clang.patch` from
CachyOS/kernel-patches, and five patches of other kernels that were read
line by line before they were taken:

| patch | what it does |
|---|---|
| `x-omarchy-0220-x86-amd-zen5-tlb-sizes.patch` | Zen 5 reports its L2 TLB sizes in units of 32 |
| `x-omarchy-0609-usb-typec-ucsi-recover-from-silent-ppm-completion.patch` | USB-C: poll once after a command timeout before giving up |
| `x-omarchy-0669-btusb-mt7927-13d3-3589-sapphire-x870ea.patch` | the Bluetooth id of an AM5 board |
| `x-omarchy-0708-pci-amd-acp-hd-audio-no-async-suspend.patch` | AMD ACP and HD Audio power up in a race after suspend |
| `x-omarchy-0801-amd-pmf-util-unbind-use-after-free.patch` | amd-pmf: a device pointer kept past unbind |

The review of every candidate (taken, deferred, never) with its reason is
[`patchsets.list`](srcpkgs/xcyos-kernel/files/patchsets.list). The source
that is built, with its SHA-256, is pinned in
[`upstream.env`](srcpkgs/xcyos-kernel/files/upstream.env).

## Builds

The same kernel is built three ways. This repository carries the
standard one; the other two are generated from the same recipe in
[xcyOS/pkgs](https://github.com/xcyOS/pkgs).

| build | compiled for | runs on |
|---|---|---|
| `xcyos-kernel` (standard) | the x86-64 baseline, tuned for Zen 5 (`-mtune=znver5`) | every 64-bit x86 CPU |
| `xcyos-kernel-v3` | `-march=x86-64-v3` (AVX2) | Zen 1 and newer, Haswell and newer |
| `xcyos-kernel-znver5` | `-march=znver5` | Zen 5 only |

### Which build for which CPU

| CPU | works | recommended |
|---|---|---|
| Zen 5 (Ryzen 9000, 9950X3D) | all three | `xcyos-kernel-znver5` where it is built; otherwise the standard build, which carries the Zen 5 tuning |
| Zen 4 (Ryzen 7000) | standard and v3 | `xcyos-kernel-v3`; the standard build works fully as well |
| Zen 1 to Zen 3, Intel Haswell and newer | standard and v3 | `xcyos-kernel-v3` |
| any other 64-bit x86 CPU | standard | standard |

**The standard build works fully on Zen 4, and on every other 64-bit x86
CPU.** "Tuned for Zen 5" means `-mtune=znver5`: the compiler orders and
aligns the code for Zen 5, but it may only use the instructions of the
x86-64 baseline, which every such CPU has. That is checked, not assumed:
the configuration the package was built with says
`CONFIG_X86_64_VERSION=1`, `CONFIG_GENERIC_CPU=y` and
`# CONFIG_X86_NATIVE_CPU is not set`
([`config/config-7.3.9-xcyos_1`](config/config-7.3.9-xcyos_1)), and the
build stops if a native setting leaks into the standard build. Every
feature in the table above (BORE, sched_ext, amd-pstate, preferred cores,
the 3D V-Cache driver, NTSYNC and the rest) is a kernel feature, not a
Zen 5 one, and is the same on Zen 4. Only the Zen 5 TLB patch does
nothing there, because it reads a value only Zen 5 reports.

`xcyos-kernel-znver5` does **not** run on Zen 4 or older: it uses
instructions only Zen 5 has.

What is tested and what is not: 7.3.9-xcyos_1 was installed and booted
in the xcyOS lab on a Ryzen 9 9950X3D host (Zen 5), standard and v3. It
has not been booted on Zen 4 hardware; that it works there follows from
the instruction set above. How much the tuning and the v3 instruction set
are worth has not been measured on either generation, so the
recommendation follows the design, not a benchmark.

## Installing a release

The packages are for Void Linux on x86_64 with glibc, stock Void as much
as xcyOS: they depend on nothing of xcyOS. From the directory with the
two packages of a release:

```sh
sha256sum -c SHA256SUMS
xbps-rindex -a *.xbps
sudo xbps-install --repository=$PWD xcyos-kernel xcyos-kernel-headers
```

The kernel installs **beside** Void's own `linux` kernel and replaces
nothing: the stock kernel stays installed and stays in the boot menu, so
there is always a kernel to go back to. Void's own hooks do the rest, as
for any Void kernel: dracut builds `initramfs-7.3.9-xcyos_1.img`, and the
GRUB hook adds the entry. `xcyos-kernel-headers` is only needed for
out-of-tree modules (DKMS); it brings clang and lld, because the kernel
is built with them and a module must be built the same way.

Going back:

```sh
sudo xbps-remove xcyos-kernel xcyos-kernel-headers
sudo vkpurge rm 7.3.9-xcyos_1
```

As with every Void kernel, removing the package leaves the kernel's files
in `/boot` and its modules in place; `vkpurge` removes them. Reboot into
the stock kernel before removing the one that is running.

What is verified for stock Void, and what is not yet: in a clean Void
root (today's `base-system`, kernel 6.18 beside it) the two packages
installed with dependencies from Void's repository only, the dracut hook
built the initramfs, the modules load path was right, and the removal
with `vkpurge` left the stock kernel alone (2026-12-18). Not verified
yet: a boot of this kernel on an installed stock Void, a DKMS build (the
NVIDIA driver) on stock Void, and musl Void, which needs its own build.

The packages are signed with the xcyOS key (the `.sig2` files); the
SHA-256 of each file is in the release notes and in `SHA256SUMS`.

## Building it

The recipe is an xbps-src template. In a
[void-packages](https://github.com/void-linux/void-packages) checkout:

```sh
cp -r srcpkgs/xcyos-kernel /path/to/void-packages/srcpkgs/
cd /path/to/void-packages && ./xbps-src pkg xcyos-kernel
```

On xcyOS the toolchain does the same with `xcy sync kernel` (resolve the
newest source, apply every patch for real, write `upstream.env`) and
`xcy build`. [`docs/KERNEL.md`](docs/KERNEL.md) describes the whole flow.

## Experiments

An experiment is a branch: a change to `xcyos-tweaks.cfg`, a patch in
`files/patches/` with its line in `patchsets.list`, or a compiler flag in
the template. A change is kept on a measurement, before and after, on the
same machine (`xcy bench`, and the suite in `/usr/share/xcyos/perf` on an
installed xcyOS), never on expectation.

## Licences

The recipe (template, configuration fragment, scripts) is BSD-2-Clause,
see [LICENSE](LICENSE) and [NOTICE](NOTICE). The kernel and every patch
to it are GPL-2.0-only, as Linux is.
