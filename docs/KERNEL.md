# The xcyOS kernel

> This page describes the earlier 7.3.9-xcyos_2 recipe; its `xcy` commands are
> now `oxcy`. The current recipe is in [`recipe/`](../recipe).

`xcyos-kernel` is the CachyOS kernel tree built for Void with Void's own
`xbps-src`: DKMS, dracut and `vkpurge` work as with any Void kernel. This
page says what goes into it, where each part is decided, and how a new
kernel release gets in without anyone editing files by hand.

## What it is made of

| Layer | Where it is decided | Brought in by |
|---|---|---|
| Linux stable + the CachyOS base (ADIOS, AMD P-state fixes, the CPU menu, `-O3`) | the newest `cachyos-<version>-<n>` release of CachyOS/linux for kernel.org's stable version | `xcy sync kernel` |
| BORE scheduler, `dkms-clang.patch` | CachyOS/kernel-patches, the series directory | `xcy sync kernel`; either one failing to apply stops the sync |
| Reviewed patches of other kernels | `xcyos-kernel/files/patchsets.list` | `xcy sync kernel`; one failing to apply is left out |
| Seed configuration | Void's `linux7.3` dotconfig | `xcy bootstrap` |
| xcyOS policy | `xcyos-kernel/files/xcyos-tweaks.cfg` (every group has its reason beside it) | the template's `do_configure`, which then asserts the symbols that matter |
| Compiler | clang, ThinLTO, `-O3`, tuned for Zen 5 on the x86-64 baseline | the template |
| AutoFDO profile, when there is one | `xcyos-kernel/files/autofdo/<package>.afdo` | the template |

Flavors are generated from the base template (`xcy flavor new NAME`) and
share its files: `xcyos-kernel-znver5` is the same kernel with
`-march=znver5`, for Zen 5 only.

## A new kernel release

```bash
xcy sync kernel --check     # exit 2: upstream has a newer kernel
xcy sync kernel             # resolve, fetch, stage, gate, write upstream.env
xcy build                   # xbps-src, in the Void build host
xcy lab cycle               # every scenario on an ISO with the new kernel
```

`xcy sync kernel` applies every patch for real to the exact tarball that
will be built before it writes anything the build reads. The tarball's
SHA-256 becomes the template's checksum.

## Patches of other kernels

`files/patchsets.list` is a review, one line a patch:

```text
source omarchy omacom/omarchy-pkgs <40-digit commit> pkgbuilds/linux-omarchy master
take   omarchy 0220-x86-amd-zen5-tlb-sizes.patch <sha256>  # why
defer  omarchy 0302-btrfs-zstd-decompress-direct-to-page.patch  # what is missing
skip   omarchy 0110-bore-7.0.1.patch  # why never
```

* A source is pinned to a commit. A taken patch is fetched from that
  commit and must have the recorded SHA-256, or the sync stops.
* Taken patches are staged as `x-<source>-<name>` so they apply after the
  CachyOS pair.
* A taken patch that the new tree already has (upstream merged it) or
  that no longer applies is left out of that kernel, said in the sync's
  output and written to `upstream.env` (`_XCYOS_EXTRA_DROPPED`). It never
  stops a kernel bump: an extra must not hold back a security update.
* `xcy sync kernel --review` compares each source with its branch today:
  patches nobody has given a verdict (`NEW`), reviewed patches upstream
  dropped (`GONE`), taken patches whose content changed (`CHANGED`). It
  writes nothing and exits 2 when there is something to look at.

The rule for a verdict: **take** what was read line by line and is plain
to judge (a device id, a quirk for named hardware, a fix on a path that
already failed). **Defer** anything in the data path (filesystems,
compression), the scheduler or memory management that comes without a
description or an upstream review to lean on, and anything that needs
hardware the lab does not have. **Skip** what another layer already
brings (BORE, ADIOS), what is for one laptop model, and what is a
distribution's own policy.

To move to a newer commit of a source: change the commit on the `source`
line, run `xcy sync kernel --review`, give every `NEW` patch a verdict,
and update the SHA-256 of every `CHANGED` one after reading its diff.

First review, 2026-12-10, linux-omarchy 7.3.6-17 at `84ae45a` against
`cachyos-7.3.8-1`: 134 patches, 5 taken, 39 deferred, 90 skipped (25 of
those because the CachyOS tree already has them).

## sched_ext

The kernel has `CONFIG_SCHED_CLASS_EXT` and the BTF it needs. BORE is the
default scheduler; a sched_ext scheduler takes over while it runs:

```bash
sudo xcy scx on                 # scx_lavd, mode auto, at every boot
sudo xcy scx on bpfland gaming
xcy scx                         # who is scheduling
sudo xcy scx off                # BORE again
```

`on` installs Void's `scx` and `scx-loader`, writes
`/etc/scx_loader/config.toml` and enables the `scx-loader` runit service.

## AutoFDO

A kernel built with a sample profile of real use is laid out for that
use. The recipe supports it; the profile has to come from the machine it
is for.

1. `touch xcyos-packages/srcpkgs/xcyos-kernel/files/autofdo/collect`,
   then `xcy build`: a kernel that can be profiled.
2. Boot it and record while doing what the kernel should be good at
   (a game, a compile). On Zen 4 and Zen 5:
   `perf record --pfm-events RETIRED_TAKEN_BRANCH_INSTRUCTIONS:k -a -N -b -c 500009 -o perf.data -- sleep 600`
3. `llvm-profgen --kernel --binary=/usr/lib/debug/boot/vmlinux-<version> --perfdata=perf.data -o xcyos-kernel.afdo`
   (the `vmlinux` is in the `xcyos-kernel-dbg` package).
4. Put the profile at `files/autofdo/xcyos-kernel.afdo`, remove
   `collect`, `xcy build --bump-rev`.

A profile is tied to the kernel version it was recorded on; after a
kernel bump an old profile still helps but less, and is recorded again
when it matters. Steps 2 and 3 have not been run on real hardware yet.

## Build time

Measured in the lab VM (16 CPUs), xcyos-kernel 7.3.8_2 with BTF, cold:
18 minutes. Compiling 16,700 files: 12 min. LTO link of `vmlinux` and
its BTF: 1.5 min. Module links and their BTF: 2 min. Splitting debug
info, compressing modules, packaging: 2.5 min.

A compiler cache cuts the part that repeats, and does not change what is
built:

* **ccache.** `xcy bootstrap` writes `XBPS_CCACHE=yes` (and
  `XBPS_MAKEJOBS`) to void-packages' `etc/conf`; the template then runs
  clang behind ccache (`_xcyos_make`), with the cache in
  `hostdir/ccache`. It answers for every file whose preprocessed source
  and compiler are the same as before: nearly all of them after a policy
  change or a new patch, most of them after a point release. The flavors
  do not share entries (another `-march`).

Measured on `xcyos-kernel-v3` (2026-12-10, same VM), sync and packaging
included:

| Build | Time | Compiling |
|---|---|---|
| no cache | 18 min | 12 min |
| first build with the cache (it is being filled) | 25 min | 16.5 min |
| the same kernel again, from the cache | 8 min | 2.5 min |

So a kernel that is built once pays seven minutes, and every build after
it saves ten. What is left in a cached build is the LTO link of `vmlinux`
with its BTF (1.5 min), the module links (1.5 min) and packaging (2 min);
the LTO links are not cached (the 7.3 Makefile gives lld no cache
directory).

## Not in the kernel, and why

* `NO_HZ_FULL`, transparent hugepages `always`: stutter on a desktop.
* No tracing (`FTRACE`, `KPROBES` off): breaks perf and bpftrace.
* `localmodconfig`: right for one machine, wrong for a distribution.
* `mitigations=off`, `tsc=reliable`, `pcie_aspm.policy=performance` as
  defaults.
* The PDS/BMQ schedulers of Zen and Liquorix: they replace the scheduler
  core that BORE and sched_ext build on.
