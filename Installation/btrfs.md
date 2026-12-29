<div align="center">

[← Home](../README.md) • [Installation](.) • [← Partitioning](partitioning.md) • [Next: Base Install →](base-install.md)

</div>

---

# Btrfs Installation
> [Arch Wiki: Btrfs](https://wiki.archlinux.org/title/Btrfs) & [Arch Wiki: Snapper](https://wiki.archlinux.org/title/Snapper)

Use Btrfs instead of ext4 for subvolumes, compression and snapshots. This guide replaces the Formatting, Swap and Mount sections of [Partitioning](partitioning.md). Continue with [Base Install](base-install.md) and [Bootloader](bootloader.md) as usual.

## Prerequisites
- Booted into the Arch ISO and online.
- Partitions created: an EFI System partition (1 GiB is comfortable) and one Linux partition for Btrfs. No separate `/home` or swap partition needed.
- UEFI. On BIOS, skip the EFI steps and keep `/boot` inside `@`.

## 1. Format

```bash
lsblk
mkfs.fat -F 32 /dev/nvme0n1p1     # skip if reusing the Windows EFI partition
mkfs.btrfs -L arch /dev/nvme0n1p2
```

Replace the device names with yours. If `mkfs.btrfs` complains about an existing filesystem, check the device again before adding `-f`.

## 2. Create Subvolumes

```bash
mount /dev/nvme0n1p2 /mnt
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@pkg
btrfs subvolume create /mnt/@snapshots
btrfs subvolume create /mnt/@swap
umount /mnt
```

| Subvolume    | Mount Point             | Why it is separate                      |
|--------------|-------------------------|-----------------------------------------|
| `@`          | `/`                     | The system, the thing you roll back     |
| `@home`      | `/home`                 | A rollback should not touch your files  |
| `@log`       | `/var/log`              | Keep logs to see what broke             |
| `@pkg`       | `/var/cache/pacman/pkg` | No point snapshotting downloads         |
| `@snapshots` | `/.snapshots`           | Snapshots survive replacing `@`         |
| `@swap`      | `/swap`                 | An active swapfile blocks snapshots     |

> **Beginner note:** A subvolume looks like a folder but can be mounted and snapshotted on its own. All of them share the same free space, so there is no guessing partition sizes.

## 3. Mount

```bash
o=noatime,compress=zstd
mount -o $o,subvol=@ /dev/nvme0n1p2 /mnt
mount --mkdir -o $o,subvol=@home /dev/nvme0n1p2 /mnt/home
mount --mkdir -o $o,subvol=@log /dev/nvme0n1p2 /mnt/var/log
mount --mkdir -o $o,subvol=@pkg /dev/nvme0n1p2 /mnt/var/cache/pacman/pkg
mount --mkdir -o $o,subvol=@snapshots /dev/nvme0n1p2 /mnt/.snapshots
mount --mkdir -o noatime,subvol=@swap /dev/nvme0n1p2 /mnt/swap
mount --mkdir /dev/nvme0n1p1 /mnt/boot
```

`compress=zstd` uses level 3. Only files written after mounting with it get compressed, which is why it goes on before `pacstrap`.

## 4. Swapfile

Do **not** use the `dd` method from the ext4 setup. Btrfs has its own command:

```bash
btrfs filesystem mkswapfile --size 8G --uuid clear /mnt/swap/swapfile
swapon /mnt/swap/swapfile
```

Change `8G` to suit your RAM. `genfstab` picks it up later.

## 5. Base Install

Follow [Base Install](base-install.md), adding `btrfs-progs` to the `pacstrap` line. After `genfstab`, check `/mnt/etc/fstab`: remove `subvolid=...` from the Btrfs lines and keep `subvol=`. The ID changes when you replace a subvolume during a rollback and the mount then fails.

## 6. Bootloader

Follow [Bootloader](bootloader.md). GRUB detects the `@` subvolume by itself. If you use systemd-boot, add `rootflags=subvol=@` to the `options` line in `/boot/loader/entries/arch.conf`:

```
options root=UUID=YOUR-ROOT-UUID rootflags=subvol=@ rw
```

Set up snapshots with Snapper after the first boot; see [Btrfs Snapshots](../Post-Install/snapshots.md).

## Recovery from Live USB

```bash
mount -o subvol=@ /dev/nvme0n1p2 /mnt
mount /dev/nvme0n1p1 /mnt/boot
arch-chroot /mnt
```

Without `subvol=@` you land in the top level of the filesystem and `arch-chroot` fails.

## Common Mistakes
- **Installing into the top level instead of `@`.** Rollbacks become painful. Create the subvolumes first.
- **Forgetting `btrfs-progs`.** You will have no tools to manage the filesystem after reboot.
- **Running `btrfs check --repair` as a first fix.** It can make damage worse. Read the Arch Wiki first.
