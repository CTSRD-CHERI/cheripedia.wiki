# Introduction

This document details a way to build and run our experimental heap temporal safety mechanisms, collectively referred to as Cornucopia.
The approach taken here reuses the mainline compiler and qemu but builds a completely parallel CheriBSD tree, so that, should something break in the heap temporal safety branch, it isn't catastrophic to any other work one might be doing.
This guide assumes that you've checked out `cheribuild` to `~/cheri/cheribuild` and have let it generate `~/cheri/out/sdk` containing llvm/clang and such.  If that isn't true, please adjust the below to taste.

Cornucopia's source tree is available at https://github.com/CTSRD-CHERI/cheribsd/tree/caprevoke, though the commit history a mess as we have attempted to rebase and incorporate various changes over the years.  I can but apologize and promise that I will spend time cleaning it up as pieces move into mainline.

# Part 0: Setup

These steps should be needed but once, as `cheribuild` will keep the source tree up to date.

Write a JSON file that will tell cheribuild where to find source, where to find the SDK, and what options to pass when building and running CheriBSD.

```
cat > ~/.config/cornucopia-cheribuild.json <<HERE
{
  "sysroot-install-root": "~/cheri/output-cornucopia",
  "cheribsd/source-directory" : "~/cheri/cheribsd-cornucopia",
  "build-root": "~/cheri/build-cornucopia",
  "output-root": "~/cheri/output-cornucopia",
  "tools-root": "~/cheri/output"

  "cheribsd/caprevoke-kernel": true,
  "cheribsd/build-options": [ "-DWITH_CHERI_CAPREVOKE", "-DWITH_DLMALLOC" ]
}
HERE
```

Create a symlink to `cheribuild` that will grab the above config file by default:
```
(cd ~/cheri/cheribuild; ln -s cheribuild.py cornucopia-cheribuild.py)
```

Run the following shell command to grab the appropriate branch of CheriBSD:
```
git clone --no-tags --depth 1 -b caprevoke https://github.com/CTSRD-CHERI/cheribsd.git ~/cheri/cheribsd-cornucopia
```

# Part 1: Build CheriBSD

Armed with that, we can ask `cheribuild` to make CheriBSD for us.  Use one (or both) of
```
~/cheri/cheribuild/cornucopia-cheribuild.py cheribsd-riscv64-purecap
~/cheri/cheribuild/cornucopia-cheribuild.py cheribsd-morello-purecap
```

If an alternate kernel configuration is desired, e.g. to disable revocation statistics collection, override `cheribsd-riscv64-purecap/kernel-config` on the command line (or change the `cheribuild.json` file, above, to make it the new default).

# Part 2: Run CheriBSD with Cornucopia

# Part 2.1: Under Qemu

Having built and installed CheriBSD, we can now run it.  I suggest passing the `ephemeral` flag so that the disk image does not need to be rebuilt or `fsck`ed between runs.
```
~/cheri/cheribuild/cornucopia-cheribuild.py run-riscv64-purecap --run/ephemeral
```

If all's gone well, you should reach a `login:` prompt, perhaps a little more slowly than without Cornucopia support.

# Part 2.2: On a VCU118

We can also build a kernel for use with a VCU118 running a CHERI-RISC-V soft core/SoC.
Create the MFS image:
```
~/cheri/cheribuild/cornucopia-cheribuild.py disk-image-mfs-root-riscv64-purecap
```
and build a kernel:
```
~/cheri/cheribuild/cornucopia-cheribuild.py cheribsd-riscv64-purecap --skip-buildworld --skip-install --cheribsd-riscv64-purecap/kernel-config=CHERI-GFE --cheribsd-riscv64-purecap/mfs-root=~/cheri/output-cornucopia/cheribsd-mfs-root-riscv64-purecap.img
```

The resulting `kernel` and `kernel.full` images will be in `~/cheri/build-cornucopia/cheribsd-riscv64-purecap-build/$HOME/cheri/cheribsd-cornucopia/riscv.riscv64c/sys/CHERI-GFE-MFS-ROOT/kernel{,full}`.  Use those instead of the mainline versions when loading the VCU118 and you should be all set.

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
```
~/cheri/cheribuild/cornucopia-cheribuild.py mrs-riscv64-purecap
```

and then continue with the options given below.

Likely the most useful configurations include...

* Cornucopia "store-side" with offload thread (as per the 2020 paper):
  ```
  --mrs/build-directory=${HOME}/cheri-cornucopia/out/mrs-revoke_ss_offload --mrs/offload-quarantine --mrs/concurrent-revocation-passes=1
  ```

* Cornucopia "load-side" with offload thread (as yet unpublished work):
  ```
  --mrs/build-directory=${HOME}/cheri-cornucopia/out/mrs-revoke_ls_offload --mrs/offload-quarantine --mrs/concurrent-revocation-passes=1 --mrs/load-side-revocation
  ```

Adding `--mrs/print-caprevoke` will build a wrapper which reports statistics gathered by the kernel each revocation pass.
