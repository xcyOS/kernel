<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/banner.svg"><img src="assets/banner.svg" alt="kernel: one recipe, two kernels" width="100%"></picture></p>

# xcyOS kernel

The Linux kernel of [xcyOS](https://github.com/xcyOS), built for Void
Linux, and the place where its optimisations are tried out. This
repository holds the recipe the kernel is built from and a small package of
runtime settings to go with it.

**The recipe is in [`recipe/`](recipe): Linux 7.3.10**, on the
CachyOS source tree `cachyos-7.3.10-1`. It is a copy, written from the xcyOS
source tree by `oxcy export kernel`; a change made there by hand is lost at the
next one. It builds two kernels from one template:

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/builds.svg"><img src="assets/builds.svg" alt="linux-xcyos runs on every 64-bit x86 processor; linux-xcyos-zen is compiled for Zen 4 and Zen 5; the installer picks by the processor flags" width="100%"></picture></p>

| package | compiled for | runs on |
|---|---|---|
| `linux-xcyos` | the x86-64 baseline, tuned for Zen 5 (`-mtune=znver5`) | every 64-bit x86 CPU |
| `linux-xcyos-zen` | `-march=znver4 -mtune=znver5` | Zen 4 and Zen 5 |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/recipe.svg"><img src="assets/recipe.svg" alt="What the kernel is made of: Linux stable, the CachyOS tree, BORE, dkms-clang, the Omarchy picks, our configuration and flags" width="100%"></picture></p>

The signed packages are in [xcyOS/pkgs](https://github.com/xcyOS/pkgs/releases),
each beside its complete source. On xcyOS the installer picks the kernel from
the processor's flags and `oxcy update` keeps it current.

Contents: [what it is](#what-it-is) ·
[where every part comes from](#where-every-part-comes-from) ·
[features, one by one](#features-one-by-one) ·
[patches](#patches) · [which build for which CPU](#which-build-for-which-cpu) ·
[runtime settings](#runtime-settings-xcyos-kernel-tuning) ·
[building](#building-it) · [experiments](#experiments)

## What it is

A desktop and gaming kernel: short scheduling latency under load, a
compiler that is allowed to optimise, the drivers and interfaces current
hardware and Wine need, and nothing that only a debugging session wants.
It is not a fork of Linux. It is Linux stable with three thin layers on
top, each of which can be named and checked:

| layer | what | size |
|---|---|---|
| 1 | The CachyOS source tree for the same Linux version | their patch set, taken whole |
| 2 | Two more CachyOS patches: the BORE scheduler, clang for DKMS | 14 files and 2 files changed |
| 3 | Five small patches reviewed line by line | a few hunks each |
| on top | The xcyOS configuration and compiler flags | one annotated file |

## Where every part comes from

### From Linux itself (kernel.org stable 7.3.10)

Most of what makes this kernel good is upstream, and only needs to be
switched on or chosen: sched_ext, the multi-gen LRU, NTSYNC, amd-pstate,
the 3D V-Cache driver, Intel's hardware feedback interface, BBR, BFQ,
zram, the dmem cgroup, lazy RCU, clang ThinLTO. The configuration
section below says which choice was made for each.

### From CachyOS

[CachyOS](https://github.com/CachyOS/linux) publishes Linux stable with
its patch set already applied, as a release tarball. That tarball is the
source this kernel is built from; its SHA-256 is pinned in
[`upstream.env`](recipe/linux-xcyos/files/upstream.env). What it gives
this kernel, checked in the CachyOS tree:

| from the CachyOS tree | what it is | used here |
|---|---|---|
| ADIOS (`block/adios.c`) | an I/O scheduler that learns each device's latency and orders requests by deadline | the default I/O scheduler |
| `-O3` as a build option (`CC_OPTIMIZE_FOR_PERFORMANCE_O3`) | upstream offers only `-O2` and `-Os` | on |
| x86-64 feature levels and CPU choices in Kconfig (`X86_64_VERSION`, `MZEN4`, `X86_NATIVE_CPU`) | compile the kernel for a newer instruction set | level 1 in `linux-xcyos`; `linux-xcyos-zen` sets its own with compiler flags |
| more tick rates (500, 600, 750 Hz) | choices between 250 and 1000 | not used: 1000 Hz |
| `CONFIG_CACHY` | CachyOS's own defaults for a desktop | on |
| the rest of CachyOS's base patch set (among it AMD P-state fixes) | fixes and tweaks carried ahead of upstream | used as they come with the tree; not listed one by one here |

Two more patches come from
[CachyOS/kernel-patches](https://github.com/CachyOS/kernel-patches) and
are applied on top of the tree:

| patch | what it does |
|---|---|
| `0001-bore-cachy.patch` | **BORE** (Burst-Oriented Response Enhancer, by Masahito Suzuki), version 7.0.4, rebased by CachyOS onto this tree. It keeps EEVDF and adds one idea: a task that has just used a long burst of CPU is given less priority for a while, and one that has been sleeping or waiting gets it back. A compiler job loses to the window you are dragging. 14 files, the core is `kernel/sched/bore.c`. |
| `dkms-clang.patch` | Out-of-tree modules (DKMS: the NVIDIA driver, ZFS) are built with the compiler the kernel was built with. Without it a module build picks gcc and fails against a clang ThinLTO kernel. |

What is **not** taken from CachyOS, on purpose: their periodic tick
(this kernel stops the tick on idle CPUs), their transparent huge pages
`always` (here: `madvise`), their alternative schedulers (PRJC), and
their per-CPU builds (this kernel has two, described below).

### From Omarchy

[Omarchy](https://github.com/omacom/omarchy-pkgs)'s kernel carries about
130 patches. Every one of them has a verdict; the
whole review, one line per patch with its reason, is
[`patchsets.list`](recipe/linux-xcyos/files/patchsets.list).

**5 taken.** Small, readable, and plain to judge:

| patch | problem | what the patch changes |
|---|---|---|
| `0220-x86-amd-zen5-tlb-sizes` | Zen 5 reports its L2 TLB sizes in units of 32 entries; the kernel reads them as single entries and shows, and sizes against, the wrong numbers | three small hunks in `amd.c` and `common.c`; only the reported sizes change |
| `0609-usb-typec-ucsi-recover-from-silent-ppm-completion` | a USB-C controller sometimes finishes a command without saying so, and the port stops responding | after a command timeout, look once before giving up; acts only on the failing path |
| `0669-btusb-mt7927-13d3-3589-sapphire-x870ea` | the Bluetooth of an AM5 board (Sapphire X870EA) is not recognised | two lines in a device table |
| `0708-pci-amd-acp-hd-audio-no-async-suspend` | on AMD laptops (Dragon Range, Fire Range) the audio coprocessor and HD Audio power up in a race after suspend, and sound is gone | a PCI quirk for two device ids |
| `0801-amd-pmf-util-unbind-use-after-free` | amd-pmf keeps a device pointer after the device is unbound | takes the pointer under the lock |

**39 deferred**: possibly good, not yet safe to take. Scheduler changes
without a description that do not apply beside BORE (6); zstd changes in
the compression path of btrfs and zswap without upstream review (4);
btrfs and VFS data-path changes (2); the AMD HDMI VRR and FRL series,
which half conflicts and needs an AMD GPU on HDMI to test (13); core
memory management and TTM, not upstream (7); Thunderbolt, Intel
Bluetooth and ftrace series with nothing here to test them on (6); one
display patch that does not apply (1). The rule: nothing
in the data path, the scheduler or memory management goes in without a
description and an upstream review to lean on.

**90 skipped**: 23 are already in the CachyOS tree; 15 are an Intel Xe
shrinker series; 33 are quirks for one laptop model, one panel or one
controller; the rest are for Omarchy's own tools and driver packages, or
duplicate what CachyOS already provides (BORE, ADIOS, the Arch base).

A taken patch is fetched from a pinned commit, must match its recorded
SHA-256, and must apply to the exact tarball that will be built, or the
kernel sync stops before anything is written.

## Features, one by one

Every option below is set in
[`xcyos-tweaks.cfg`](recipe/linux-xcyos/files/xcyos-tweaks.cfg), with
its reason beside it, on top of Void's own kernel configuration. The
whole configuration a package was built with is in the running kernel at
`/proc/config.gz`, and in `/boot/config-*`.

### Scheduling and latency

| setting | value | why |
|---|---|---|
| Scheduler | EEVDF with BORE | interactive tasks win against batch work without any tuning by the user |
| Preemption | full (`PREEMPT`), switchable at boot (`PREEMPT_DYNAMIC`) | a task that became runnable does not wait for the running one to reach a preemption point |
| Tick | 1000 Hz, stopped on idle CPUs (`NO_HZ_IDLE`) | 1 ms scheduling granularity; idle cores stay asleep. `NO_HZ_FULL` is off: it is for pinned server workloads and makes every system call dearer |
| Base slice | 2 ms | |
| RCU | lazy callbacks (`RCU_LAZY`), offload possible (`RCU_NOCB_CPU`, not on by default) | fewer wakeups on an idle desktop |
| sched_ext | on, with BTF for the kernel and its modules | a scheduler written in BPF (`scx_lavd`, `scx_bpfland`, `scx_rusty`) can be loaded while the system runs; BORE returns the moment it stops |
| Hybrid and preferred cores | `SCHED_MC_PRIO`, Intel HFI (`INTEL_HFI_THERMAL`) | the scheduler prefers the fastest cores: Intel P-cores over E-cores, AMD's preferred cores |
| CPU frequency | `amd-pstate` in active (EPP) mode by default, `intel_pstate` | the CPU's own governor decides, hinted by an energy preference |
| AMD 3D V-Cache | `AMD_3D_VCACHE` | on a 7950X3D or 9950X3D, `amd_x3d_mode` in sysfs chooses whether the cache cores or the frequency cores are preferred |

### Memory

| setting | value | why |
|---|---|---|
| Reclaim | multi-gen LRU, enabled by default | better choice of which pages to evict under pressure, less CPU spent choosing |
| Transparent huge pages | `madvise` | programs that ask get huge pages; nothing is compacted in the background for programs that did not ask, which shows as stutter in large games |
| zram | built in, zstd and lz4 both available | compressed swap in RAM; the algorithm is chosen at runtime |
| Modules | zstd compressed | smaller image, faster to read than to decompress |

### Storage and network

| setting | value | why |
|---|---|---|
| I/O scheduler | ADIOS by default; BFQ, mq-deadline and kyber available | low latency for small reads while large writes run |
| TCP | BBR by default (upstream BBR, not BBRv3) | holds throughput on lossy links without filling queues |
| io_uring | on | |

### Graphics and gaming

| setting | value | why |
|---|---|---|
| GPU drivers | amdgpu, i915, xe, nouveau as modules | every vendor works from one kernel |
| Early display | simpledrm, simplefb, EFI framebuffer | a picture before the GPU driver loads, and a console when it fails |
| For the NVIDIA driver | `ZONE_DEVICE`, `HMM_MIRROR`, TTM, the GPU's I2C controller | NVIDIA's open and proprietary modules build and get what they need (UVM) |
| Buffer sharing | `SYNC_FILE`, the DRM scheduler, DMA-BUF heaps (system and CMA) | explicit synchronisation between clients and compositors; user space can allocate shareable buffers (camera, video) |
| NTSYNC | on | Wine and Proton get the Windows synchronisation primitives from the kernel instead of emulating them |
| dmem cgroup | on | GPU memory can be accounted and limited per group, so a game keeps its VRAM |

### Build

| setting | value | why |
|---|---|---|
| Compiler | clang with the integrated assembler, lld | |
| Link-time optimisation | ThinLTO | inlining and dead-code removal across the whole kernel |
| Optimisation | `-O3` | |
| Instruction set and tuning | per build, see [Which build for which CPU](#which-build-for-which-cpu) | |
| AutoFDO | supported by the recipe; no profile is shipped yet | a profile from a real workload lets the compiler lay out hot code; it has to be measured first |

### Hardware monitoring

`nct6775`, `nct6683`, `it87`, `k10temp`, `asus-ec-sensors`, `asus-wmi`
as modules: fan and temperature sensors of AM5 and recent Intel boards.

### Debug policy

Off: `DEBUG_PREEMPT`, `DEBUG_LIST`, `DEBUG_VIRTUAL`,
`DEBUG_SG`, `DEBUG_NOTIFIERS`, and the per-context-switch time
accounting (`VIRT_CPU_ACCOUNTING_GEN`). They check or count on every
hot path of every machine to help someone debugging a kernel. Kept: BTF,
because sched_ext and BPF tools need it, and `/proc/config.gz`, so a
running kernel can always say how it is built. `SLUB_DEBUG` support is
compiled in, as in Void's kernel, and does nothing unless it is asked
for on the kernel command line.

### What the build refuses

After the configuration is resolved, the build stops unless all of these
are on: `SCHED_BORE`, `LTO_CLANG_THIN`, `NO_HZ_IDLE`, `HZ_1000`,
`PREEMPT`, `LRU_GEN`, `ZRAM_BACKEND_ZSTD`, `ZRAM_BACKEND_LZ4`,
`TCP_CONG_BBR`, `NTSYNC`, `AMD_3D_VCACHE`, `IKCONFIG_PROC`,
`DEBUG_INFO_BTF`, `SCHED_CLASS_EXT`, `CGROUP_DMEM`, `RCU_LAZY`,
`SCHED_MC_PRIO`, `INTEL_HFI_THERMAL`, `X86_AMD_PSTATE`,
`X86_INTEL_PSTATE`, `SYNC_FILE`, `DMABUF_HEAPS`, `DMABUF_HEAPS_SYSTEM`,
and the module signing and hardening options the
[template](recipe/linux-xcyos/template) lists beside them. It also stops
when any other line of `xcyos-tweaks.cfg` did not hold, when a debug check
from the list above is still on, when BORE is not in the source, and when a
native CPU setting leaks into `linux-xcyos`. A source update cannot drop a
feature without anyone seeing it.

## Patches

`oxcy sync kernel` fetches the patches into `recipe/linux-xcyos/files/patches`
after they applied to the exact source, so they are not files of this
repository:

```
0001-bore-cachy.patch                                        CachyOS/kernel-patches 7.3/sched
dkms-clang.patch                                             CachyOS/kernel-patches 7.3/misc
x-omarchy-0220-x86-amd-zen5-tlb-sizes.patch                  omacom/omarchy-pkgs, pinned commit
x-omarchy-0609-usb-typec-ucsi-recover-from-silent-ppm-completion.patch
x-omarchy-0669-btusb-mt7927-13d3-3589-sapphire-x870ea.patch
x-omarchy-0708-pci-amd-acp-hd-audio-no-async-suspend.patch
x-omarchy-0801-amd-pmf-util-unbind-use-after-free.patch
```

What each one does, and why the others are not taken, is in
[Where every part comes from](#where-every-part-comes-from).

## Which build for which CPU

| CPU | works | the installer picks |
|---|---|---|
| Zen 4 and Zen 5 (Ryzen 7000 and 9000, EPYC 9004 and 9005) | both | `linux-xcyos-zen`, with `linux-xcyos` in the boot menu beside it |
| any other 64-bit x86 CPU | `linux-xcyos` | `linux-xcyos` |

**`linux-xcyos` works fully on every 64-bit x86 CPU.** "Tuned for Zen 5" means
`-mtune=znver5`: the compiler orders and aligns the code for Zen 5, but it may
only use the instructions of the x86-64 baseline, which every such CPU has.
Every feature above is a kernel feature, not a Zen 5 one, and is the same on
Zen 4 and on Intel. Only the Zen 5 TLB patch does nothing elsewhere, because
it reads a value only Zen 5 reports.

`linux-xcyos-zen` does **not** run on anything older than Zen 4: it uses
instructions the others do not have.

What is tested and what is not: `linux-xcyos` boots in the virtual machines of
the xcyOS lab. `linux-xcyos-zen` is built but waits for its first boot, which
needs real Zen 4 or Zen 5 hardware. How much the tuning is worth has not been
measured, so the choice follows the design, not a benchmark.

## Runtime settings: xcyos-kernel-tuning

A kernel is half of it; a few settings are made at runtime.
[`srcpkgs/xcyos-kernel-tuning`](srcpkgs/xcyos-kernel-tuning) is a package
of two plain files for stock Void, with no program, no service and
nothing of xcyOS in it (xcyOS has the same values in its own
defaults):

| file | what it sets |
|---|---|
| `/usr/lib/sysctl.d/60-xcyos-kernel.conf` | latency (NMI watchdog off, autogroup, split-lock slowdown off), memory for swap on zram (swappiness, page-cluster, cache pressure, dirty limits, map count), network (cake, BBR, TCP Fast Open), each with its reason in the file |
| `/usr/lib/udev/rules.d/60-xcyos-kernel-iosched.rules` | ADIOS on NVMe and flash, BFQ on rotating disks |

Its [README](srcpkgs/xcyos-kernel-tuning/files/README.md) also shows how
to run a sched_ext scheduler with Void's own `scx` and `scx-loader`
packages, and lists what the package leaves alone on purpose: real-time
priority for compositors, the GPU's power level, the V-Cache mode, CPU
energy preference. Each of those either risks a frozen machine or costs
power for no measured gain.

## Building it

On a Void machine with the xcyOS source tree, `oxcy` does the whole build:

```sh
oxcy sync kernel --locked    # exactly the inputs of upstream.env, every sha256 checked
oxcy build                   # xbps-src, both kernels
```

`oxcy sync kernel` without `--locked` resolves the newest source, applies every
patch for real and writes a new `upstream.env`.

The settings package is a plain xbps-src template. In a
[void-packages](https://github.com/void-linux/void-packages) checkout:

```sh
cp -r srcpkgs/xcyos-kernel-tuning /path/to/void-packages/srcpkgs/
cd /path/to/void-packages
./xbps-src pkg xcyos-kernel-tuning
```

## Experiments

An experiment is a branch: a change to `xcyos-tweaks.cfg`, a patch in
`files/patches/` with its line in `patchsets.list`, a compiler flag in
the template, or a value in the tuning package. A change is kept on a
measurement, before and after, on the same machine (`oxcy bench`, and the
suite in `/usr/share/xcyos/perf` on an installed xcyOS), never on
expectation. Candidates that are open: an AutoFDO profile, `linux-xcyos-zen`
against `linux-xcyos` on Zen 4 and Zen 5, the deferred Omarchy series once
they have upstream review. [docs/IDEAS.md](docs/IDEAS.md) holds the rest, each
with its verdict.

## Licence

The recipe (templates, configuration fragment, settings) is
BSD-2-Clause, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The kernel and
every patch to it are GPL-2.0-only, as Linux is, see
[LICENSE-GPL-2.0](LICENSE-GPL-2.0); each patch keeps its authors' copyright.
The drawings are GPL-3.0-or-later.
