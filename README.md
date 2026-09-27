# Converting Debian (velvet-os) to Arch Linux ARM in place
### Lenovo N23 Yoga Chromebook — hana/oak board, MT8173 (aarch64)

This guide documents converting a running Debian install (from velvet-os) into
Arch Linux ARM **without reinstalling or repartitioning** — by keeping
Debian's signed kernel, initramfs, and `/boot` untouched, and swapping only
the userland/rootfs.

**Why this works:** ArchLinuxARM's official "oak" image doesn't boot directly
on this board (fails before even reaching initramfs) because depthcharge
can't match its kernel/DTB to this specific board layout, even though hana
and oak share the same MT8173 SoC. velvet-os's Debian kernel already knows
how to boot this exact machine, and Linux keeps kernel↔userspace ABI stable,
so a different distro's userland runs fine on top of it.

**Not covered here:** installing Debian/velvet-os itself. This assumes you
already have a working Debian install on the device.

**Prerequisites:**
- A working Debian (velvet-os) install with `root` access
- Root filesystem on **btrfs**, with `/` as the top-level subvolume (no
  existing `@`/`@rootfs` split) — check with `btrfs subvolume list /`
- A Debian **USB installer/live image** on hand as a rescue/rollback tool
- Nothing worth keeping on the Debian install (this guide assumes a fresh,
  empty install — back up first if that's not the case)

---

## Part 0 — Remove the boot splash screen (optional, do this first)

Doing this *before* converting to Arch means you only need to boot into
Debian's own USB installer once, while the eMMC still has a normal Debian
root — no need to boot the USB again afterward.

This edits the **signed kernel partition's embedded command line**, not a
userland config file — Plymouth/the splash is invoked by the initramfs
based on the `splash` kernel parameter baked into that partition.

1. **Boot the Debian USB installer**, get to a root shell.

2. **Install the vboot tools if missing:**
   ```
   sudo apt update
   sudo apt install vboot-kernel-utils vboot-utils cgpt
   ```

3. **Find your kernel partitions:**
   ```
   sudo cgpt show /dev/mmcblk0
   ```
   Look for the partitions with `Type: ChromeOS kernel` (labeled e.g.
   `KernelA` / `KernelB`). The one with the higher `priority=` and
   `successful=1` is the active one — treat that as read-only/reference.
   Partitions with `Type: Linux data` are your rootfs, **not** kernel
   partitions — don't run `vbutil_kernel` against those.

4. **Verify the active kernel partition parses correctly:**
   ```
   sudo vbutil_kernel --verify /dev/mmcblk0p1 --verbose
   ```
   (adjust `p1` to whichever partition number was the active `ChromeOS
   kernel` from step 3). This should succeed with no errors before
   proceeding.

5. **Extract its current command line:**
   ```
   sudo vbutil_kernel --verify /dev/mmcblk0p1 --verbose 2>&1 | grep -A1 "Kernel config"
   ```
   Copy the full line into a file:
   ```
   sudo nano /tmp/newcmdline
   ```
   Remove **only** the word `splash` — leave `quiet` in place (removing
   `quiet` too will expose the full raw kernel log instead of a clean boot).
   Leave everything else (`cros_secure`, `root=`, `console=`, `KERNEL_HASH=`,
   etc.) exactly as it was.

6. **Back up the inactive kernel slot**, then repack it with the new
   command line (repacking onto the *inactive* slot first means your
   working kernel stays untouched as a fallback):
   ```
   sudo dd if=/dev/mmcblk0p2 of=/root/kernelB_backup.img

   sudo vbutil_kernel --repack /dev/mmcblk0p2 \
     --oldblob /dev/mmcblk0p1 \
     --config /tmp/newcmdline \
     --keyblock /usr/share/vboot/devkeys/kernel.keyblock \
     --signprivate /usr/share/vboot/devkeys/kernel_data_key.vbprivk
   ```
   (`/usr/share/vboot/devkeys/` are the public ChromiumOS dev-mode signing
   keys — standard and safe to use on a dev-mode device. If they're missing,
   `sudo apt install --reinstall vboot-kernel-utils` should restore them.)

7. **Tell depthcharge to try the new slot once:**
   ```
   sudo cgpt add -i 2 -P 15 -T 1 -S 0 /dev/mmcblk0
   ```
   This gives partition 2 higher priority than partition 1, with 1 try and
   `successful=0`. If it boots fine, depthcharge marks it successful and
   keeps using it. If it fails, the try count exhausts and it automatically
   falls back to your untouched original kernel — no manual recovery needed.

8. **Reboot and check:**
   ```
   sudo reboot
   ```

---

## Part 1 — Gather system info

From a shell on the running Debian install:

```
uname -m                    # confirms CPU arch — should be aarch64
cat /proc/cmdline           # check for a subvol=/subvolid= boot param
sudo btrfs subvolume list /
sudo btrfs subvolume show /
```

If `/proc/cmdline` has no `subvol=`/`subvolid=` option, the kernel just
mounts whatever btrfs's *default subvolume* is — which is what makes the
subvolume-switch approach below possible without touching `/boot` or fstab
kernel params.

## Part 2 — Create a new subvolume and extract Arch's rootfs

```
sudo btrfs subvolume create /archroot
cd /archroot
sudo wget http://os.archlinuxarm.org/os/ArchLinuxARM-aarch64-latest.tar.gz
sudo bsdtar -xpf ArchLinuxARM-aarch64-latest.tar.gz --numeric-owner
sudo rm ArchLinuxARM-aarch64-latest.tar.gz
```

`bsdtar` (from `libarchive-tools`) is required over plain `tar` — it
preserves device nodes and xattrs correctly.

## Part 3 — Set up and enter the chroot

```
sudo mount --bind /archroot /archroot      # required — see note below
sudo mount --bind /dev /archroot/dev
sudo mount --bind /dev/pts /archroot/dev/pts
sudo mount -t proc proc /archroot/proc
sudo mount -t sysfs sys /archroot/sys

sudo cp /etc/resolv.conf /archroot/etc/resolv.conf

sudo chroot /archroot /bin/bash
```

**Note on the self-bind-mount:** `mount --bind /archroot /archroot` is easy
to skip but matters — without it, `/archroot` is "just a subvolume", not a
real mount point, and pacman can't determine its filesystem/free space
(`could not determine cachedir mount point` errors result). This is exactly
what `arch-chroot` does automatically that a plain `chroot` does not.

## Part 4 — Keyring and pacman setup

Inside the chroot:

```
pacman-key --init
pacman-key --populate archlinuxarm
```

If your Debian kernel predates 5.13 / lacks `CONFIG_SECURITY_LANDLOCK`,
`pacman -Sy` will fail with:
```
error: restricting filesystem access failed because Landlock is not supported by the kernel!
```
Fix by disabling pacman's sandbox — edit `/etc/pacman.conf`, and under
`[options]` add:
```
DisableSandbox
```
(Needs pacman ≥7.0. If your pacman predates that, you'll need to downgrade
the package instead.)

## Part 5 — Base install

```
pacman -Syu
pacman -S base base-devel sudo nano networkmanager
```

**Do not** let pacman install a `linux`/`linux-aarch64` kernel package if
offered as a dependency — you're intentionally keeping Debian's kernel.
It's harmless to have sitting unused on disk, but unnecessary.

## Part 6 — Basic system configuration (inside chroot)

```
passwd                              # set root password

echo yourhostname > /etc/hostname

nano /etc/locale.gen                # uncomment e.g. en_US.UTF-8 UTF-8
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf

ln -sf /usr/share/zoneinfo/Region/City /etc/localtime

systemctl enable NetworkManager
```

**fstab** — critical, since this subvolume will become `/`:
```
nano /etc/fstab
```
Copy your original Debian fstab entries in, e.g.:
```
LABEL=bootemmc /boot ext4 defaults,noatime,nodiratime,errors=remount-ro 0 2
LABEL=rootemmc / btrfs defaults,ssd,compress-force=zstd,noatime,nodiratime 0 1
```

## Part 7 — Copy kernel modules and firmware

Arch has no kernel package installed, so it has no drivers of its own.
**Exit the chroot first**, then copy Debian's modules/firmware into the new
subvolume from the outside:

```
exit
sudo umount /archroot/dev/pts
sudo umount /archroot/dev
sudo umount /archroot/proc
sudo umount /archroot/sys

uname -r
sudo cp -a /lib/modules/$(uname -r) /archroot/lib/modules/
sudo cp -a /lib/firmware/. /archroot/lib/firmware/
sudo cp -a /etc/udev/rules.d/. /archroot/etc/udev/rules.d/ 2>/dev/null
```

Some `cp` errors about unrelated x86 firmware paths (Intel Bluetooth,
Nvidia GPU blobs shipped by Arch's own `linux-firmware` package colliding
with Debian's) are expected and harmless on ARM hardware — ignore them.
Confirm your board's actual firmware (e.g. `mediatek/` for WiFi/BT) copied
correctly:
```
ls /archroot/lib/firmware/mediatek/
```

## Part 8 — Switch the default subvolume

**Write down the rollback procedure before proceeding:**
> If Arch fails to boot: boot the Debian USB, `mount LABEL=rootemmc /mnt`,
> run `btrfs subvolume set-default <original_ID> /mnt` (the ID from your
> Part 1 `btrfs subvolume show /` output — typically `5` for a top-level
> subvolume), unmount, reboot. You're back on the original Debian install
> untouched.

```
sudo btrfs subvolume list /              # note the ID for "archroot"
sudo btrfs subvolume set-default <ID> /

# sanity check before rebooting:
ls /archroot/etc/fstab
ls /archroot/bin/bash
cat /archroot/etc/hostname

sync
sudo reboot
```

The kernel and initramfs are unchanged — only which subvolume gets mounted
as `/` has changed. You should land on an Arch Linux ARM login prompt.

## Part 9 — Reclaim space from the old Debian rootfs

Once you've confirmed Arch boots and works correctly:

```
sudo mkdir /mnt/topvol
sudo mount -o subvolid=5 LABEL=rootemmc /mnt/topvol
ls /mnt/topvol          # confirm "archroot" is listed alongside old Debian dirs

sudo find /mnt/topvol -mindepth 1 -maxdepth 1 ! -name archroot -exec rm -rf {} +

sudo umount /mnt/topvol
df -h /
sudo fstrim -v /         # returns freed blocks to the eMMC
```

---

## Optional follow-ups

**Plymouth still shows on tty1 after boot (cosmetic only):**
Debian's initramfs still launches Plymouth on tty1 before handing off to
init; Arch's systemd has no `plymouth` package to send the "quit" signal.
Fix:
```
pacman -S plymouth
systemctl enable plymouth-quit-wait.service
```

**Btrfs swapfile:**
```
btrfs filesystem mkswapfile --size 4G /swapfile
echo "/swapfile none swap sw 0 0" >> /etc/fstab
swapon /swapfile
```
(If `mkswapfile` isn't available in your `btrfs-progs` version, do it
manually: `truncate -s 0 /swapfile && chattr +C /swapfile && btrfs property
set /swapfile compression none && fallocate -l 4G /swapfile && chmod 600
/swapfile && mkswap /swapfile`.)

---

## Troubleshooting notes

| Symptom | Cause | Fix |
|---|---|---|
| `error: restricting filesystem access failed because Landlock is not supported` | Debian kernel lacks Landlock (< 5.13) | Add `DisableSandbox` to `/etc/pacman.conf` |
| `error: could not determine cachedir mount point` | Chrooted into a subvolume that isn't itself a mount point | `mount --bind /archroot /archroot` before entering chroot |
| `Error verifying keyblock` from `vbutil_kernel` | Ran it against a `Linux data` partition instead of a `ChromeOS kernel` partition | Check `cgpt show` and target the correct partition number |
| Splash/plymouth stuck on tty1 forever | Arch has no `plymouth` package to send the quit signal | Install `plymouth`, enable `plymouth-quit-wait.service` |
