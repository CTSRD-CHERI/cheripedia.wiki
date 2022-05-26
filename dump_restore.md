## How to split your morello disk into multiple partitions.

This describes on how to add a partition to your disk when your FS already takes entire disk, but space is available.

This method uses 'dump restore' method, so it preserves contents of your current root filesystem and does not require to dd entire disk.

1. First, unplug the disk from morello and plug it to a working machine.

2. Then, dump entire root filesystem from the disk (ada1 in this example) to your home directory:

```
mkdir ~/morello_rootfs
cd ~/morello_rootfs
$ sudo dump -0auf morello_dump /dev/ada1
```

You will see something like this
```
  DUMP: Date of this level 0 dump: Thu May 26 10:10:07 2022
  DUMP: Date of last level 0 dump: the epoch
  DUMP: Dumping /dev/ada1 to morello_dump
  DUMP: mapping (Pass I) [regular files]
  DUMP: mapping (Pass II) [directories]
  DUMP: estimated 153319647 tape blocks.
  DUMP: dumping (Pass III) [directories]
  DUMP: dumping (Pass IV) [regular files]
  DUMP: 12.74% done, finished in 0:34 at Thu May 26 10:49:28 2022
  DUMP: 26.63% done, finished in 0:27 at Thu May 26 10:47:46 2022
  DUMP: 42.07% done, finished in 0:20 at Thu May 26 10:45:52 2022
  DUMP: 57.63% done, finished in 0:14 at Thu May 26 10:44:55 2022
  DUMP: 72.72% done, finished in 0:09 at Thu May 26 10:44:35 2022
  DUMP: 87.83% done, finished in 0:04 at Thu May 26 10:44:22 2022
  DUMP: DUMP: 153311528 tape blocks on 1 volume
  DUMP: finished in 2059 seconds, throughput 74459 KBytes/sec
  DUMP: level 0 dump on Thu May 26 10:10:07 2022
  DUMP: Closing morello_dump
  DUMP: DUMP IS DONE
```

3. Now alter your disk layout. Mine had no layout, so I create new one here. In your case you may just delete your rootfs partition and create new ones.
Lets say we want to have two 2T partitions on a 4T disk.

```
sudo gpart create -s GPT ada1
sudo gpart add -t efi -s 1G ada1
sudo gpart add -t freebsd-ufs -s 1862G ada1
sudo gpart add -t freebsd-ufs ada1
```

4. Check your new partition table
```
sudo gpart show ada1
```

```
=>        40  7814037088  ada1  GPT  (3.6T)
          40     2097152     1  efi  (1.0G)
     2097192  3904897024     2  freebsd-ufs  (1.8T)
  3906994216  3907042912     3  freebsd-ufs  (1.8T)
```

5. Prepare EFI boot partition if needed

```
sudo newfs_msdosfs /dev/ada1p1
sudo mount mount_msdosfs /dev/ada1p1 /mnt
sudo mkdir -p /mnt/EFI/BOOT/
sudo cp bootaa64.efi /mnt/EFI/BOOT/
sudo umount /mnt
```

6. Restore your file system

```
sudo newfs -j /dev/ada1p2
sudo mount /dev/ada1p2 /mnt
cd /mnt
sudo restore -rf ~/morello_rootfs/morello_dump 
sudo umount /mnt
```

7. Whohoo. /dev/ada1p3 is now available for you.