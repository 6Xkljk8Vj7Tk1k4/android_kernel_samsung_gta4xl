# Linux 4.19 for the Samsung Galaxy Tab S6 Lite (`gta4xl`)

Kernel for the Galaxy Tab S6 Lite LTE (SM-P615, `gta4xl`, Exynos 9611):
Linux 4.19.325 with the Civil Infrastructure Platform's 4.19 stable backports
(`linux-4.19.y-st`, release `st21`; `uname -r` reports
`4.19.325-st21-g<commit>`).

Samsung's own kernel for this SoC is 4.14, a series that no longer receives
stable updates. This kernel is Samsung's 4.19 tree for the Exynos 850 as
LineageOS maintains it for Android 17
([android_kernel_samsung_exynos850](https://github.com/LineageOS/android_kernel_samsung_exynos850),
`lineage-24.0`), with the tablet's board support taken from Samsung's 4.14
kernel for the SM-P615 and adapted to 4.19.

It is the kernel of an unofficial LineageOS 24.0 (Android 17) build for the
tablet. The ROM side (build environment, device patches, the on-device test,
the CVE tooling) is in
[lineageos-24.0-gta4xl-builder](https://github.com/6Xkljk8Vj7Tk1k4/lineageos-24.0-gta4xl-builder).

Branches:

- `gta4xl-4.19`: this kernel.
- `gta4xl-24.0`: the previous 4.14 kernel, archived and not maintained.

Only `exynos9611-gta4xl_defconfig` is supported. The Exynos 850 boards of the
base tree do not build from this branch (the tablet's battery and sensor hub
drivers replace theirs), and the Wi-Fi-only model (`gta4xlwifi`) is not
supported.

## Status

Tested on an SM-P615 with LineageOS 24.0 (Android 17), with the builder
repository's on-device test and by hand.

| Area | State |
|---|---|
| Boot, UFS with inline encryption, SD card | works |
| Display, touch, S Pen, keys, cover sensors, grip sensors | works |
| GPU (Mali, `bv_r38p1`) | works |
| Wi-Fi, Bluetooth | works |
| Audio: speakers, microphone | works (wired headset and Bluetooth audio not verified) |
| Cameras: front and rear, photo and 1080p30 video | works |
| Video: hardware decode; encoders AVC, HEVC, VP9, VP8, MPEG-4, H.263 | works |
| Sensors: rotation, light and the rest of the sensor hub | works |
| Modem | registers on LTE and carries mobile data; calls and SMS not tested |
| GNSS | the receiver starts and reports satellites; a position fix not tested |
| Charging | works from USB, also with the tablet off; AFC and USB PD chargers not tested |
| Suspend and resume, wake-up by power key, alarm and Wi-Fi | works |
| CPU idle: cluster power-down, SICD | works |
| Thermal throttling of CPU, GPU and ISP, CPU hotplug | works, same steps as on 4.14 |
| Restart, restart to recovery, power-off, restart after a panic | works |
| USB: adb, MTP, PTP, RNDIS tethering, MIDI | works |
| Wi-Fi hotspot | starts on `wlan1` and Android sets up forwarding (the chip is either a client or an access point, so the client is off meanwhile) |

Known gaps:

- No NCM gadget function (`f_ncm.c` does not compile on this tree); USB
  tethering uses RNDIS.
- No ramoops device and no `/dev/pmsg0`: the RAM log described below owns the
  pstore zones. Android therefore reports `reboot` instead of `kernel_panic`
  as the boot reason after a panic.
- binderfs has no `features` directory (extended errors, one-way spam
  detection).
- The voice-trigger DSP is not bound; no FM radio.
- `CONFIG_JUMP_LABEL` has to stay off: static keys do not flip on this tree,
  and netd's BPF start-up test then aborts.
- Mali CVE-2024-0671 is open: its fix exists only in driver releases newer
  than any public source drop.
- CVE-2022-50445 is open: a soft lockup through inbound ESP on an app's own
  IPsec association; its fix is a rework of the receive path.
- Rarely, a `tz_worker_thread` enters the secure world in a loop (the secure
  OS keeps its request mask at one core) and keeps that core busy until the
  core is taken offline and online again or the tablet restarts. The TEE
  driver reports a run longer than 10 s with its state in
  `/sys/module/tzdev/parameters/worker_diag`.

## What is in the branch

1. **The port**: one commit per area (device trees, platform support, power,
   storage and PHYs, TEE, display, media, audio, modem and GNSS, input and
   sensors, RAM log, configuration).
2. **Fixes to the tree**, each a commit with its reasoning: performance (see
   below), CPU hotplug with cluster power-down, thermal limits for the v1 TMU
   driver, suspend and power modes of the 9610, reset reasons for this
   bootloader, dw_mmc and devfreq bindings, `kthread_unpark()`.
3. **Hardening**: Shadow Call Stack and CFI, including the interworking with
   the prebuilt camera code; a KASLR seed made by the kernel itself.
4. **Security fixes**: upstream fixes with their original authors and an
   upstream reference in each commit, and fixes for vendor code.
5. **CIP's `linux-4.19.y-st`**, merged. The merge commit lists what was
   adapted and what was left out, and why.

### Where the code comes from

The tablet's bootloader, its secure OS and its closed Android components
(hwcomposer, camera HAL, RIL, sensor HAL, audio DSP firmware) fix many
interfaces. Where they do, the driver is the one of the tablet's 4.14 kernel,
adapted to 4.19; elsewhere it is the base tree's.

| Area | Source | Why |
|---|---|---|
| Device trees | 4.14, unchanged | the bootloader and vendor code know them; DTB and DTBO are byte-identical to the 4.14 build |
| cal-if, ACPM with its plug-in firmware, PMU, TMU, reboot, suspend and power modes | 4.14 | formats of the firmware the bootloader loads; this SoC's PMU |
| UFS host glue, FMP, secure RPMB, USB DRD PHY, MIPI D-PHY | 4.14 | bindings and calibration of this SoC |
| S2MPU09 PMIC, SM5713 (MUIC, USB PD, charger, fuel gauge), battery | 4.14 | no driver in the base tree |
| Display (dpu20), panel, bus traffic shaper | 4.14 | hwcomposer ioctls |
| Camera (fimc-is2), GDC | 4.14 | camera HAL and ISP library ABI |
| Audio (ABOX v1, RT5665, TAS2562) | 4.14 | the base tree has ABOX v2/v3 only |
| Modem, AP-CP mailbox, GNSS interface | 4.14 | RIL and GNSS daemons |
| Touch, S Pen, hall and grip sensors, sensor hub | 4.14 | no driver in the base tree; sensor HAL |
| TEE driver (tzdev) | 4.14 | the TEEGRIS version this bootloader starts |
| Video codec (MFC), scaler, JPEG, GPU, Wi-Fi/BT (SCSC), ION | base tree | same driver generation; fixes added |
| Everything else (core kernel, networking, filesystems, Android common) | base tree | |

## Security

kernel.org's 4.19 series ends with 4.19.325; CIP continues it with
backports, which this branch merges. That covers the generic kernel as far as
CIP backports it. Fixes for the vendor drivers, for Android's additions and
fixes that no 4.19 branch received are added one by one, from the oldest
stable branch that has them or ported by hand (noted in the commit message).

### Hardening

- **Shadow Call Stack**: return addresses are kept on a separate stack that
  x18 points to, out of reach of a stack buffer overflow.
- **CFI** (Clang, with ThinLTO): every indirect call is checked against the
  type of the function it reaches. A mismatch is a `BUG`, and with
  `PANIC_ON_OOPS` a restart. Function type mismatches that CFI would stop at
  are fixed (display power states, the modem's network device, a camera
  task, the arm64 SHA-256 glue); cfg80211's wireless extensions are not
  built (Android uses nl80211).
- **Prebuilt code in the kernel**: the camera driver loads Samsung's camera
  libraries (`fimc_is_lib.bin`, `fimc_is_rta.bin`) and runs them in kernel
  mode. They use x18 as an ordinary register. Every call between them and
  the kernel, in either direction, goes through a stub that gives each side
  its x18 back (`arch/arm64/kernel/blob_x18*`, from the LineageOS Exynos 850
  kernel), exceptions taken in that code restore the kernel's value, and CFI
  does not check calls into it. `CONFIG_BLOB_X18_POISON` enters the
  libraries with an invalid x18, so a crossing without a stub faults at once
  instead of storing return addresses where the library left x18.
- **KASLR**: S-Boot passes no seed, so the kernel makes one before it builds
  its first page tables, from the device tree blob (whose command line holds
  device-unique and per-start values) and the counter
  (`RANDOMIZE_BASE_SEED_FALLBACK`). The image and the linear map are at
  another address at every start. Page table isolation is off (the
  Cortex-A73 and A53 are not affected by Meltdown, and the hypervisor makes
  it expensive), so KASLR protects less against a local attacker than
  against a remote one.
- **Memory**: SLAB freelist randomisation and hardening, slab caches not
  merged, stack variables zero-initialised, allocations zeroed
  (`init_on_alloc`), `HARDENED_USERCOPY`, `STACKPROTECTOR_STRONG`,
  `VMAP_STACK`, `REFCOUNT_FULL`, `DEBUG_LIST`, `BUG_ON_DATA_CORRUPTION`,
  KFENCE.
- **Other**: software PAN, Spectre-v2 branch predictor hardening through the
  firmware, restricted `dmesg`, `BPF_JIT_ALWAYS_ON`, a static usermode
  helper, SYN cookies; no `/dev/mem`, kcore, kexec or debugfs.
- **Removed**: drivers and protocols the tablet does not have. Of the options
  Android asks of a 4.19 kernel (`android-base.config`), 17 are left out on
  purpose: Mobile IPv6, VTI tunnels, PPP with L2TP and PPTP, DCCP connection
  tracking and the connection tracking helpers Android never attaches. The
  two it attaches when tethering starts, FTP and PPTP, are built. Android's
  conditional requirements for arm64 kernels (CFI, Shadow Call Stack) are
  met.
- **Not available**: `FORTIFY_SOURCE` (GCC only in this tree); the Spectre-v4
  and Spectre-BHB mitigations (they need firmware support this bootloader
  does not have).

### Fixes

- **CVE fixes that CIP's branch lacks** (more than 120), among them
  CVE-2024-4610, CVE-2023-26083 and CVE-2025-0427 (Mali; the first two
  exploited in the wild), CVE-2025-38352 (posix CPU timers, exploited on
  Android) and remote ones in IPv4, IPv6, TCP and cfg80211 such as
  CVE-2026-98432. The base tree lacks the Mali, ION and Wi-Fi driver fixes
  although it has the same driver generation.
- **Bugs without a CVE** in vendor code that an app or an access point can
  reach: in Samsung's ION allocator, and in the SCSC Wi-Fi driver's receive
  path (among them an out-of-bounds write an access point could trigger with
  its association response before any keys are exchanged). An app could
  restart the tablet through `/dev/ion` with a full file descriptor table,
  hang it with `DMA_BUF_SET_NAME`, crash it through `/proc/self/reclaim`, and
  freeze system processes with `BINDER_FREEZE` on `/dev/hwbinder`, which
  Android's policy does not cover (the freeze ioctls are accepted on
  `/dev/binder` only); an access point could keep the Wi-Fi driver looping
  while the tablet roams; Samsung's own copy of the cfg80211 multi-BSSID
  parser lacked the fix for CVE-2022-41674.
- **Faults that only 4.19 has** and an app can reach: CVE-2024-26759 (zram
  swap-in without the swap cache races between threads and loses writes),
  CVE-2024-26640 (TCP receive zero-copy mapped page cache pages) and
  CVE-2026-97958 (a netlink loop under RTNL).

Every new kernel CVE is checked against the files this configuration
compiles (the kernel CNA's `vulns.git`; headers through kbuild's `.o.cmd`
lists), for what the network, an app, a browser sandbox and removable media
can reach, including the code this tree carries that is newer than 4.19
(f2fs, FUSE, fscrypt, dma-buf, exFAT). Every CVE that stays open has a
recorded verdict. The tooling and the verdicts are in the builder repository.

Not taken from CIP as they are:

- **f2fs**: this tree's f2fs is much newer than 4.19's, and CIP's f2fs fixes
  are written for the old code. The mainline fixes are ported to this code
  instead, or judged not to apply.
- **USB gadget**: CIP's fix for the race between `gether_disconnect()` and
  `eth_stop()` (upstream `e1eabb072c75`, CVE-2026-31728) does not fit the
  vendor's version of that code, which has its own port. The halt timeout
  fix for `dwc3_gadget_run_stop()` is not applied: the vendor function
  handles that case differently.

## Performance

The kernel runs at EL1 under Samsung's hypervisor, which makes some things
unusually expensive on this board:

- Every write to `TTBR0_EL1`, `TTBR1_EL1` or `CONTEXTIDR_EL1` is trapped
  (about 140 ns on a big core, 180 ns on a little one). The software PAN
  emulation writes two of them on each kernel entry and exit.
  `CONFIG_ARM64_ASID_IN_TTBR0` keeps the ASID in `TTBR0_EL1`, so one write
  carries table and ASID.
- The workaround for Cortex-A73 erratum 858921 makes every clock read of an
  app a system call. `CONFIG_ARM64_ERRATUM_858921_VDSO` does the double read
  in the vDSO.
- The cores have no hardware access flag, so fault-around pages are mapped
  young.
- All UFS interrupts land on CPU0, which sleeps in cluster power-down between
  requests; the host asks for a CPU latency limit while it is active.
- The audit rule count starts at 0, so system calls do not collect names and
  paths.

Measured on the tablet with the same ROM:

| | 4.14 | this branch ¹ | with `gta4xl_fast.config` ¹ |
|---|---|---|---|
| System call (`getppid`), big core | 754 ns | 494 ns | 183 ns |
| Anonymous page fault, big core | 1938 ns | 1353 ns | 1050 ns |
| Cached file page through a mapping | 777 ns | 347 ns | 297 ns |
| Random 4k direct reads | 3178 /s | 4458 /s | 5034 /s |
| Clock read by an app, big / little core | 1446 / 2204 ns | 56 / 76 ns | 56 / 76 ns |
| App cold start, mean of five apps | | 7 % faster | 11 % faster |

¹ Without Shadow Call Stack and CFI. They cost every function call two
shadow stack accesses and every indirect call a type check: opening a file is
7-8 % slower, fork 2-5 % on a big core and 11-13 % on a little one, a context
switch up to 5 %; system calls, page faults, computation and I/O are within
the measurement noise.

The default configuration keeps software PAN and the Spectre-v2 firmware
call on context switch (about 7 µs per process switch on this firmware).
`gta4xl_fast.config` turns both off:

```sh
make exynos9611-gta4xl_defconfig gta4xl_fast.config
```

UI animations are limited by the GPU and the compositor, not by the kernel.

## Building

With the LineageOS build: `TARGET_KERNEL_CONFIG := exynos9611-gta4xl_defconfig`,
`LLVM=1 LLVM_IAS=1`, the ROM's prebuilt clang, image name `Image`, the device
tree's DTB and DTBO lists. The device trees built from this branch are byte
for byte those of the 4.14 kernel.

Standalone, with a distribution's clang and lld (tested with 21.1):

```sh
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- \
     exynos9611-gta4xl_defconfig
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-gnu- \
     -j"$(nproc)" Image dtbs
```

ThinLTO and CFI need clang and lld for the whole build (`LLVM=1`); the link
of `vmlinux` is the longest step. The bootloader ignores the command line of
the boot image, so kernel options go into `CONFIG_CMDLINE`.

## Android side

- `ro.bpf.kver_override=5.10.239` as a product property, as for other
  LineageOS 24.0 devices on 4.14 and 4.19 kernels.
- `$(call soong_config_set_bool,openmax,MAINLINE_FEATURE_IN_SINCE_4_19,true)`
  when the ROM is built with this kernel: the video HAL
  (`libExynosVideoApi`) compiles against the kernel's uapi headers, which
  define the HEVC and VP9 control ids themselves. The codec driver accepts
  Samsung's 4.14 ids as well, so a ROM built for the 4.14 kernel runs on this
  one unchanged.
- No sepolicy changes.
- No kernel module is used; the builder repository's ROM switches module
  loading off once boot has completed (`kernel.modules_disabled`).

## Debugging without a UART

The tablet has no accessible serial port. `CONFIG_GTA4XL_RAMLOG`
(`arch/arm64/kernel/gta4xl_early_ramlog.c`) keeps a log that survives a
restart:

- Every kernel log line also goes into the board's pstore console zone, from
  the first lines of `setup_arch()`. `/proc/gta4xl_last_kmsg` (root) holds the
  end of the previous start, however it ended, and a line in the current log
  says how: `GTA4XL: the start before this one ended: ...`. A 4.14 kernel, for
  instance in a recovery image, shows the same zone as
  `/sys/fs/pstore/console-ramoops-0`.
- `/proc/reset_reason` tells what the bootloader saw: `RPON` restart, `KPON`
  panic.
- A panic in the first two minutes after start, or a start that finds its
  predecessor died in that phase, ends in the recovery, so a kernel that
  cannot come up does not loop. Later a panic restarts Android.
- Test images: `make exynos9611-gta4xl_defconfig gta4xl_test.config` builds
  an image that resets to the recovery after 90 s and on any restart, panic
  or hang, and never suspends. With a recovery that has adb, a kernel can be
  tried from the boot partition and its log collected without touching the
  tablet. `gta4xl_cp=N` resets at checkpoint N of the boot.

## Updating

Once a month:

```sh
git remote add cip https://git.kernel.org/pub/scm/linux/kernel/git/cip/linux-cip.git
git fetch --no-tags cip linux-4.19.y-st
git merge cip/linux-4.19.y-st
```

Then the builder repository's CVE check, for what the merge does not bring.
Two rules for that merge: `fs/f2fs` stays as it is here; and CIP's fixes are
written for plain 4.19, so where Samsung or Android rewrote a function they
can apply cleanly and still be wrong: every hunk that lands in a function
this tree changed is read.

Other fixes go on top as single commits with the upstream reference
(`commit X upstream` or `cherry picked from commit X`). The base tree is
followed by merging `LineageOS/android_kernel_samsung_exynos850`
`lineage-24.0`.

## Credits

Samsung's open source releases for the SM-P615 and the Exynos 850 devices,
the LineageOS maintainers of `android_kernel_samsung_gta4xl` and
`android_kernel_samsung_exynos850`, the Civil Infrastructure Platform for
keeping 4.19 alive, and the kernel CNA for `vulns.git`.
