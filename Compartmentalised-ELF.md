For the forward-looking linker-based approach, see https://github.com/CTSRD-CHERI/cheripedia/wiki/ELF-Compartments

Below is the description of the layout of ELF files produced by `objcopy -T`, as implemented in the c18n-objcopy branch.

The fundamental reason behind the format is that code typically uses PC-relative addressing (we could use the Descriptor ABI, which uses something similar to MIPS’ base pointer instead - but we don’t want to, for reasons that are outside of scope.)  Thus, every compartment needs to be mapped as a singular, contiguous piece of address space, with code and its data packed together and separate from other compartments, so that the whole compartment fits within the bounds set on PCC.

An ELF file contains bits of executable along with information required to map it into memory, perform relocations, and miscellaneous additional data for debuggers and such.  For executables and libraries, the central data structure is the program header table, aka PHDRs, aka segments.  It tells the kernel and rtld(1) what to map and where.  A typical PHDRs for a shared library would look like this:

```
% llvm-readelf -l /lib/libutil.so.9  

Elf file type is DYN (Shared object file)
Entry point 0x0
There are 10 program headers, starting at offset 64

Program Headers:
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  PHDR           0x000040 0x0000000000000040 0x0000000000000040 0x000230 0x000230 R   0x8
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x008d0c 0x008d0c R   0x10000
  LOAD           0x008d0c 0x0000000000018d0c 0x0000000000018d0c 0x00aee4 0x00aee4 R E 0x10000
  LOAD           0x013bf0 0x0000000000033bf0 0x0000000000033bf0 0x001660 0x001660 RW  0x10000
  LOAD           0x015250 0x0000000000045250 0x0000000000045250 0x000e30 0x002d64 RW  0x10000
  DYNAMIC        0x015060 0x0000000000035060 0x0000000000035060 0x000160 0x000160 RW  0x8
  GNU_RELRO      0x013bf0 0x0000000000033bf0 0x0000000000033bf0 0x001660 0x001660 R   0x1
  GNU_EH_FRAME   0x007260 0x0000000000007260 0x0000000000007260 0x0003d4 0x0003d4 R   0x4
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x0
  NOTE           0x000280 0x0000000000000280 0x0000000000000280 0x000030 0x000030 R   0x4
```

There are 10 segments; those of LOAD type specify that FileSiz bytes starting at file Offset are to be mapped at a specified VirtAddr.  You can see that the second LOAD segment is executable (the “E” flag); the one before is only readable (“R”), while the one following is also writable (“RW”).  The binary is PIE, which means kernel and rtld can map those segments at different VirtAddr, but because the code uses PC-relative addressing, all loadable segments must be mapped at fixed offsets.  I.e. we can shift them up and down in memory as we like, but we need to shift them all by the same offset.

You will see the same layout with the same ten segments in every typical library.  When linking object files, lld(1) merges their text and data together; ie all the executable .text will get packed into a single piece pointed to by a single LOAD entry; same goes for data, so it will end up mapped into memory like this: 

```
| .1.text | .2.text | .1.data | .2.data |  
```

If we used this format for compartments, then code running compartment 2 would be able to use PC-relative accesses to touch other compartment 1’s data that happens to be within its PC bounds.

Instead we want to map them like this:

```
| 1.text | .1.data | .2.text | .2.data | 
```

Here’s an example of ELF file merged from three shared objects, which would correspond to three compartments:

```
% llvm-readelf -l libAB.so

Elf file type is DYN (Shared object file)
Entry point 0x0
There are 20 program headers, starting at offset 2260344

Program Headers:
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  PHDR           0x227d78 0x0000000000000040 0x0000000000000040 0x000460 0x000460 R   0x8
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x00049c 0x00049c R   0x10000
  LOAD           0x00049c 0x000000000001049c 0x000000000001049c 0x000074 0x000074 R E 0x10000
  LOAD           0x000510 0x0000000000020510 0x0000000000020510 0x000190 0x000190 RW  0x10000
  LOAD           0x0006a0 0x00000000000306a0 0x00000000000306a0 0x000060 0x000060 RW  0x10000
  DYNAMIC        0x000530 0x0000000000020530 0x0000000000020530 0x000150 0x000150 RW  0x8
  GNU_RELRO      0x000510 0x0000000000020510 0x0000000000020510 0x000190 0x000af0 R   0x1
  GNU_EH_FRAME   0x000428 0x0000000000000428 0x0000000000000428 0x00001c 0x00001c R   0x4
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x0
  NOTE           0x000280 0x0000000000000280 0x0000000000000280 0x000030 0x000030 R   0x4
  LOAD           0x100000 0x0000000000100000 0x0000000000100000 0x00049c 0x00049c R   0x10000
  LOAD           0x10049c 0x000000000011049c 0x000000000011049c 0x000074 0x000074 R E 0x10000
  LOAD           0x100510 0x0000000000120510 0x0000000000120510 0x000190 0x000190 RW  0x10000
  LOAD           0x1006a0 0x00000000001306a0 0x00000000001306a0 0x000060 0x000060 RW  0x10000
  DYNAMIC        0x100530 0x0000000000120530 0x0000000000120530 0x000150 0x000150 RW  0x8
  LOAD           0x200000 0x0000000000200000 0x0000000000200000 0x008d0c 0x008d0c R   0x10000
  LOAD           0x208d0c 0x0000000000218d0c 0x0000000000218d0c 0x00aee4 0x00aee4 R E 0x10000
  LOAD           0x213bf0 0x0000000000233bf0 0x0000000000233bf0 0x001660 0x001660 RW  0x10000
  LOAD           0x215250 0x0000000000245250 0x0000000000245250 0x000e30 0x002d64 RW  0x10000
  DYNAMIC        0x215060 0x0000000000235060 0x0000000000235060 0x000160 0x000160 RW  0x8
```

As you can see there are many more segments: each compartment has its own executable (“E”) code and its data segments next to it.  The way `objcopy -T` works is by “extracting” contents from one shared object file and injecting it into another, adding PHDRs as required. 
In ELF, there’s another data structure orthogonal to segments: sections.  They aren’t really used during runtime, but they are still maintained because they make it easier to figure out what’s inside the ELF file.  When transplanting, objcopy(1) prepends a number to section names, so eg “.text” becomes “.1.text”.  You can see how segments and sections correspond to one another:

```
  Section to Segment mapping:
  Segment Sections...
   00     
   01     .note.cheri .dynsym .gnu.version .gnu.version_r .gnu.hash .hash .dynstr .rela.dyn .rela.plt .rodata .eh_frame_hdr .eh_frame 
   02     .text .plt 
   03     .fini_array .data.rel.ro .dynamic .got 
   04     .data .got.plt 
   05     .dynamic 
   06     .fini_array .data.rel.ro .dynamic .got 
   07     .eh_frame_hdr 
   08     
   09     .note.cheri 
   10     .1.rodata .1.eh_frame_hdr .1.eh_frame 
   11     .1.text .1.plt 
   12     .1.data.rel.ro .1.dynamic .1.got 
   13     .1.data .1.got.plt 
   14     .1.dynamic 
   15     .2.rodata .2.eh_frame_hdr .2.eh_frame 
   16     .2.text .2.plt 
   17     .2.data.rel.ro .2.dynamic .2.got 
   18     .2.data .2.got.plt 
   19     .2.dynamic 
   None   .debug_abbrev .debug_info .debug_str .comment .debug_line .shstrtab .1.debug_abbrev .1.debug_info .1.debug_str .1.comment .1.debug_line .2.comment .2.gnu_debuglink .symtab .strtab 
```

XXX We will need to add metadata for rtld(1) to understand which program headers correspond to which compartment.  The format is not decided yet.  

XXX We'll likely need to adjust the actual section contents where they depend on the file offset.

XXX Typically, rtld(1) will do one mmap(2) for every LOAD entry.  This won’t scale.  It should be possible to modify the ELF format so that memory layout corresponds 1:1 to file layout.  We’ll lose BSS, wasting some disk space, but in return we could then map the whole executable with a single (writable and executable) mmap(2).  As it is now, the compiler inserts a weird padding between text and data; using ‘-omagic’ makes it right.
