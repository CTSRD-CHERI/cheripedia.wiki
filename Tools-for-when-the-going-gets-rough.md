It will be unsurprising to hear that all software has bugs or limitations.  For those (hopefully rare) moments when one falls off the smooth and happy path, there are some particularly useful tools not-quite-hidden around the CHERI ecosystem for cross-checking and debugging.

# Clang Crash Reducer

If `clang` crashes when compiling, it will (usually) leave copies of the failing input in /tmp.  Then, `~/cheri/build/llvm-project-build/bin/creduce_crash_testcase.py` (NB: in the LLVM *build* directory, not the SDK install path!) can take these inputs and attempt to minimize them with `creduce` and other tools.  Often the results are much, much shorter than the initial inputs and make it more clear to LLVM developers what's going on.

# Raw Capability Decoder

You may find yourself wanting to know exactly what a capability encodes; tools are sometimes prone to summary or elision of details for the sake of human readability in the common cases.  The https://github.com/CTSRD-CHERI/cheri-compressed-cap library (used by, e.g., CHERI qemu and LLVM) also has a small command-line utility for decoding capability bytes:

```
./decompress_c128_cap d17d00000659b944 0000003fbfdff940
Decompressing pesbt = d17d00000659b944, cursor = 0000003fbfdff940
Permissions: 0x17d
User Perms:  0xd
Base:        0x0000003fbfdff940
Offset:      0x0000000000000000
Cursor:      0x0000003fbfdff940
Length:     0x00000000000000020 
Top:        0x00000003fbfdff960 
Sealed:      0
OType:       0x3ffff (CC128_OTYPE_UNSEALED)
Flags:       0x0
Reserved:    0x0

Re-compressed pesbt = d17d00000659b944
```

`gdb` will suppress its internal pretty printing and produce the full 128-bit hex value of a capability when told to print in hex (e.g., with `p/x`).

A similar, nice, graphical tool for Morello is available at https://www.morello-project.org/capinfo/ ; its source repository includes a command-line tool as well.

# Raw Instruction Disassembly

Sometimes it's convenient to be able to turn a series of bytes into an instruction mnemonic.  This is especially true if new instructions have been introduced and not yet been propagated throughout the ecosystem.  So long as `llvm` understands the encoding, the following shell one-liners from Jess should do the right thing, where `0xAABBCCDDD` are the instruction bytes in question.

* For RISC-V, with `$CHERISDK` pointing to a CHERI-RISC-V SDK output directory from `cheribuild` (e.g. `~/cheri/out/sdk`):

      echo '.4byte 0xAABBCCDD' | $CHERISDK/bin/llvm-mc -triple riscv64 -mattr=+m,+a,+f,+d,+c,+xcheri -filetype=obj | $CHERISDK/bin/llvm-objdump -d -

   You can, of course, adjust the RISC-V extensions available to taste.

* For Morello, with `$MORELLOSDK` pointing analogously (e.g., `~/cheri/out/morello-sdk`):

      echo '.inst 0xAABBCCDD' | $MORELLOSDK/bin/llvm-mc -triple aarch64 -filetype=obj --mattr=+morello | $MORELLOSDK/bin/llvm-objdump -d - --mattr=+morello
