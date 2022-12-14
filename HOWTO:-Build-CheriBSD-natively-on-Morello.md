# Requirements

For this you will need a CheriBSD image with Morello LLVM installed as the system toolchain via `pkg64 install llvm-base` (Ideally only `llvm-morello` would be required, but FreeBSD's build process currently requires that there is a `cc` in the path). You will also need a copy of the [CheriBSD source code](https://github.com/CTSRD-CHERI/cheribsd), traditionally kept in `/usr/src`, which you can clone using the git package installed with pkg64 or pkg64c as desired.

If you wish to use a custom toolchain instead of the packaged version see [Custom Toolchain](#custom-toolchain) below.

# Config

You can customise your build by creating `/etc/src.conf`.

You will want to specify the toolchain to use by adding a line like (for the llvm-morello package):

```
CROSS_TOOLCHAIN?=/usr/local64/share/toolchains/llvm-morello.mk
```

By default builds will be clean builds, which can be made incremental with `-DWITHOUT_CLEAN`, but you can change that default by adding:

```
.if !defined(WITH_CLEAN)
WITHOUT_CLEAN=
.endif
```

This can be overridden with -DWITH_CLEAN.

If you wish to change the set of kernels built (which defaults to `GENERIC-MORELLO GENERIC-MORELLO-PURECAP`), including just to swap the order, set the `KERNCONF` option. The first kernel in this list will be installed to /boot/kernel as the default kernel and the rest will be secondary kernels installed to /boot/kernel.$CONF.

# Building

From this point on the steps are as documented in the FreeBSD Handbook; see https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld.

# Custom Toolchain

For most users, setting `CROSS_TOOLCHAIN` as above or passing `CROSS_TOOLCHAIN=llvm-morello` as a make argument will be sufficient.  Some users may wish to use a custom toolchain:

To use a different toolchain, create `/etc/src-env.conf` with the following contents to point CheriBSD's build system at your Morello LLVM toolchain, with `/opt/morello-hybrid/morello-llvm-project` (corresponding to the morello-llvm-morello-hybrid-for-purecap-rootfs cheribuild target) altered to match your toolchain's location if different:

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