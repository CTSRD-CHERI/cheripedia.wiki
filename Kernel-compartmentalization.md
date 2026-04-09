**DISCLAIMER: The design and implementation of this project are still in progress and are not ready for security nor performance evaluations.**

This page describes how to get started with kernel compartmentalization (kernel-c18n) in CheriBSD.
Currently, the implementation of this feature supports only Arm Morello and is being developed in the [kernel-c18n branch](https://github.com/CTSRD-CHERI/cheribsd/tree/kernel-c18n) of CheriBSD.
You also need to use the [c18n_acl branch](https://git.morello-project.org/morello/llvm-project/-/tree/c18n_acl) of CHERI LLVM for Morello to build the kernel-c18n CheriBSD branch.

The current implementation supports SMP and is capable of handling workflows like the KDE-graphical stack, ZFS, DTrace, as shipped in the `dev` branch of CheriBSD.

# Setup

You can run the kernel-c18n branch natively on Arm Morello, directly as a host operating system, using the Type-2 hypervisor bhyve or by emulating it under QEMU either on Arm Morello or other platforms.
To make modifications in how the kernel should be compartmentalized, you have to prepare a work environment that lets you rebuild a disk image for a VM.
In the future, kernel-c18n will be included in CheriBSD releases and users will be able to either select the compartmentalized kernel on boot or make it default in their setup.

## Installing as a host operating system

The CheriBSD's CI infrastructure builds and publishes snapshots of the kernel-c18n branch on a regular basis. You can find them at [download.CheriBSD.org](https://download.cheribsd.org/snapshots/kernel-c18n/).

In order to install kernel-c18n as the host operating system, follow guidelines described in the [Getting Started with CheriBSD guide](https://ctsrd-cheri.github.io/cheribsd-getting-started/morello-install/index.html) with the [latest](https://download.cheribsd.org/snapshots/kernel-c18n/arm64/aarch64c/latest/cheribsd-memstick-kernel-c18n-arm64-aarch64c-2026-01-14.img.xz) snapshot of an installer image of kernel-c18n instead of a release image.

## Building a disk image

The process of building a disk image is the same regardless of your host platform.
It can be CheriBSD but also Linux or macOS.
In order to build kernel-c18n for the first time:

* Clone [cheribuild.py](https://github.com/CTSRD-CHERI/cheribuild):

  ```
  git clone https://github.com/CTSRD-CHERI/cheribuild
  ```

* If you use CheriBSD and you do not want to compile CHERI LLVM for Morello but use a pre-compiled package with the toolchain instead:

  * Install dependencies of cheribuild:

    ```
    sudo pkg64 install cmake llvm-morello-c18n ninja pkgconf python3
    ```

    ```
    sudo pkg64c install gmake texinfo
    ```

  * Compile the branch of CheriBSD and build a disk image for use with bhyve or QEMU:

    ```
    ./cheribuild.py cheribsd-morello-purecap disk-image-morello-purecap \
      --source-root ~/cheri-kernel-c18n \
      --cheribsd-morello-purecap/kernel-config GENERIC-MORELLO-PURECAP-COMPARTMENTS \
      --cheribsd-morello-purecap/git-revision origin/kernel-c18n \
      --cheribsd/toolchain custom \
      --cheribsd/toolchain-path /usr/local64/llvm-morello-c18n
    ```

* In other cases:

  * Follow [pre-build setup steps of cheribuild.py](https://github.com/CTSRD-CHERI/cheribuild#pre-build-setup)

  * Compile the branches of CHERI LLVM for Morello and CheriBSD, and build a disk image for use with bhyve or QEMU:

    ```
    ./cheribuild.py disk-image-morello-purecap \
      --include-dependencies \
      --source-root ~/cheri-kernel-c18n \
      --cheribsd-morello-purecap/kernel-config GENERIC-MORELLO-PURECAP-COMPARTMENTS \
      --cheribsd-morello-purecap/git-revision origin/kernel-c18n \
      --morello-llvm/git-revision origin/c18n_acl
    ```

The above command uses a custom source root directory (`--source-root`) not to conflict with other cheribuild workflows as it uses a custom LLVM branch.
cheribuild allows to specify custom build directories for CheriBSD and other projects but not for LLVM.
By using a single source root directory for all cheribuild workflows, we would be forced to use the c18n_acl branch of LLVM for all environments.

When building CheriBSD and its disk image, the above command makes the kernel `GENERIC-MORELLO-PURECAP-COMPARTMENTS` the default one.
This kernel implements kernel-c18n on top of `GENERIC-MORELLO-PURECAP` that you can find in `dev` or release branches of CheriBSD.
In addition to the kernel-c18n support, it disables some features not to include the zlib compression library in the kernel itself but allow a user to dynamically load the `zlib` kernel module.

You can find the explanation on cheribuild's flags in the output of:

```
./cheribuild.py --help
```

## Running a VM with bhyve

You can run kernel-c18n natively under bhyve on CheriBSD/Morello.
It is much faster than QEMU and hence much more useful when testing rapid changes.
To do that:

* Install the `cheri-vm-support` package:

  ```
  sudo pkg64c install cheri-vm-support
  ```

  The package is pre-installed on CheriBSD/Morello if you selected an option to do so in the CheriBSD installer.

* Run bhyve with a path to your disk image:

  ```
  sudo bhyve \
    -m 1G \
    -c 1 \
    -s 0,hostbridge \
    -s 1,virtio-blk,$HOME/cheri-kernel-c18n/output/cheribsd-morello-purecap.img \
    -o bootrom=/usr/local/share/u-boot/u-boot-bhyve-arm64/u-boot.bin \
    -o console=stdio \
    kernel-c18n
  ```

  You can find the explanation on the above flags in `man 8 bhyve` (or at [man.CheriBSD.org](https://man.cheribsd.org/cgi-bin/man.cgi/dev/bhyve.8)).

In order to stop your VM, use:

```
sudo bhyvectl --destroy --vm=kernel-c18n
```

## Running a VM with QEMU

You can emulate kernel-c18n with QEMU on CheriBSD/Morello and other platforms.
Despite of being much slower than bhyve, QEMU is still very useful when debugging a kernel.
For example, you can configure QEMU to collect information on executed instructions and CPU state transitions.
When used in conjuction with QEMU monitor and GDB, you can collect such traces between arbitrary breakpoints.

On CheriBSD/Morello, you can install QEMU with `pkg64 install qemu-cheri`.
However, given the experimental nature of kernel-c18n, we recommend to build the latest revision of QEMU with cheribuild:

```
./cheribuild.py qemu --source-root ~/cheri-kernel-c18n
```

Then, you can also use cheribuild to run a VM:
```
  ./cheribuild.py run-morello-purecap --source-root ~/cheri-kernel-c18n
```

# Incremental changes

If you make changes to the kernel and nothing else, you can quickly rebuild a disk image with:

```
./cheribuild.py cheribsd-morello-purecap disk-image-morello-purecap \
  --source-root ~/cheri-kernel-c18n \
  --skip-update \
  --skip-world \
  --cheribsd/fast \
  --cheribsd-morello-purecap/kernel-config GENERIC-MORELLO-PURECAP-COMPARTMENTS \
  --cheribsd/toolchain custom \
  --cheribsd/toolchain-path /usr/local64/llvm-morello-c18n
```

The above command:

* Specifies targets (`cheribsd-morello-purecap disk-image-morello-purecap`) and does not build their dependencies (no `--include-dependencies`)

* Skips updating repositories (`--skip-update`)

* Skips building userland (`--skip-world`)

* Does not clean previously built object files (`--cheribsd/fast`)

We recommend making use of a JSON file to configure `cheribuild.py` rather than specifying its arguments each time you execute the script.
To do that, create a symbolic link:

```
ln -s /path/to/cheribuild.py kernel-c18n-cheribuild.py
```

and paste into `~/.config/kernel-c18n-cheribuild.json`:

```
{
	"source-root": "~/cheri-kernel-c18n",
	"skip-update": true,
	"skip-world": true,
	"cheribsd": {
		"fast": true,
		"toolchain": "custom",
		"toolchain-path": "/usr/local64/llvm-morello-c18n"
	},
	"cheribsd-morello-purecap": {
		"kernel-config": "GENERIC-MORELLO-PURECAP-COMPARTMENTS",
		"git-revision": "origin/kernel-c18n"
	},
	"morello-llvm": {
		"git-revision": "origin/c18n_acl"
	}
}
```

From now on, you can simply execute `./kernel-c18n-cheribuild.py disk-image-morello-purecap` to rebuild a disk image.
If you decide to use the above configuration, remember to regularly update and rebuild your local clones of repositories as the configuration skips updating them.

You can also consider replacing `disk-image-morello-purecap` with `disk-image-minimal-morello-purecap` to build a disk image that would run in the single-user mode and skip running most of startup scripts.
Note that the minimal disk image does not include all kernel modules.

# Debugging

To investigate the state of compartments, you can:

* Enter DDB in a bhyve session, or

* Attach GDB to a bhyve process or a QEMU process.

In both cases, the execution of the kernel will be interrupted as you enter a debugger.

## DDB commands

You can enter DDB by running the following command in a bhyve session:

```
sysctl debug.kdb.enter=1
```

Additional DDB commands implemented in kernel-c18n are:

* `kldstat` lists compartments in the system:

  ```
  db> kldstat
  Id Refs Address            Size               Name
   1    3 0xffff000000000000 0x9640ed8          kernel
          0x0                0xffffffffffffffff executive
          0xffff000007feadd0 0x13a82b6          kernel
          0xffff000009393090 0x82f0             libkern
   2    1 0xffff0000a6600000 0xb3000            zlib.ko
          0xffff0000a6600000 0xb3000            default
          0xffff0000a6623860 0x202e0            allocator
          0xffff0000a6653b40 0x21380            module
          0xffff0000a6684ec0 0x2db00            zlib
  ```

* `c18nstat` lists contexts of all compartments in the system:

  ```
  db> c18nstat
  ADDRESS               CID CNAME                  PID    TID COMM                 TDNAME
  *                       1 executive                *      * *                    *
  0xffff000009137520      2 kernel                   0 100000 kernel               swapper
  (...)
  0xffffa0000144ff30      5 module                 895 100081 zlibtest             zlibtest
  0xffffa00001450000      6 zlib                   895 100081 zlibtest             zlibtest
  ```

* `show compartment <address>` prints details of the compartment context at `<address>`:

  ```
  db> show compartment 0xffffa00001450000
  Compartment at 0xffffa00001450000:
   id: 6
   name: zlib
   base capability: 0xffff0000a6685140 [rwxRW,0xffff0000a6685140-0xffff0000a66b29c0]
   stack pointer: 0xffff000088ac2ff0 [rwxRW,0xffff000088abc000-0xffff000088ac3000]
   proc (pid 895): 0xffff000089cc81a0
   proc command: zlibtest
   thread (tid 100081): 0xffff000089cbd380
   thread name: zlibtest
   imported symbols:
     deflateReset
     (...)
  ```

## Preparing GDB

* Compile GDB using the `cheri-14-kgdb` branch:

  ```
  ./cheribuild.py gdb --source-root ~/cheri-kernel-c18n
  ```

* Create a GDB configuration file. For example in ~/kernel-c18n-gdbinit.txt:

  ```
  set $source_root="/path/to/cheri-kernel-c18n"

  target remote localhost:1234
  eval "set sysroot %s/output/rootfs-morello-purecap", $source_root
  eval "set substitute-path %s/output/rootfs-morello-purecap /", $source_root
  eval "set debug-file-directory %s/output/rootfs-morello-purecap/usr/lib/debug", $source_root
  eval "file %s/output/rootfs-morello-purecap/boot/kernel/kernel.full", $source_root
  ```

  You have to set `$source_root` to an absolute path to your `cheri-kernel-c18n` directory.

## Running bhyve with GDB

* Run bhyve(8) with the `-G` flag to specify a GDB server port (`1234` in this case):

  ```
  sudo bhyve \
    -G 1234 \
    -m 1G \
    -c 1 \
    -s 0,hostbridge \
    -s 1,virtio-blk,$HOME/cheri-kernel-c18n/output/cheribsd-morello-purecap.img \
    -o bootrom=/usr/local/share/u-boot/u-boot-bhyve-arm64/u-boot.bin \
    -o console=stdio \
    kernel-c18n
  ```

* Run `gdb` with the above configuration:

  ```
  ~/cheri-kernel-c18n/output/sdk/bin/gdb -x ~/kernel-c18n-gdbinit.txt
  ```

## Running QEMU with GDB

* Run cheribuild with additional flags to wait for a GDB client before starting a VM:

  ```
  ./cheribuild.py run-morello-purecap \
    --source-root ~/cheri-kernel-c18n \
    --wait-for-debugger
  ```

* Run `gdb` with the above configuration:

  ```
  ~/cheri-kernel-c18n/output/sdk/bin/gdb -x ~/kernel-c18n-gdbinit.txt
  ```

# Policies

The kernel-c18n branch includes the following example compartmentalization policies:

* TCB:

  * [sys/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json)
  * [sys/kern/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/kern/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json)
  * [sys/libkern/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/libkern/executive.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json)

* libkern:

  * [sys/libkern/kernel.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/libkern/kernel.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json)

* The rest of kernel:

  * [sys/kern/kernel.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/kern/kernel.GENERIC-MORELLO-PURECAP-COMPARTMENTS.json)

* zlib kernel module:

  * [sys/modules/zlib/zlib.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/modules/zlib/zlib.json)

* zfs kernel module:

  * [sys/modules/zfs/zfs.json](https://github.com/CTSRD-CHERI/cheribsd/blob/kernel-c18n/sys/modules/zfs/zfs.json)

# Limitations

The current implementation of kernel-c18n is a prototype of a compartmentalization model that we envision to be included in the `dev` branch of CheriBSD.
It is sufficient to show the benefits of kernel-c18n but it is not mature enough and lacks many features that users and developers would expect.

The current limitations include:

* The kernel supports only Arm Morello

  We plan to add CHERI-RISC-V support.

* Debuggers do not unwind stacks

  ddb and GDB debuggers cannot unwind a stack with call frames across compartments.

* The build system does not implement an infrastructure to compose policies

  The kernel includes a hardcoded policy that is specific to `GENERIC-MORELLO-PURECAP-COMPARTMENTS`.
Instead, we would like the build system to use JSON policy files corresponding to options specified in a kernel configuration.