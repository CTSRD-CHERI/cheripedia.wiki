The CheriBSD 22.12 release includes baseline support for Cornucopia's temporal safety mechanisms in its userspace, and so it is no longer needed to [build everything from scratch](./HOWTO:-Build-and-run-with-heap-temporal-safety-("Cornucopia")) before being able to join in the fun.

## HEADS UP: Until merges have taken place...

The instructions below are written to describe the _intended_ eventual state of CheriBSD and the drop-in support for sweeping revocation.  However, at the time of this writing, there are still merges pending, and so some deviation is required:

- Until https://github.com/CTSRD-CHERI/cheribuild/pull/334 lands, the CHERI-RISC-V pre-built kernels are not expected to exist on download.cheribsd.org; you will have to build your own or use Morello (in hardware or emulation) in the interim.

- The relevant CheriBSD ports tree changes are pending as https://github.com/CTSRD-CHERI/cheribsd-ports/pull/76 ; until that lands, you can instead build the packages described below by pulling those commits into your ports tree `/usr/ports` and running

    (cd /usr/ports/devel/snmalloc-mrs; make install)
    (cd /usr/ports/devel/mrs; make install)

  The `devel/mrs` port comes in a variety of `FLAVORS`; use `make pretty-flavors-package-names` or look in the `Makefile` to see your options.

## Setup

- A Cornucopia-enabled kernel.

  - For Morello, fetch either (or both)
    - the [benchmark](https://download.cheribsd.org/snapshots/caprevoke/arm64/aarch64c/latest/ftp/kernel.GENERIC-MORELLO-CAPREVOKE-NODEBUG.txz) build
    - the [statistics collecting](https://download.cheribsd.org/snapshots/caprevoke/arm64/aarch64c/latest/ftp/kernel.GENERIC-MORELLO-CAPREVOKE.txz) build

    and unpack these into your machine's root filesystem (as root); for example:

        tar -C / --strip-components 1 -xf /path/to/kernel.GENERIC-MORELLO-CAPREVOKE.txz

  - For CHERI-RISC-V in QEMU, fetch either (or both)
    - the [benchmark](https://download.cheribsd.org/snapshots/caprevoke/riscv/riscv64/latest/ftp/kernel.CHERI-CAPREVOKE-QEMU-NODEBUG.txz) build
    - the [statistics collecting](https://download.cheribsd.org/snapshots/caprevoke/riscv/riscv64/latest/ftp/kernel.CHERI-CAPREVOKE-QEMU.txz) build

    and unpack these into your rootfs; for example:

        tar -C ~/cheri/output/rootfs-riscv64-purecap --strip-components 1 -xf /path/to/kernel.CHERI-CAPREVOKE-QEMU.txz

- A revocation-aware malloc heap implementation.  For the moment, this is achieved by combining the "malloc revocation shim" (`mrs`) and a mrs-adapted malloc.

  - There are two such mallocs, both packaged in CheriBSD ports: `devel/jemalloc-mrs` and `devel/snmalloc-mrs`.  These are also available in the CheriBSD `pkg64c` system, as, creatively enough, `jemalloc-mrs` and `snmalloc-mrs` packages.  The extensions to support `mrs` are not expected to introduce significant performance deltas relative to CHERI-aware `jemalloc` and `snmalloc` (the latter of which is available as `devel/snmalloc`, should you desire to experiment).

  - There are a variety of "mrs" "flavors" also packaged in CheriBSD ports (as `devel/mrs`).  These are available in the CheriBSD `pkg64c` system as well, as the various `mrs-*` packages.  You probably want to install `mrs-cornucopia_load` and perhaps `mrs-cornucopia_load_stats` if you want to dive deeper into revocation's performance characteristics.  The other package flavors encode polices and approaches explored in past papers: `mrs-cherivoke` is our initial proposal from [CHERIvoke](https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/201910micro-cheri-temporal-safety.pdf) and `mrs-cornucopia` encodes the concurrent strategy of [Cornucopia](https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/2020oakland-cornucopia.pdf).  They are packaged mostly for contrastive work and are no longer the favored approaches; there are `_stats` variants that, again, will be more verbose about their workings.

  Details and options aside, it should suffice to run something like `pkg64c install snmalloc-mrs mrs-cornucopia_load`.

## Running a program with a temporally-safe heap

So armed, boot your machine into the new kernel.  For Morello, use option 6 at the FreeBSD Beastie loader TUI to pick either `GENERIC-MORELLO-CAPREVOKE` or `GENERIC-MORELLO-CAPREVOKE-NODEBUG`.  For CHERI-RISC-V on QEMU, adjust the `-kernel` parameter to QEMU; if you're launching via `cheribuild`, instead adjust `--run/kernel-config`.  You can verify that the kernel is revocation-aware by running

    sysctl kern.features.cheri_revoke

If that responds with `kern.features.cheri_revoke: 1`, everything's good; if it fails with `sysctl: unknown oid 'kern.features.cheri_revoke'`, try again.

Then, put `mrs` and the underlying `malloc` on your environment's `LD_PRELOAD` to cause subsequent programs to run with a revoking malloc.  In `sh`-like shells, that can be accomplished with:

    LD_PRELOAD=/usr/local/lib/libmrs-cornucopia_load.so:/usr/local/lib/snmalloc-mrs/libsnmallocshim.so $PROG $ARGS

The `*_stats` variants of `mrs` are configured to announce their presence at startup, making it easy (or, at least, easier) to verify that the right thing has happened.  You should see something like

    mrs: version OFFLOAD_QUARANTINE LOAD_SIDE_REVOCATION QUARANTINE_RATIO=4 CONCURRENT_REVOCATION_PASSES=1 d77220664c077d0568019eeb5f4d1d1dacea5343

## Beneath the Hood

Please do get in touch if you would like to investigate revocation support and its implementation(s)!  Some useful places to look for more information include our papers

  - [CHERIvoke](https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/201910micro-cheri-temporal-safety.pdf)
  - [Cornucopia](https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/2020oakland-cornucopia.pdf)

and our code repositories

  - [the CheriBSD caprevoke branch](https://github.com/CTSRD-CHERI/cheribsd/tree/caprevoke)
  - [mrs](https://github.com/nwf-msr/mrs)
  - [snmalloc with mrs support](https://github.com/nwf-msr/snmalloc/tree/snmalloc2-mrs)