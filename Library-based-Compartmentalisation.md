This guide contains instructions for using the library-based compartmentalisation prototype. For design rationale and technical details, refer to the documentation attached.

# Installation

Three binaries shipped in the default CheriBSD installation need to be substituted by modified versions. They are
* `/libexec/ld-elf.so.1`,
* `/lib/libc.so.7`, and
* `/lib/libthr.so.3`.

The modified binaries can be built as follows
* Switching to the branch containing the modifications
  ```
  git checkout compart
  ```
* Enter a `cheribuild` build envirionment
  ```
  ./cheribuild.py --buildenv cheribsd-morello-purecap
  ```
* `make` the binaries
  ```
  cd /libexec/rtld-elf && make
  cd /lib/libthr && make
  cd /lib/libc && make
  ```
* The built binaries are located in
  ```
  ~/cheri/build/cheribsd-morello-purecap-build/Users/dpgao/cheri/cheribsd/arm64.aarch64c/{bin,lib}
  ```

There is no need to actually replace the original binaries—the new binaries can be placed in alternative locations and used on-demand by modifying the relevant search paths. For example, we can put the new versions of
* `libc.so.7` and
* `libthr.so.3`

under `~/lib` and set the environment variable `LD_LIBRARY_PATH=~/lib`. Then these will be used instead of the ones in `/lib`.

Similarly, we can place `ld-elf.so.1` under `~/bin`, which is already part of `$PATH`. The reason for this will become apparent.

# Usage

Dynamically-linked applications can be started with library-based compartmentalisation by invoking it with the new linker. For example,
* `tmux attach`

becomes

* `ld-elf.so.1 $(which tmux) attach`.

# Limitations

## `setjmp/longjmp`

1. The generation counter-based safety mechanism is currently unused because it relies on Top-Byte Ignore (TBI), a feature unsupported by CheriBSD yet.
2. Proper error handling for malformed `longjmp` calls have not been implemented yet.