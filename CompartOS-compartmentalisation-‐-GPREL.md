# Introduction

CompartOS is a CHERI-based compartmentalisation model contributed part of Hesham's [PhD thesis](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-976.pdf). It is completely GPREL (as opposed to PCREL) and has been implemented in [CheriFreeRTOS](https://arxiv.org/abs/2206.02852) and [CHERI-Linux](https://dl.gi.de/server/api/core/bitstreams/4dd0c87e-9f9b-4762-9653-07fa7a230ab9/content). Compartments are linkage modules which means they could be static (as in CheriFreeRTOS) or dynamic libraries, or kernel modules (as in CHERI-Linux).

# References

1. Almatary, Hesham. CHERI compartmentalisation for embedded systems. Diss. 2022.
2. Almatary, Hesham, et al. "CompartOS: CHERI compartmentalization for embedded systems." arXiv preprint arXiv:2206.02852 (2022).
3. Almatary, Hesham, Alfredo Mazzinghi, and Robert NM Watson. "Case Study: Securing MMU-less Linux Using CHERI." SE 2024-Companion. Gesellschaft für Informatik eV, 2024.
4. CheriFreeRTOS repo(s) -- including all submodules and libraries: https://github.com/CTSRD-CHERI/FreeRTOS/tree/hmka2
    * Runtime linker: https://github.com/CTSRD-CHERI/FreeRTOS-Labs-libdl/tree/master
5. LLVM GPREL changes: https://github.com/CTSRD-CHERI/llvm-project/tree/cherifreertos-gprel-dev-rebase
6. GDB changes for stack tracing and debugging: https://github.com/CTSRD-CHERI/gdb/tree/hmka2
7. Linux repos:
    * Linux kernel: https://gitlab.com/hmka/cherilinux/
    * Runtime linker: https://github.com/heshamelmatary/uldso




