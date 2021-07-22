# Introduction

This document details a way to build and run our experimental heap temporal safety mechanisms, collectively referred to as Cornucopia.
The approach taken here reuses the mainline compiler and qemu but builds a completely parallel CheriBSD tree, so that, should something break in the heap temporal safety branch, it isn't catastrophic to any other work one might be doing.
This guide assumes that you've checked out `cheribuild` to `${HOME}/cheri/cheribuild` and have let it generate `${HOME}/cheri/out/sdk` containing llvm/clang and qemu binaries.  If that isn't true, please adjust the below to taste.

# Part 0: Setup

These steps should be needed but once, as `cheribuild` will keep the source tree up to date.

Create a directory for holding the Cornucopia branch of CheriBSD and associated build products:

    mkdir ${HOME}/cheri-cornucopia

Write a JSON file that will tell cheribuild where to find source, where to find the SDK, and what options to pass when building and running CheriBSD.

    cat > ${HOME}/cheri-cornucopia/cheribuild.json <<HERE
    {
      "source-root"         : "${HOME}/cheri-cornucopia",
      "tools-root"          : "${HOME}/cheri",
      "sysroot-install-root": "${HOME}/cheri-cornucopia/out",

      "cheribsd-riscv64-purecap/build-options": [ "-DWITH_CHERI_CAPREVOKE", "-DWITH_DLMALLOC" ],
      "cheribsd-riscv64-purecap/kernel-config": "CHERI-CAPREVOKE-QEMU",
      "run-riscv64-purecap/alternative-kernel": "CHERI-CAPREVOKE-QEMU"
    }
    HERE

Run the following shell commands to grab the appropriate branch of CheriBSD

    git clone -b caprevoke https://github.com/CTSRD-CHERI/cheribsd.git ${HOME}/cheri-cornucopia/cheribsd

# Part 1: Build CheriBSD

Armed with that, we can ask `cheribuild` to make CheriBSD for us.  (Do not pass `-d` or it will needlessly rebuild llvm and qemu!)

    ${HOME}/cheri/cheribuild/cheribuild.py --config-file=${HOME}/cheri-cornucopia/cheribuild.json cheribsd-riscv64-purecap

If an alternate kernel configuration is desired, e.g. to disable revocation statistics collection, override `cheribsd-riscv64-purecap/kernel-config` on the command line (or change the `cheribuild.json` file, above, to make it the new default).

# Part 2: Run CheriBSD with Cornucopia under Qemu

Having built and installed CheriBSD, we can now run it:

    ${HOME}/cheri/cheribuild/cheribuild.py --config-file=${HOME}/cheri-cornucopia/cheribuild.json run-riscv64-purecap

If all's gone well, you should reach a `login:` prompt, perhaps a little more slowly than without Cornucopia support.

# Part 3.1: Interacting with Cornucopia, In-Tree Allocator Edition

Userspace heap allocators must be made aware of Cornucopia, but clients thereof need no modification (beyond CHERIfication).
Many of the in-tree allocators are so modified already: `libsimple_malloc`, the built-in TLS allocator, and `dlmalloc`.
(`jemalloc` was considered too painful to directly modify and so is not used by default in this branch, but see below.)

`dlmalloc` exports a `malloc_revoke` function (see `lib/libc/stdlib/malloc_revoke.3`) which explicitly triggers revocation and blocks until finished.
This function is concurrency-safe, but holds `dlmalloc`-internal locks (for ease of implementation; revocation itself is concurrency safe and potentially asynchronous).
At present, in `dlmalloc`, all arguments to `free` and `realloc` are immediately staged for revocation, and so `malloc_revoke` will immediately revoke any outstanding capabilities to such objects.  (This is not, in general, required of allocators for correctness, but it does simplify testing.)

# Part 3.2: Interacting with Cornucopia, Allocator Wrapper Edition

In addition to the in-tree allocators, we have Brett Gutstein's `LD_PRELOAD`-able _wrapper_ around `malloc`, `mrs`.
`mrs` knows how to drive Cornucopia in a variety of styles, including the use of a background thread to allow applications to continue computing concurrently with revocation.
Because of this flexibility, we generally have per-flavor build directories and vary which `libmrs.so` we `LD_PRELOAD` into place for experimentation.
All `mrs` build commands begin

    ${HOME}/cheri/cheribuild/cheribuild.py --config-file=${HOME}/cheri-cornucopia/cheribuild.json mrs-riscv64-purecap

and then continue with the options given below.

Likely the most useful configurations include...

* Cornucopia "store-side" with offload thread (as per the 2020 paper):

      --mrs/build-directory=${HOME}/cheri-cornucopia/out/mrs-revoke_ss_offload --mrs/offload-quarantine --mrs/concurrent-revocation-passes=1

* Cornucopia "load-side" with offload thread (as yet unpublished work):

      --mrs/build-directory=${HOME}/cheri-cornucopia/out/mrs-revoke_ls_offload --mrs/offload-quarantine --mrs/concurrent-revocation-passes=1 --mrs/load-side-revocation

Adding `--mrs/print-caprevoke` will build a wrapper which reports statistics gathered by the kernel each revocation pass.

