# Requirements

For this you will need a CheriBSD image with Morello LLVM; the latter can be built with the morello-llvm-morello-hybrid-for-purecap-rootfs cheribuild target. This will be installed to /opt/morello-hybrid/morello-llvm-project in the rootfs, so if you already have an image then you can just copy that directory over instead of creating a fresh image.

# Config

First create `/etc/src-env.conf` with the following contents to point CheriBSD's build system at your Morello LLVM toolchain:

```
CC?=	/opt/morello-hybrid/morello-llvm-project/bin/clang
CXX?=	/opt/morello-hybrid/morello-llvm-project/bin/clang++
CPP?=	/opt/morello-hybrid/morello-llvm-project/bin/clang-cpp
LD?=	/opt/morello-hybrid/morello-llvm-project/bin/ld.lld

AR?=		/opt/morello-hybrid/morello-llvm-project/bin/llvm-ar
NM?=		/opt/morello-hybrid/morello-llvm-project/bin/llvm-nm
SIZE?=		/opt/morello-hybrid/morello-llvm-project/bin/llvm-size
STRIPBIN?=	/opt/morello-hybrid/morello-llvm-project/bin/llvm-strip
STRINGS?=	/opt/morello-hybrid/morello-llvm-project/bin/llvm-strings
OBJCOPY?=	/opt/morello-hybrid/morello-llvm-project/bin/llvm-objcopy
RANLIB?=	/opt/morello-hybrid/morello-llvm-project/bin/llvm-ranlib
```

Then create `/etc/src.conf` with the following contents to disable a few known-broken components and enable a few miscellaneous CHERI-specific programs, including cheribsdtest:

```
WITH_CHERI=

WITHOUT_OFED=
WITHOUT_ZFS=

WITHOUT_CLANG=
WITHOUT_LLD=
WITHOUT_LLDB=

WITHOUT_CLANG_BOOTSTRAP=
WITHOUT_LLD_BOOTSTRAP=

WITHOUT_MODULES=	armv8crypto linprocfs linux64 linux_common efirt ena mlx4 mlx4en mlx5 mlx5en
```

Depending on the version of CheriBSD being built you may also need to add `cloudabi32 cloudabi64` to `WITHOUT_MODULES`.

By default builds will be clean builds, which can be made incremental with `-DWITHOUT_CLEAN`, but you can change that default by adding:

```
.if !defined(WITH_CLEAN)
WITHOUT_CLEAN=
.endif
```

This can be overridden with -DWITH_CLEAN.

If you wish to change the set of kernels built (which defaults to `GENERIC-MORELLO GENERIC-MORELLO-PURECAP`), including just to swap the order, set the `KERNCONF` option. The first kernel in this list will be installed to /boot/kernel as the default kernel and the rest will be secondary kernels installed to /boot/kernel.$CONF.

# Building

You will first need to download a copy of CheriBSD's source code. The traditional location for this is /usr/src, but any location can be used.

From this point on the steps are as documented in the FreeBSD Handbook; see https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld.

Note that cheribuild configures various defaults, and edits some config files, in ways that will not happen when doing a normal buildworld. This means that after `etcupdate` is initialised there will likely be various unwanted diffs. It is recommended that you review the output of `etcupdate diff` after the first update and revert any unwanted diffs.