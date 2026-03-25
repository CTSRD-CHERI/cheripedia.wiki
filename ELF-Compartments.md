# Static Linker Changes (lld)

This is a description of the approach used in the `c18n_policy` branches of [CHERI LLVM](https://github.com/CTSRD-CHERI/llvm-project/tree/c18n_policy) ([diff](https://github.com/CTSRD-CHERI/llvm-project/compare/dev...c18n_policy)) and [Morello LLVM](https://git.morello-project.org/morello/llvm-project/-/tree/c18n_policy) ([diff](https://git.morello-project.org/morello/llvm-project/-/compare/morello%2Fdev...c18n_policy?from_project_id=39&straight=false)) to create multiple compartments inside of an ELF executable or shared object.  Each ELF file contains at least one compartment (the "default" compartment) as well as zero or more named compartments.

Text and data sections from input ELF object files can be assigned to compartments.  lld merges these together and groups its output sections by compartment.  lld also constructs distinct output sections such as GOTs and PLTs for each compartment.  Each GOT only contains slots (and associated relocations) for symbols required by that compartment.

Each named compartment is described by one or more `PT_C18N_NAME` ELF program headers giving the address range of a set of symbols belonging to a compartment.  The `ph_paddr` field of this program header does not contain a physical address.  Instead, it contains an offset into a new `.c18nstrtab` string table giving the name of the compartment.  The `.c18nstrtab` table is identified by a pair of new entries in `.dynamic`: `DT_C18N_STRTAB` gives the table's address, and `DT_C18N_STRTABSZ` gives the tables length.

Each PLT and its associated GOT are enumerated by a distinct tuple of `DT_JMPREL`, `DT_PLTGOT`, and `DT_PLTRELSZ` entries in the ELF dynamic section.

In addition, each compartment may have its own `PT_GNU_RELRO` ELF program header if the compartment contains one or more relro sections.

Finally, a new `PT_CHERI_PCC` ELF program header provides the PCC bounds needed for each compartment.  Since PCC bounds do not necessarily need to cover an entire compartment, the sections covered by `PT_CHERI_PCC` for a compartment should be a subset of one of the `PT_C18N_NAME` segments for compartments other than the default compartment.  lld ensures that PCC bounds are exactly representable by aligning the first ELF section covered by each PCC bounds as well as the ELF section after the last ELF section covered.  This can result in a padding gap at the end of a `PT_CHERI_PCC` that is not associated with any ELF section.  Note that this padding is not included in `PT_C18N_NAME` if it occurs at the end of a compartment.  `PT_CHERI_PCC` for the default compartment should not overlap with any `PT_C18N_NAME` program headers.
> **NOTE:** This is provided for all compartments including the default compartment.  Prior to this change, PCC capabilities had the bounds of the entire object (binary or shared library) on both Morello and CHERI-RISC-V.  After this change, PCC capabilities are now always constrained to a subset of addresses for the containing compartment.  This affects not just objects with multiple compartments, but every binary and library since the PCC bounds for the default compartment are narrower than "the entire object".

The assignment of input sections to compartments is dictated by one more or JSON policy files passed to lld via the `--compartment-policy` linker flag.  The format of this policy file is described [here](ELF-Compartmentalization-Policy-Language).

# Runtime Loader Changes (rtld)
In CheriBSD, the userspace runtime loader has been modified to support compartmentalized binaries.  This required a few different changes:

* A new Plt_Entry structure contains the information about a PLT including its associated GOT and PLT as well as a back pointer to the associated Obj_Entry.  The reserved entries at the start of the GOT used by the PLT0 stub now store a pointer to the relevant Plt_Entry structure instead of the Obj_Entry pointer. ([6210bc2](https://github.com/CTSRD-CHERI/cheribsd/commit/6210bc2c2166cace54f8fd3c65f47a35e55f9136))

* Support for multiple PT_GNU_RELRO segments.  This was pretty trivial but just meant iterating over the program headers when adjusting relro mapping permissions for an object.  This has also been merged upstream into FreeBD. ([34ea0d6](https://github.com/CTSRD-CHERI/cheribsd/commit/34ea0d66106179ca9b744c72a45df158f7eaa103))

* Support for PT_CHERI_PCC.  This required storing an array of suitable PCC capabilities in each Obj_Entry.  When deriving a capability for a code pointer, rtld now calls a helper function to find a suitable PCC capability containing the desired target address rather than using obj->text_rodata_cap directly. ([1e885c7](https://github.com/CTSRD-CHERI/cheribsd/commit/1e885c746c5d25687af514ce15d9dc2becb9062e))

* Support for PT_C18N_NAME.  When library compartmentalization is enabled, sub-library compartments are assigned unique compartment IDs and trampolines are used for calls between compartments within the same library. ([336707d](https://github.com/CTSRD-CHERI/cheribsd/commit/336707d3a0588007d70b690c143667e2004ac0b8), [70bde93](https://github.com/CTSRD-CHERI/cheribsd/commit/70bde93065cfda45c9c2e3a62505bbc7d8e9d648))

# Test Library (libmultigot) (Historical)

> **NOTE:** This section is a bit stale.  It does not show C18N_NAME segments, and CHERI-RISC-V now supports PLTs and lazy symbol resolution.  c18n policies are also now used in CheriBSD directly, and the lld changes include several tests that generate small DSOs that can be examined with objdump and readelf.

For initial testing purposes, the [multi_gotplt](https://github.com/bsdjhb/cheribsd/tree/multi_gotplt) branch of CheriBSD includes a simple test library named libmultigot which is built with three named compartments: "crc32", "one", and "two".  When linked by lld for CHERI-RISC-V, we can see the following ELF sections:

```
There are 33 section headers, starting at offset 0x37e0:

Section Headers:
  [Nr] Name              Type             Address          Off    Size   ES   Lk Inf Al Flags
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

Here we can see that sections 20-21 belong to the "crc32" compartment, sections 22-23 to "one", sections 24-26 to "two", and the rest to the default compartment.  For the program headers, note the presence of a `PT_CHERI_PCC` segment for each compartment:

```
Elf file type is DYN (Shared object file)
Entry point 0x0
There are 20 program headers, starting at offset 64

Program Headers:
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  PHDR           0x000040 0x0000000000000040 0x0000000000000040 0x000460 0x000460 R   0x8
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x002ed0 0x002ed0 R   0x1000
  LOAD           0x002ed0 0x0000000000003ed0 0x0000000000003ed0 0x000060 0x000060 R E 0x1000
  LOAD           0x002f30 0x0000000000004f30 0x0000000000004f30 0x000140 0x000140 RW  0x1000
  LOAD           0x003070 0x0000000000006070 0x0000000000006070 0x000030 0x000034 RW  0x1000
  LOAD           0x0030a8 0x00000000000070a8 0x00000000000070a8 0x00019a 0x00019a R E 0x1000
  LOAD           0x003250 0x0000000000008250 0x0000000000008250 0x000090 0x000090 RW  0x1000
  LOAD           0x0032e0 0x00000000000092e0 0x00000000000092e0 0x00002e 0x00002e R E 0x1000
  LOAD           0x003310 0x000000000000a310 0x000000000000a310 0x000010 0x000010 RW  0x1000
  LOAD           0x003320 0x000000000000b320 0x000000000000b320 0x0000a0 0x0000a0 R E 0x1000
  LOAD           0x0033c0 0x000000000000c3c0 0x000000000000c3c0 0x000050 0x000050 RW  0x1000
  TLS            0x002f30 0x0000000000003f30 0x0000000000003f30 0x000000 0x000080 R   0x1
  DYNAMIC        0x002f40 0x0000000000004f40 0x0000000000004f40 0x000130 0x000130 RW  0x8
  GNU_RELRO      0x002f30 0x0000000000004f30 0x0000000000004f30 0x000140 0x0010d0 R   0x1
  CHERI_PCC      0x0007a0 0x00000000000007a0 0x00000000000007a0 0x002900 0x005900 R E 0x10
  CHERI_PCC      0x0030a8 0x00000000000070a8 0x00000000000070a8 0x000238 0x001238 R E 0x10
  CHERI_PCC      0x0032e0 0x00000000000092e0 0x00000000000092e0 0x000040 0x001040 R E 0x10
  CHERI_PCC      0x003320 0x000000000000b320 0x000000000000b320 0x0000f0 0x0010f0 R E 0x10
  GNU_EH_FRAME   0x002ba8 0x0000000000002ba8 0x0000000000002ba8 0x00003c 0x00003c R   0x4
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x0

 Section to Segment mapping:
  Segment Sections...
   00     
   01     .dynsym .gnu.version .gnu.version_r .gnu.hash .hash .dynstr .rela.dyn .rodata .eh_frame_hdr .eh_frame __cap_relocs 
   02     .text .plt 
   03     .fini_array .dynamic 
   04     .data .captable .bss 
   05     .text.crc32 
   06     .captable.crc32 
   07     .text.one 
   08     .captable.one 
   09     .text.two .plt.two 
   10     .captable.two 
   11     .tbss 
   12     .dynamic 
   13     .fini_array .dynamic 
   14     .rodata .eh_frame_hdr .eh_frame __cap_relocs .text .plt .fini_array .dynamic .data .captable 
   15     .text.crc32 .captable.crc32 
   16     .text.one .captable.one 
   17     .text.two .plt.two .captable.two 
   18     .eh_frame_hdr 
   19     
   None   .comment .riscv.attributes .symtab .shstrtab .strtab .gnu_debuglink 
```

Currently, CHERI RISC-V does not support lazy binding of PLT stub targets, as such there are no entries for PLTs in the dynamic section and no `PT_GNU_RELRO` segments for the non-default compartment.  However, if this library is built for the non-CHERI amd64 architecture, both of those are present:

```
Elf file type is DYN (Shared object file)
Entry point 0x0
There are 22 program headers, starting at offset 64

Program Headers:
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  PHDR           0x000040 0x0000000000000040 0x0000000000000040 0x0004d0 0x0004d0 R   0x8
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x002b04 0x002b04 R   0x1000
  LOAD           0x002b10 0x0000000000003b10 0x0000000000003b10 0x000100 0x000100 R E 0x1000
  LOAD           0x002c10 0x0000000000004c10 0x0000000000004c10 0x000200 0x000200 RW  0x1000
  LOAD           0x002e10 0x0000000000005e10 0x0000000000005e10 0x000030 0x000034 RW  0x1000
  LOAD           0x002e50 0x0000000000006e50 0x0000000000006e50 0x00021e 0x00021e R E 0x1000
  LOAD           0x003070 0x0000000000008070 0x0000000000008070 0x000010 0x000010 RW  0x1000
  LOAD           0x003080 0x0000000000009080 0x0000000000009080 0x00002f 0x00002f R E 0x1000
  LOAD           0x0030b0 0x000000000000a0b0 0x000000000000a0b0 0x000018 0x000018 RW  0x1000
  LOAD           0x0030c8 0x000000000000b0c8 0x000000000000b0c8 0x000030 0x000030 R   0x1000
  LOAD           0x003100 0x000000000000c100 0x000000000000c100 0x000090 0x000090 R E 0x1000
  LOAD           0x003190 0x000000000000d190 0x000000000000d190 0x000018 0x000018 RW  0x1000
  LOAD           0x0031a8 0x000000000000e1a8 0x000000000000e1a8 0x000028 0x000028 RW  0x1000
  TLS            0x002c10 0x0000000000003c10 0x0000000000003c10 0x000000 0x000080 R   0x10
  DYNAMIC        0x002c40 0x0000000000004c40 0x0000000000004c40 0x0001b0 0x0001b0 RW  0x8
  GNU_RELRO      0x002c10 0x0000000000004c10 0x0000000000004c10 0x000200 0x0003f0 R   0x1
  GNU_RELRO      0x003070 0x0000000000008070 0x0000000000008070 0x000010 0x000f90 R   0x1
  GNU_RELRO      0x0030b0 0x000000000000a0b0 0x000000000000a0b0 0x000018 0x000f50 R   0x1
  GNU_RELRO      0x003190 0x000000000000d190 0x000000000000d190 0x000018 0x000e70 R   0x1
  GNU_EH_FRAME   0x002968 0x0000000000002968 0x0000000000002968 0x00004c 0x00004c R   0x4
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x0
  NOTE           0x000510 0x0000000000000510 0x0000000000000510 0x000034 0x000034 R   0x4

 Section to Segment mapping:
  Segment Sections...
   00     
   01     .note.tag .dynsym .gnu.version .gnu.version_r .gnu.hash .hash .dynstr .rela.dyn .rela.plt .rodata .eh_frame_hdr .eh_frame 
   02     .text .init .fini .plt 
   03     .ctors .dtors .jcr .init_array .dynamic .got 
   04     .data .got.plt .bss 
   05     .text.crc32 
   06     .got.crc32 
   07     .text.one 
   08     .got.one 
   09     .rela.plt.two 
   10     .text.two .plt.two 
   11     .got.two 
   12     .got.plt.two 
   13     .tbss 
   14     .dynamic 
   15     .ctors .dtors .jcr .init_array .dynamic .got 
   16     .got.crc32 
   17     .got.one 
   18     .got.two 
   19     .eh_frame_hdr 
   20     
   21     .note.tag 
   None   .comment .symtab .shstrtab .strtab .gnu_debuglink 
```

The amd64 version also includes multiple PLT entries in the dynamic section:

```
Dynamic section at offset 0x2c40 contains 27 entries:
  Tag                Type           Name/Value
  0x0000000000000001 (NEEDED)       Shared library: [libc.so.7]
  0x000000000000000e (SONAME)       Library soname: [libmultigot.so.5]
  0x0000000000000007 (RELA)         0x840
  0x0000000000000008 (RELASZ)       240 (bytes)
  0x0000000000000009 (RELAENT)      24 (bytes)
  0x000000006ffffff9 (RELACOUNT)    2
  0x0000000000000017 (JMPREL)       0x930
  0x0000000000000002 (PLTRELSZ)     48 (bytes)
  0x0000000000000003 (PLTGOT)       0x5e18
  0x0000000000000017 (JMPREL)       0xb0c8
  0x0000000000000002 (PLTRELSZ)     48 (bytes)
  0x0000000000000003 (PLTGOT)       0xe1a8
  0x0000000000000014 (PLTREL)       RELA
  0x0000000000000006 (SYMTAB)       0x548
  0x000000000000000b (SYMENT)       24 (bytes)
  0x0000000000000005 (STRTAB)       0x778
  0x000000000000000a (STRSZ)        193 (bytes)
  0x000000006ffffef5 (GNU_HASH)     0x6c0
  0x0000000000000004 (HASH)         0x708
  0x0000000000000019 (INIT_ARRAY)   0x4c38
  0x000000000000001b (INIT_ARRAYSZ) 8 (bytes)
  0x000000000000000c (INIT)         0x3bbc
  0x000000000000000d (FINI)         0x3bc8
  0x000000006ffffff0 (VERSYM)       0x680
  0x000000006ffffffe (VERNEED)      0x69c
  0x000000006fffffff (VERNEEDNUM)   1
  0x0000000000000000 (NULL)         0x0
```

# Future Work

- Support for dynamic linkage policy

  This will require extending the JSON format to support enumerating the permissions / ACLs for how compartments can interact with symbols passed to the static linker.  The static linker needs to pass this information along to the runtime loader.  One possible scheme for this is sketched out below:

  For CHERI compartments, policy enforcement centers on how to populate GOT entries (can a GOT entry be populated based on the symbol a relocation points to, what permissions can the capability stored in that GOT entry contain, and do code pointers indirect through a trampoline).  This means that ultimately the subject of each decision is the GOT entry (which can be named by its address) and the target the GOT entry points to (which can also be named by its address).  Note that in some cases, targets of GOT entries are not associated with a named symbol (but instead are just relative to the base of the current object).

  However, policies are more usefully expressed using names, either of symbols, or of compartments.  To handle arbitrary addresses, the `PT_C18N_NAME` program headers can be used to map addresses to compartment names.

  In practice, the subject of a rule will always be a compartment rather than a function since all functions within a compartment share the same collective rights as represented in the compartment's GOTs.  And the address of the GOT entry can be mapped to a compartment name.  The target of a GOT entry can be named either by a symbol (if the associated ELF relocation references a symbol) or by the compartment containing the definition of that symbol.

  The ACL rules themselves could be encoded in a compact, binary format as a table of fixed-length entries in a new `.c18nacl` section with a new section type `SHT_C18N_ACL`.  Each entry would contain a structure along the lines of:

  ```
  struct {
     Elf_Word   acl_subject;
     Elf_Word   acl_object;
     Elf_Word   acl_perms;
  } Elf_Acl;
  ```

  Where individual flags in the `permissions` word would include Read, Write, and Execute bits as well as an additional bit to determine the type of `object` (either compartment or symbol).  Both `symbol` and `object` would contain indices to strings stored in the string table.  This table would need to be part of a read-only loadable segment in the object file similar to the string table.  The table would be identified by an additional set of dynamic entries giving the address (`DT_C18N_ACL`) and size (`DT_C18N_ACLSZ`) that can be consumed by the runtime loader.

  This static linker side of this scheme is currently implemented in the `c18n_acl` branches in CHERI and Morello LLVM.

  However, this scheme require the dynamic linker to re-parse work already handled by the static linker when populating GOT entries.  For relative relocations, the static linker is already able to enforce ACL rules at runtime by restricting the permissions (via capreloc or the permissions word in Morello's fragment format).  A simpler scheme would be to adopt additional relocation types to indicate the effective permissions of capabilities, current just one to request read-only capabilities for writable data (due to a "read-only" ACL).

  In addition, there is a potential desire to turn ACL violations into runtime failures rather than link time failures.  This could be accomplished in the second scheme by defining another relocation type that uses empty permissions.

- Compartment Properties

  There appears to be a need for compartment "properties" to describe other compartment-wide properties that are not well-suited to ACL rules.  For example, it may be desirable to tag certain compartments as requiring Morello's Executive permission, or to tag compartments as safe to use without trampolines (e.g. the compartment containing the definition of memcpy()).  This would be supported by a new "properties" array under each compartment containing either a list of keys (or probably key-value pairs).  The property name (and value) strings would not be parsed directly by lld, but passed through to the dynamic linker for interpretation.  The strings would be added to the `.c18nstrtab` string table, and a new table (likely identified by a new pair of dynamic entries such as `DT_C18N_PROPERTY[SZ]`) would contain a structure of 3 words each of which would be an offset into the string table giving a compartment name, property name, and property value.
