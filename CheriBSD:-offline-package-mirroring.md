# CheriBSD: offline package mirroring

The CHERI project provides Morello packages built from the [CheriBSD ports collection](https://github.com/CTSRD-CHERI/cheribsd-ports) on https://pkg.cheribsd.org.  This works well enough of most cases, but sometimes a Morello box can't be connected to the Internet and needs packages.  This page describes how to create and use offline mirrors of packages as well as describing how to install the packages the CheriBSD installer would provide if they were available.

## The pkg tool

FreeBSD packages are managed by a tool called "pkg".  In addition to managing the installation of packages from a repository, it contains the tools to construct package repositories and to fetch sets of packages from another repository.  A patched version of pkg is currently required to download CheriBSD packages.  It is available at https://github.com/CTSRD-CHERI/pkg/tree/cheriabi.  You can build it as follows

```
$ git clone -b cheriabi https://github.com/CTSRD-CHERI/pkg.git
$ cd pkg
$ ./configure
Host System...x86_64-pc-linux-gnu
Build System...x86_64-pc-linux-gnu
C compiler...ccache cc  
C++ compiler...ccache c++  
Build C compiler...cc
Checking for stdlib.h...ok
<...>
$ make
<...>
make[1]: Leaving directory '/local/scratch/bed22/pkg/scripts'
$
```

You can install the package with `make install` or simply use the binary `src/pkg`.

## Available packages

CheriBSD includes four sets of packages:
 - aarch64c - pure-capability packages, managed with `pkg64c` (~10K packages)
 - aarch64 - hybrid packages, managed with `pkg64` (>20k packages)
 - aarch64cb - benchmark ABI packages, managed with `pkg64cb` (see [Early performance results from the prototype Morello microarchitecture](https://ctsrd-cheri.github.io/morello-early-performance-results/)
 - aarch64c-debug - pure-capability packages build without optimization and with debug info, managed with `pkg64c -r CheriBSD-debug` 

Most users will be concerned with aarch64c and aarch64 and this guide focuses on them.


### Packages of interest

- aarch64c
  - `cheri-desktop` - Meta package which installs the main desktop
  - `cheri-vm-support` - Supporting bits for the bhyve VM
- aarch64
  - `cheri-desktop-hybrid-extras` - Meta package which installs desktop bits that aren't ported to CHERI yet
  - `llvm-base` - Installs links in `/usr/bin/{cc,cpp,c++,ld,...}` to links installed by `llvm` **Install this one to pull in `llvm` and `llvm-morello`**
  - `llvm` - Installs links in `/usr/local64/bin` to scripts installed by `llvm-morello`
  - `llvm-morello` - The actual compiler (scripts to runs tools installed as `<tool>-morello` and real tools in `/usr/local64/llvm-morello/bin`)
  - `gdb` - Meta package that install a CHERI-aware GDB debugger

The desktop installation step in the installer installs both `cheri-desktop` and `cheri-desktop-hybrid-extras`. It also prompts to add users to the `video` group.  You must do this or no one will be able to log in to the GUI.

The VM support installation step installs `cheri-vm-support`.

## Fetching packages

First, create a working directory and change into it (you will be creating configuration, repository, and database directories here).

Create a `repos` directory and add a `CheriBSD.conf` with the following contents:
```
CheriBSD: {
  url: "http://pkg.CheriBSD.org/${ABI}",
  mirror_type: "none",
# If desired, you can grab the contents of /usr/share/keys/pkg on a Morello box
# and update the fingerprints: line and uncomment these if you want to verify
# signatures.
#  signature_type: "fingerprints",
#  fingerprints: "/usr/share/keys/pkg",
  enabled: yes,
  priority: 1
}
```

In the examples below the ABI string appears twice on the command line. Once to set the ABI variable (overriding the system ABI) and once for the repository directory.  You can get the current values for your running system with the `config abi` subcommand of the appropriate pkg variant.  E.g.,:
```
$ pkg64c config abi
CheriBSD:20250301:aarch64c
$ pkg64 config abi
CheriBSD:20250301:aarch64
```

To download a pure-capability version of sudo, run the following command:
```
$ ASSUME_ALWAYS_YES=yes INSTALL_AS_USER=yes ABI=CheriBSD:20250301:aarch64c PKG_DBDIR=`pwd`/db64c ../pkg/src/pkg -R repos/ fetch -o CheriBSD:20250301:aarch64c -d sudo
Updating CheriBSD repository catalogue...
Fetching meta.conf: 100%     179 B   0.2 kB/s    00:01    
Fetching data: 100%  2756 KiB   2.8 MB/s    00:01    
Processing entries: 100%
CheriBSD repository update completed. 10062 packages processed.
All repositories are up to date.
The following packages will be fetched:

New packages to be FETCHED:
        sudo: 1.9.14p3 (622 KiB: 100.00% of the 622 KiB to download)

Number of packages to be fetched: 1

622 KiB to be downloaded.
Fetching sudo-1.9.14p3: 100%   622 KiB 636.7 kB/s    00:01    
```

Likewise, to download the toolchain packages run:
```
$ ASSUME_ALWAYS_YES=yes INSTALL_AS_USER=yes ABI=CheriBSD:20250301:aarch64 PKG_DBDIR=`pwd`/db64 ../pkg/src/pkg -R repos/ fetch -o CheriBSD:20250301:aarch64 -d llvm-base
Updating CheriBSD repository catalogue...
Fetching meta.conf: 100%     179 B   0.2 kB/s    00:01    
Fetching data: 100%  7217 KiB   7.4 MB/s    00:01    
Processing entries: 100%
CheriBSD repository update completed. 26574 packages processed.
All repositories are up to date.
The following packages will be fetched:

New packages to be FETCHED:
        llvm: 17,1 (11 KiB: 0.01% of the 116 MiB to download)
        llvm-base: 20240315 (1 KiB: 0.00% of the 116 MiB to download)
        llvm-morello: 17.0.d20260205_3 (116 MiB: 99.99% of the 116 MiB to download)

Number of packages to be fetched: 3

The process will require 116 MiB more space.
116 MiB to be downloaded.
Fetching llvm-base-20240315: 100%    1056 B   1.1 kB/s    00:01    
Fetching llvm-morello-17.0.d20260205_3: 100%   116 MiB 121.5 MB/s    00:01    
Fetching llvm-17,1: 100%    11 KiB  11.7 kB/s    00:01    
```

Note that it is possible to fetch all available packages by replacing the list of packages with `-a`, but this is 6GiB for pure-capability packages and 67GiB for hybrid packages.

## Using the downloaded packages

To use the packages, copy the two repo directories to the Morello system and put them somewhere.  In the example below they are in `/var/pkg`.

First, initialize repository metadata:
```
$ pkg64 repo /var/pkg/CheriBSD:20250301:aarch64
Creating repository in /var/pkg/CheriBSD:20250301:aarch64: 100%
Packing files for repository: 100%
$ pkg64c repo /var/pkg/CheriBSD:20250301:aarch64c
Creating repository in /var/pkg/CheriBSD:20250301:aarch64c: 100%
Packing files for repository: 100%
```

Now create the directories `/usr/local/etc/pkg/repos` and `/usr/local64/etc/pkg/repos` and create a file named CheriBSD-local.conf in each of them with the following contents:
```
CheriBSD-local: {
  url: "file://var/pkg/${ABI}",
  mirror_type: "none",
  enabled: yes,
  priority: 1
}
CheriBSD: { enabled: no }
```
This enables the local repositories and disables the remote ones.

You can now use `pkg64` and `pkg64c` as usual.