# Prospectus: the kernel and a Void-native runtime, checked

> This page describes the earlier 7.3.9-xcyos_2 recipe; its `xcy` commands are
> now `oxcy`. The current recipe is in [`recipe/`](../recipe).

Where this kernel could go next, for any mix of Intel, AMD and NVIDIA
hardware and any Wayland compositor, using only what stock Void Linux
has (runit, eudev, sysctl.d, cgroup v2, Void's own packages).

This is a reviewed list, not a promise. Every idea was checked against
the configuration the 7.3.9 package was built with
([`config/`](../config)) and against Void, and has a verdict:

* **in**: already in the kernel or the tuning package
* **measure**: plausible; goes in only on a before and after measurement
* **no**: rejected, with the reason

The rule for all of it: a value is kept on a measurement on a real
machine, never on expectation.

## 1. Kernel configuration

| idea | verdict | note |
|---|---|---|
| clang, ThinLTO, `-O3`, `dkms-clang.patch` | in | |
| BORE, with sched_ext and BTF for BPF schedulers | in | |
| Full preemption, switchable (`PREEMPT_DYNAMIC`), 1000 Hz, high-resolution timers, `NO_HZ_IDLE`, lazy RCU | in | full is already the default; nothing has to set it at boot |
| Intel HFI and preferred cores (`INTEL_HFI_THERMAL`, `SCHED_MC_PRIO`) | in | asserted by the build since revision 2 |
| amd-pstate in active mode, 3D V-Cache driver | in | |
| `SYNC_FILE`, the DRM scheduler | in | the DRM scheduler is a module the GPU drivers pull in |
| DMA-BUF heaps (system and CMA) | in | since revision 2 |
| `HMM_MIRROR`, `ZONE_DEVICE`, PASID, ATS | in | what NVIDIA's modules need |
| Multi-gen LRU, THP `madvise`, zram with zstd and lz4, zram writeback | in | zram is built in, not a module; that changes nothing for its use |
| NTSYNC, io_uring, BBR, ADIOS | in | |
| `INIT_ON_ALLOC_DEFAULT_ON`, `BPF_JIT_ALWAYS_ON` | in | Void's defaults, kept. Zeroing every allocation is hardening with a cost, not a free one: a candidate to measure |
| "x86-64-v3 as the baseline of the distributed package" | no | the standard package is the x86-64 baseline and runs everywhere; v3 is a second build. Making v3 the only build would lock out older CPUs for an unmeasured gain |
| `XBPS_OPT_NATIVE=1` for a local `-march=native` build | measure | the recipe already has per-CPU builds (v3, znver5); a native switch for local builders is small to add |
| `CONFIG_DRM_LEASE` | no | no such option: DRM leases are part of the DRM core |
| `CONFIG_CMA_SIZE_MBYTES=256` | measure | reserves 256 MiB of RAM on every machine for the CMA heap; today it is 0 and the heap allocates on demand |
| `CONFIG_ZRAM_DEF_COMP_LZ4`, `CONFIG_ZRAM_MEMORY_TRACKING` | no | the algorithm is chosen at runtime; memory tracking is a debugging aid |
| `CONFIG_NET_SCH_FQ=y`, `DEFAULT_FQ` | no | fq is available as a module; the tuning package uses cake, which also isolates flows |
| `INPUT_EVBUG`, `IRQSOFF_TRACER` off | in | already off |
| BBRv3 | no | not upstream; it would be an out-of-tree patch set to carry |
| Retpoline and other mitigations off at build time | no | they are a boot-time choice of the machine's owner (`mitigations=`), not something a distributed kernel removes |

## 2. Runtime, with stock Void only

### In the tuning package (`xcyos-kernel-tuning`)

sysctl: NMI watchdog off, autogroup, split-lock slowdown off, swappiness
100 and page-cluster 0 for swap on zram, cache pressure, dirty limits,
map count, cake and BBR. udev: ADIOS on flash, BFQ on rotating disks,
whole disks only. sched_ext: Void's `scx` and `scx-loader` packages and
their runit service, documented, nothing of ours.

### To measure before they go in

| idea | what has to be shown |
|---|---|
| `vm.compaction_proactiveness = 0` | fewer latency spikes without more allocation stalls on long uptimes |
| `vm.watermark_boost_factor = 0`, `vm.watermark_scale_factor = 125 to 150` | smoother reclaim under memory pressure, on 16 GB and on 64 GB |
| MGLRU `min_ttl_ms` | it protects the working set by invoking the OOM killer sooner; 1000 ms may kill programs a machine with little RAM could have kept |
| Two zram devices (lz4 first, zstd behind) | lower fault latency than one zstd device at the same memory saved; Void's `zramen` sets up one |
| `scx_lavd` against BORE | frame times and input latency in games and under a parallel build |
| USB HID autosuspend off | most keyboards and mice never autosuspend anyway |
| `tsc=nowatchdog`, `skew_tick=1`, `iommu=pt` on the command line | each on its own; they are the owner's boot choices, documented, not shipped |
| ananicy-cpp, irqbalance beside BORE or an scx scheduler | that they help and do not fight the scheduler's own choices |

### Rejected

| idea | why |
|---|---|
| Real-time priority for the compositor, or `rtprio 85` for a whole user group | a compositor or any program of that group spinning at a real-time priority freezes the machine. The reasoning "below the kernel's IRQ threads at 90 to 99" is wrong: threaded IRQs run at 50, so 85 is above them. rtkit and seatd already give a compositor's page-flip thread what it needs |
| A `wayland.slice` cgroup made at boot, pinned to the fast cores | nothing puts a compositor into it: on Void the session's cgroups belong to elogind or seatd. `cpu_capacity` does not exist in sysfs on x86, so the detection finds nothing. Pinning a compositor to a cpuset takes the choice away from a scheduler that already prefers the fast cores |
| Writing `full` to `/sys/kernel/debug/sched/preempt` at boot | full is the built-in default |
| GPU power level forced high, or GPU runtime power management switched off for every display device | higher idle power and fan noise on desktops; on a laptop with two GPUs it keeps the second one awake and drains the battery |
| GPU and V-Cache sysfs files handed to a user group by udev | lets every session user change hardware power state; a tool that asks for privilege is the place for it |
| 3D V-Cache mode `cache` by default | frequency is the firmware's default; which is better depends on the program. A switch, not a default |
| CPU energy preference and PCIe power saving from udev on AC and battery events | this is the job of the power tool the machine already runs (tlp, power-profiles-daemon); two writers fight |
| BFQ on flash | ADIOS is the low-latency choice there; BFQ is for rotating disks |
| `mitigations=auto,nosmt` as a recommended boot parameter | `nosmt` switches off SMT: half the threads of every CPU are gone |
| A daemon that swaps schedulers per workload | `scx_lavd` and `scx_bpfland` adapt by themselves; each swap stalls the system for a moment |
| An own runit service for `scx_lavd` | Void's `scx-loader` already is one |
| eBPF LSM in place of AppArmor, KSM toggling, IRQ pinning by hand, telemetry | either a security model change with no measured gain, or what irqbalance and the kernel already do |
| "Boot in under 3 seconds with LUKS2", frame pacing under 2 ms as acceptance criteria | unlocking LUKS2 alone is designed to take about a second or more; a target has to be measured on a named machine first |

## 3. How an idea gets in

1. One change at a time, on a branch.
2. Measured before and after on the same machine and the same workload,
   with the noise of two runs of the same state known (`xcy bench`, the
   suite in `/usr/share/xcyos/perf` on xcyOS, or the scripts of that
   suite on stock Void).
3. Kept when the gain is larger than the noise and nothing else got
   worse; the numbers go into the commit.
4. For a kernel option: added to `xcyos-tweaks.cfg` with its reason, and
   to the list the build asserts if losing it silently would matter.

## 4. Open work, in order

1. A boot test of the kernel on an installed stock Void, and a DKMS
   build (the NVIDIA driver) there.
2. A signed package repository as the release, so a Void system adds one
   line and verifies what it installs.
3. Measurements of the "to measure" list above, starting with the
   reclaim sysctls and `scx_lavd` against BORE.
4. A musl build.
5. An AutoFDO profile; the znver5 build against the standard one on
   Zen 5; a Zen 4 build.
