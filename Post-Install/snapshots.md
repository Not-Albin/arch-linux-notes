<div align="center">

[← Home](../README.md) • [Post-Install](.) • [← Pacman Basics](pacman-basics.md)

</div>

---

# Btrfs Snapshots
> [Arch Wiki: Snapper](https://wiki.archlinux.org/title/Snapper) & [Arch Wiki: Btrfs](https://wiki.archlinux.org/title/Btrfs)

Use this guide if you installed Arch with [Btrfs](../Installation/btrfs.md). Set it up after the first boot.

## Snapshots with Snapper

Snapper wants to create `/.snapshots` itself, so move ours out of the way first:

```bash
sudo pacman -S snapper snap-pac
sudo umount /.snapshots
sudo rmdir /.snapshots
sudo snapper -c root create-config /
sudo btrfs subvolume delete /.snapshots
sudo mkdir /.snapshots
sudo mount -a
sudo chmod 750 /.snapshots
```

`snap-pac` takes a snapshot before and after every pacman transaction. Check them with:
```bash
sudo snapper -c root list
```

Run a monthly scrub to catch corrupted data:
```bash
sudo systemctl enable --now btrfs-scrub@-.timer
```

> [!IMPORTANT]
> In this layout `/boot` is the EFI partition (FAT32), so **kernels are not in your snapshots**. Rolling back past a kernel update leaves a kernel that does not match its modules. Boot the live USB, `arch-chroot` and reinstall `linux` to fix it.

> [!NOTE]
> Snapshots live on the same disk. They are not a backup.

## Common Mistakes
- **Keeping snapshots forever.** They hold on to old data and fill the disk. Check with `sudo btrfs filesystem usage /`.
