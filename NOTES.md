# on7xelte Halium 9 port notes

Branch: `halium-9.0-on7xelte` in each modified project. Base: Halium 9 / LineageOS 16.
Stage 1 is complete. Stage 2 (kernel config) is complete except for the USB
decision below; Stage 3 has not started.

## Stage 1: manifest and BSP precedence (done)

- `halium/.repo/local_manifests/on7xelte.xml` selects 11 `lineage-16.0` projects; the user synced them.
- Device commit `1271177` lists the five on7xelte BSP copies before the common inherit, so the device `libfimg`, `libhdmi`, `libhwcutils`, `libion_exynos` and `libmpp` win the Android first-source rule.
- Verified: the LineageOS 16 copy rules select the device blobs and change no other `system/lib` destination.
- Unknown: runtime correctness of those blobs; no public test result shows where the 2021 halium-exynos Pie port stopped.
- Patches: `~/on7xelte/patches/android_device_samsung_on7xelte/`.

## Stage 2: kernel config (done)

- Baseline: Halium 9 checker on the Pie `lineage_on7xelte_defconfig` reported
  153 errors. Log: `.repo/logs/checker-before-20261203.log`.
- Kernel commit `42fa6d14` adds
  `arch/arm64/configs/lineage_on7xelte_halium.fragment`; commit `a661b92f`
  drops the three `USB_CONFIGFS*` lines (see USB section).
  Patches: `~/on7xelte/patches/android_kernel_samsung_exynos7870/`
  (two patches, `985cbd7f..a661b92f`).
- Merge + `olddefconfig` run in Docker with the aarch64-linux-android-4.9
  toolchain. Logs: `.repo/logs/kernel-olddefconfig-20261203.log` and
  `.repo/logs/kernel-olddefconfig-usb-20261203.log`.
  Final config snapshot: `.repo/logs/kernel-config-after-usb-20261203`.
- Fragment verification (40 entries after the USB drop): every value survived
  exactly. `CONFIG_FW_LOADER_USER_HELPER` was initially re-enabled because
  `CONFIG_FW_LOADER_USER_HELPER_FALLBACK=y` selects it; commit `42fa6d14`
  also sets `# CONFIG_FW_LOADER_USER_HELPER_FALLBACK is not set`. The hidden
  `USER_HELPER` bool does not appear in `.config`, which means `n`; the
  fallback is explicitly off. This is the only verifier "drop" and it is
  intended.
- Checker after the USB drop: 107 errors (105 before the drop; the +2 lines
  are the intentionally disabled `USB_CONFIGFS_RNDIS`). Log:
  `.repo/logs/checker-after-usb-20261203.log`.
  - Error count fell by 46 from baseline (153 -> 107); fixed options:
    SYSVIPC, FHANDLE, USER_NS, CGROUP_DEVICE, CPUSETS,
    BLK_CGROUP, CGROUP_PERF, CGROUP_NET_CLASSID, DEVPTS_MULTIPLE_INSTANCES,
    DEVTMPFS_MOUNT, VT/VT_CONSOLE, AppArmor + DEFAULT_SECURITY_APPARMOR,
    SECURITY_PATH, SELINUX_DISABLE, SELINUX default off,
    ANDROID_PARANOID_NETWORK off, KEYS_DEBUG_PROC_KEYS off, RT_GROUP_SCHED off,
    VETH, BRIDGE, NETLABEL, AUTOFS4_FS, FANOTIFY(+ACCESS),
    EXT4_FS_POSIX_ACL, SQUASHFS(+XATTR,XZ), plus disabling
    FRAMEBUFFER_CONSOLE/SPEAKUP/VT_HW_CONSOLE_BINDING/CONSOLE_TRANSLATIONS.
  - Remaining are deliberately deferred or not applicable (below).

### Remaining checker errors and classification

- Deferred to the second fragment (48): 28 `NETFILTER_*`/`NF_CONNTRACK_ZONES`,
  12 `IP6_NF_*`, 6 `BT_*`, 2 `CIFS_*`. Needed later for USB tethering,
  container NAT, IPv6 and Bluetooth. Not needed for first boot.
- Legacy-name false positives (3): `CGROUP_MEM_RES_CTLR`,
  `..._SWAP`, `..._KMEM` do not exist in 3.18; their real symbols
  `MEMCG`, `MEMCG_SWAP`, `MEMCG_KMEM` are all `y`.
- Mutually exclusive LSM entries (10): `SECURITY_SMACK/TOMOYO/YAMA`,
  `DEFAULT_SECURITY_SMACK/TOMOYO/YAMA`, `YAMA_STACKED` and the 4 TOMOYO
  value lines. AppArmor is the one selected LSM; these cannot coexist.
- Symbols absent from this 3.18 tree (3): `SECURITY_APPARMOR_UNCONFINED_INIT`,
  `SECURITY_APPARMOR_STATS`, `SECURITY_TOMOYO_OMIT_USERSPACE_LOADER`.
- x86/arm32-only (4): `RTC_DRV_CMOS`, `DEBUG_RODATA`, `STRICT_DEVMEM`,
  `ARM_UNWIND`.
- `FW_LOADER_USER_HELPER`: correctly off, but hidden and therefore absent
  from `.config`; the checker reads absent as "not set".
- `USB_CONFIGFS_RNDIS` (2 error lines): configfs is intentionally off; the
  Samsung android_usb composite provides RNDIS. Checker false positive for
  this device (see USB section).
- Not yet enabled, no boot impact (rest): `CC_STACKPROTECTOR`,
  `CORE_DUMP_DEFAULT_ELF_HEADERS`, `DNS_RESOLVER`, `ECRYPT_FS_MESSAGING`,
  `ENCRYPTED_KEYS`, `EVM`, `SUSPEND_TIME`, `SYN_COOKIES`,
  `CGROUP_SCHEDTUNE`, `SCHED_TUNE`, `NETPRIO_CGROUP`, `NET_CLS_CGROUP`,
  and the three `SQUASHFS_*` tuning options.

### Second-fragment TODO (after first successful boot)

- [ ] `NETFILTER_*` xt matches/targets + `NF_CONNTRACK_ZONES`,
      `NETFILTER_TPROXY`, `NETFILTER_NETLINK_ACCT`: container NAT/firewall
      and USB tethering.
- [ ] `IP6_NF_*`: IPv6 firewalling/NAT for the container.
- [ ] `SYN_COOKIES`, `NET_CLS_CGROUP`: network hardening/classification.
- [ ] `BT_RFCOMM`, `BT_BNEP*`, `BT_HCIVHCI`: Bluetooth PAN/tethering.
- [ ] `CIFS_UPCALL`, `CIFS_DFS_UPCALL`: only if network shares are needed.
- [ ] Re-run the checker and record what remains.

### USB: USB_CONFIGFS vs Samsung USB_G_ANDROID (decided: configfs dropped)

- The halium-exynos kernel `halium-9.0` `on7xelte_defconfig`
  (`halium-exynos/android_kernel_samsung_exynos7870`) keeps
  `CONFIG_USB_G_ANDROID=y` and `CONFIG_USB_ANDROID_SAMSUNG_COMPOSITE=y`,
  and has `# CONFIG_USB_CONFIGFS is not set`.
- Halium's initramfs (`halium/initramfs-tools-halium`, branch `halium`,
  `scripts/panic/telnet`) checks `/sys/class/android_usb/android0` first and
  uses the legacy android_usb gadget if present; only otherwise does it use
  configfs. This kernel always exposes android_usb, so configfs is never used
  at boot.
- Device `init.samsungexynos7870.usb.rc` only writes the legacy
  `/sys/class/android_usb/android0` interface; it never touches configfs.
- RNDIS/FFS come from source, not from configfs: `drivers/usb/gadget/android.c`
  unconditionally `#include`s `../function/f_fs.c`, `../function/f_adb.c`,
  `../function/f_rndis.c`, `../function/rndis.c` and `u_ether.c`
  (`#define USB_ETH_RNDIS y`). `USB_G_ANDROID` selects `USB_LIBCOMPOSITE` and
  `USB_ANDROID_SAMSUNG_COMPOSITE` switches in the Samsung composite.
  `USB_F_RNDIS`/`USB_F_FS` are separate tristates used by other gadget
  drivers and are not required here.
- Final `.config`: `USB_GADGET=y`, `USB_G_ANDROID=y`,
  `USB_ANDROID_SAMSUNG_COMPOSITE=y`, `USB_LIBCOMPOSITE=y`, and
  `# CONFIG_USB_CONFIGFS is not set`.
- Commit `a661b92f` drops `USB_CONFIGFS`, `USB_CONFIGFS_RNDIS` and
  `USB_CONFIGFS_F_FS` to match the reference and avoid two gadgets competing
  for the same UDC.

## Stage 3: build wiring (prepared, builds run by user)

- Kernel commit `90771a28` adds
  `arch/arm64/configs/lineage_on7xelte_halium_defconfig`, generated with
  `savedefconfig` from the verified merged config. Regenerating `.config`
  from it is byte-identical to `kernel-config-after-usb-20261203`.
- Device commit `25f0313`:
  - `TARGET_KERNEL_CONFIG := lineage_on7xelte_halium_defconfig` (no
    `TARGET_KERNEL_ADDITIONAL_CONFIG` exists in this build system).
  - `BOOT_RAMDISK_SEANDROIDENFORCE := true`, matching the unconditional
    SEANDROIDENFORCE trailer in `hardware/samsung/mkbootimg.mk`.
- Boot parameters already present: base `0x10000000`, page size 2048,
  kernel/ramdisk/tags offsets `0x00008000`/`0x01000000`/`0x00000100`,
  `BOARD_KERNEL_SEPARATED_DT=true` with `dtbhtoolExynos`.
- Cmdline: neither this tree nor the halium-exynos `lineage-16.0` device
  tree sets `BOARD_KERNEL_CMDLINE`, so halium-boot.img has an empty cmdline
  and Samsung's bootloader supplies its own. No `selinux=1` /
  `androidboot.selinux=enforcing` is present, so the kernel stays on
  AppArmor. If a console is wanted for debugging, add
  `console=tty0` as a deliberate device change; not added now.
- Builds are not run by the agent: commands are given to the user, one
  block per step, logging under `.repo/logs/`.

### SELinux note (Stage 3 checklist)

- This kernel is built with `CONFIG_SECURITY_SELINUX=y` but
  `CONFIG_SECURITY_SELINUX_BOOTPARAM_VALUE=0` and
  `CONFIG_DEFAULT_SECURITY="apparmor"`: SELinux is **off by default**.
- The Stage 3 boot cmdline must be checked against this. Do not pass
  `androidboot.selinux=enforcing` / `selinux=1` / a `SECURITY_SELINUX`
  default override unless deliberately re-enabling SELinux; the UBports host
  expects AppArmor.
