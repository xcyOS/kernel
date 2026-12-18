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

## Installing a release

On xcyOS or Void Linux (x86_64, glibc), from the directory with the two
packages of a release:

```sh
xbps-rindex -a *.xbps
xbps-install --repository=$PWD xcyos-kernel xcyos-kernel-headers
```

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
