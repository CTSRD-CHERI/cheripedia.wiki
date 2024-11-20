# Static Linker Changes (lld)

This is a description of the approach used in the [multi_pltgot](https://github.com/CTSRD-CHERI/llvm-project/compare/dev...bsdjhb:cheri-llvm-project:multi_gotplt) branch of CHERI LLVM to create multiple compartments inside of an ELF executable or shared object.  Each ELF file contains at least one compartment (the "default" compartment) as well as zero or more named compartments.

Text and relro sections from input ELF object files can be assigned to compartments.  lld merges these together and groups its output sections by compartment.  lld also constructs distinct output sections such as GOTs and PLTs for each compartment.  Each GOT only contains slots (and associated relocations) for symbols required by that compartment.

Each PLT and its associated GOT are enumerated by a distinct tuple of `DT_JMPREL`, `DT_PLTGOT`, and `DT_PLTRELSZ` entries in the ELF dynamic section.

In addition, each compartment may have its own `PT_GNU_RELRO` ELF program header if the compartment contains one or more relro sections.

Finally, a new `PT_CHERI_BOUNDS` ELF program header provides the PCC bounds needed for each compartment.  Note that this is provided for the default compartment so affects libraries and binaries without named compartments. 

# Runtime Loader Changes (rtld)
In the [multi_pltgot](https://github.com/CTSRD-CHERI/cheribsd/compare/dev...bsdjhb:cheribsd:multi_gotplt) branch of CheriBSD, the userspace runtime loader has been modified to support compartmentalized binaries.  This required a few different changes:

* A new Plt_Entry structure contains the information about a PLT including its associated GOT and PLT as well as a back pointer to the associated Obj_Entry.  The reserved entries at the start of the GOT used by the PLT0 stub now store a pointer to the relevant Plt_Entry structure instead of the Obj_Entry pointer.

* Support for multiple PT_GNU_RELRO segments.  This was pretty trivial but just meant iterating over the program headers when adjusting relro mapping permissions for an object.

* Support for PT_CHERI_BOUNDS.  This required storing an array of suitable PCC capabilities in each Obj_Entry.  When deriving a capability for a code pointer, rtld now calls a helper function to find a suitable PCC capability containing the desired target address rather than using obj->text_rodata_cap directly.

# Test Library (libmultigot)
For testing purposes this branch also includes a simple test library named libmultigot which is built with three named compartments: "crc32", "one", and "two".  When linked by lld for CHERI-RISC-V, we can see the following ELF sections:

```
There are 33 section headers, starting at offset 0x37e0:

Section Headers:
  [Nr] Name            Type            Address          Off    Size   ES   Lk Inf Al Flags
  [ 0]                   NULL             0000000000000000 000000 000000 00   0   0  0  [0000000000000000]: 
  [ 1] .dynsym           DYNSYM           00000000000004a0 0004a0 0000f0 18   6   1  8  [0000000000000002]: ALLOC
  [ 2] .gnu.version      VERSYM           0000000000000590 000590 000014 02   1   0  2  [0000000000000002]: ALLOC
  [ 3] .gnu.version_r    VERNEED          00000000000005a4 0005a4 000020 00   6   1  4  [0000000000000002]: ALLOC
  [ 4] .gnu.hash         GNU_HASH         00000000000005c8 0005c8 00003c 00   1   0  8  [0000000000000002]: ALLOC
  [ 5] .hash             HASH             0000000000000604 000604 000058 04   1   0  4  [0000000000000002]: ALLOC
  [ 6] .dynstr           STRTAB           000000000000065c 00065c 0000a1 00   0   0  1  [0000000000000002]: ALLOC
  [ 7] .rela.dyn         RELA             0000000000000700 000700 000090 18   1   0  8  [0000000000000002]: ALLOC
  [ 8] .rodata           PROGBITS         00000000000007a0 0007a0 002406 00   0   0  32 [0000000000000032]: ALLOC, MERGE, STRINGS
  [ 9] .eh_frame_hdr     PROGBITS         0000000000002ba8 002ba8 00003c 00   0   0  4  [0000000000000002]: ALLOC
  [10] .eh_frame         PROGBITS         0000000000002be8 002be8 0000dc 00   0   0  8  [0000000000000002]: ALLOC
  [11] __cap_relocs      PROGBITS         0000000000002cc8 002cc8 000208 28   0   0  8  [0000000000000002]: ALLOC
  [12] .text             PROGBITS         0000000000003ed0 002ed0 00002c 00   0   0  4  [0000000000000006]: ALLOC, EXEC
  [13] .plt              PROGBITS         0000000000003f00 002f00 000030 00   0   0  16 [0000000000000006]: ALLOC, EXEC
  [14] .tbss             NOBITS           0000000000003f30 002f30 000080 00   0   0  1  [0000000000000403]: WRITE, ALLOC, TLS
  [15] .fini_array       FINI_ARRAY       0000000000004f30 002f30 000010 00   0   0  16 [0000000000000003]: WRITE, ALLOC
  [16] .dynamic          DYNAMIC          0000000000004f40 002f40 000130 10   6   0  8  [0000000000000003]: WRITE, ALLOC
  [17] .data             PROGBITS         0000000000006070 003070 000010 00   0   0  16 [0000000000000003]: WRITE, ALLOC
  [18] .captable         PROGBITS         0000000000006080 003080 000020 10   0   0  16 [0000000000000003]: WRITE, ALLOC
  [19] .bss              NOBITS           00000000000060a0 0030a0 000004 00   0   0  32 [0000000000000003]: WRITE, ALLOC
  [20] .text.crc32       PROGBITS         00000000000070a8 0030a8 00019a 00   0   0  8  [0000000000000006]: ALLOC, EXEC
  [21] .captable.crc32   PROGBITS         0000000000008250 003250 000090 10   0   0  16 [0000000000000003]: WRITE, ALLOC
  [22] .text.one         PROGBITS         00000000000092e0 0032e0 00002e 00   0   0  8  [0000000000000006]: ALLOC, EXEC
  [23] .captable.one     PROGBITS         000000000000a310 003310 000010 10   0   0  16 [0000000000000003]: WRITE, ALLOC
  [24] .text.two         PROGBITS         000000000000b320 003320 000054 00   0   0  8  [0000000000000006]: ALLOC, EXEC
  [25] .plt.two          PROGBITS         000000000000b380 003380 000040 00   0   0  16 [0000000000000006]: ALLOC, EXEC
  [26] .captable.two     PROGBITS         000000000000c3c0 0033c0 000050 10   0   0  16 [0000000000000003]: WRITE, ALLOC
  [27] .comment          PROGBITS         0000000000000000 003410 000081 01   0   0  1  [0000000000000030]: MERGE, STRINGS
  [28] .riscv.attributes RISCV_ATTRIBUTES 0000000000000000 003491 00003f 00   0   0  1  [0000000000000000]: 
  [29] .symtab           SYMTAB           0000000000000000 0034d0 000120 18   31  3  8  [0000000000000000]: 
  [30] .shstrtab         STRTAB           0000000000000000 0035f0 000142 00   0   0  1  [0000000000000000]: 
  [31] .strtab           STRTAB           0000000000000000 003732 00008b 00   0   0  1  [0000000000000000]: 
  [32] .gnu_debuglink    PROGBITS         0000000000000000 0037c0 00001c 00   0   0  4  [0000000000000000]: 
```

Here we can see that sections 20-21 belong to the "crc32" compartment, sections 22-23 to "one", sections 24-26 to "two", and the rest to the default compartment.