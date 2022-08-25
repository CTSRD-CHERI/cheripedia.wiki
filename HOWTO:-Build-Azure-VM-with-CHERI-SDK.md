## Create an initial VM

I chose to use a `B8ms` VM size with almost everything defaulted, except:

* For the base image, I chose either
  * Canonical's `Ubuntu Minimal 22.04 LTS` image, or
  * The FreeBSD Foundation's `FreeBSD 13.1` image.
* Chose standard SSD for OS disk; premium just seemed too much.
* Created a 256GB data disk, which will show up as `/dev/sdc` (Linux) or `/dev/da2` (FreeBSD).

## VM setup, as root
### For Linux

```
mkfs.ext4 -L cheri /dev/sdc
mkdir /cheri
echo 'LABEL="cheri" /cheri ext4 discard,errors=remount-ro 0 0' >>/etc/fstab
mount /cheri
chown azureuser:azureuser /cheri

apt update
apt upgrade -y
apt install -y autoconf automake libtool pkg-config clang bison cmake \
  ninja-build samba flex texinfo time libglib2.0-dev libpixman-1-dev \
  libarchive-dev libarchive-tools libbz2-dev libattr1-dev libcap-ng-dev
apt install -y git tmux lld vim
```

### For FreeBSD

```
mkfs -t -L cheri /dev/da2
mkdir /cheri
echo '/dev/ufs/cheri /cheri ufs rw 0 0' >> /etc/fstab
mount /cheri
chown azureuser:azureuser /cheri

pkg install -y cmake ninja pkgconf gmake libtool autoconf automake gsed \
  pixman glib texinfo samba413
pkg install -y git tmux vim 
```

## Build the CHERI SDK into /cheri

Ready `cheribuild` with:
```
git clone https://github.com/CTSRD-CHERI/cheribuild.git /cheri/cheribuild
echo '{ "source-root": "/cheri" }' > /cheri/cheribuild/cheribuild.json
```

And then do the build for your favorite set of targets, for example:
```
/cheri/cheribuild/cheribuild.py -d \
  qemu gdb \
  gdb-morello-hybrid-for-purecap-rootfs disk-image-morello-purecap \
  gdb-riscv64-purecap-hybrid-for-purecap-rootfs disk-image-riscv64-purecap
```

This will take a while; go take a walk, make some tea, &c.

## Create a VM image

To "generalize" the VM for use as a template image, run, as root

```
waagent -deprovision+user; halt
```

(On FreeBSD, `waagent` will break your SSH connections and, having removed the host keys, no subsequent connections will be possible.  I don't know why `waagent` leaves SSH connections alive on Linux VMs.)

Then, have Azure "capture" the VM.  You will be able to use the captured image as the basis for later VMs and they will have their own clones of the root and data disks.