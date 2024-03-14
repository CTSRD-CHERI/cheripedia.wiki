This document gives an overview of additional tools for static and dynamic analysis that are available on Morello. These are geared towards exploit development and reverse engineering exercises on Morello.

# GEF: GDB Enhanced Features

GEF is a GDB Python script that enhances the debugging experience. It provides additional commands to assist exploit development and reverse engineering. A list of commands is provided at [the GEF project website](https://hugsy.github.io/gef/commands/aliases/).

GEF is modified to support Arm Morello architecture and understand capabilities. There is no CHERI RISC-V support.

## Installation

To install GEF with Arm Morello architecture support, you can either fetch the package from CheriBSD ports via `sudo pkg64 install gef-cheri`, or clone from [source](https://github.com/CTSRD-CHERI/gef.git).

To automatically load GEF when starting a GDB session, modify `~/.gdbinit` to include this line:
```sh
source /path/to/gef.py
```
For example, the default `/path/to/gef` is `/usr/local64/share/gef-cheri/gef.py` if you installed it via `sudo pkg64 install gef-cheri`.

Note that you must not load two `gef.py` scripts in your `.gdbinit` file. That is, you must not load [the original GEF](https://github.com/hugsy/gef) and the GEF version ported to CHERI at the same time.

## Extra plugins

Additional analysis commands can be added as plugins in a separate repository. It is recommended to install the plugins apart from the main GEF script because the GEF default heap analysis manager targets the default glibc memory allocator on Linux, while the default memory allocator on CheriBSD is jemalloc at the time of writing this.

To install GEF plugins with Arm Morello architecture support, you can either fetch the package via `sudo pkg64 install gef-cheri-plugins`, or clone from source. Then, add this line to `~/.gdbinit` to automatically load the plugins when starting a GDB session:
```sh
gef config gef.extra_plugins_dir /path/to/gef-plugins
```
For example, the default `/path/to/gef-plugins` is `/usr/local64/share/gef-cheri-plugins` if you installed it via `sudo pkg64 install gef-cheri-plugins`.

The list of additional commands are listed and briefly described in [the repository README](https://github.com/CTSRD-CHERI/gef-plugins).

# Ghidra

Ghidra is an open-source reverse engineering framework by the NSA. It provides features like disassembly, binary patching, decompilation, graphing, scripting and patch diffing. 

I extended Ghidra with the Morello ISA to support analysis of Morello purecap binaries. There is no CHERI RISC-V support.

## Installation

On CheriBSD, the easiest way is to install the package from CheriBSD ports by running `sudo pkg64 install ghidra-cheri`.

If you want to analyse Morello binaries on a platform other than CheriBSD, you must build Ghidra from source. 

## Build instructions

Follow the same instructions on [the official NSA Ghidra repository README](https://github.com/NationalSecurityAgency/ghidra?tab=readme-ov-file#build). You may need to `sudo pkg64 install gradle openjdk17` first.

## GUI analysis

If you installed `ghidra-cheri` via `pkg64 install`, you can open the Ghidra start menu GUI by running `ghidra-cheri` on your terminal. 

If you built Ghidra yourself (eg. by running `gradle buildGhidra`), you would need to unzip the compressed build at `build/dist/` in the Ghidra repository and run the `ghidraRun` script on the root directory of the compressed build. You can also run `gradle assembleAll` instead of `gradle buildGhidra` to skip the compression step.

## Headless analysis

When there's no GUI stack, you'd probably be looking at Ghidra's scripting API to programmatically analyse programs using Python or Java in headless mode. 

For example, we can use a Ghidra script to decompile a Morello binary and output the decompilation results to a file named `<program_name>-decompiled.c` (or `<function_name>-decompiled.c`, if the target function name to decompile is given).

```py
# file: decompile.py

from ghidra.app.decompiler import DecompileOptions
from ghidra.app.decompiler import DecompInterface
from ghidra.util.task import ConsoleTaskMonitor

# usage: decompile.py [funcname]

args = getScriptArgs()
target = ''
if len(args) == 0:
    target = 'all'
else:
    target = args[0] # ignore other args

monitor = ConsoleTaskMonitor()
program = getCurrentProgram()
options = DecompileOptions()
ifc = DecompInterface()
ifc.setOptions(options)
ifc.openProgram(program)

output = '// Decompiled by Ghidra\n'
# get all functions from listings
functionManager = program.getFunctionManager()
funcs = functionManager.getFunctions(True)

if target == 'all':
    # iterate over all functions
    for func in funcs:
        print('[*] Decompiling ' + func.getName())
        output += '/**********************************/\n'
        output += '//           FUNCTION               \n'
        output += '/**********************************/\n'
        results = ifc.decompileFunction(func, 0, monitor)
        output += results.getDecompiledFunction().getC()
        output += '\n'
else:
    found = False
    for func in funcs:
        if func.getName() == target:
            print('[*] Decompiling ' + func.getName())
            output += '/**********************************/\n'
            output += '//           FUNCTION               \n'
            output += '/**********************************/\n'
            results = ifc.decompileFunction(func, 0, monitor)
            output += results.getDecompiledFunction().getC()
            output += '\n'
            found = True
            break
    if not found: print('[!] ' + target + ' not found!')

# write the decompilation result in a file
outputname = program.getName() if target == 'all' else target
with open(outputname + '-decompiled.c', 'w') as fp:
    fp.write(output)
print('[*] Written to ' + outputname + '-decompiled.c')
```

Place the example Ghidra script `decompile.py` in a directory for Ghidra scripts, such as `~/ghidra_scripts`, and run:

```sh
# main() decompilation results in main-decompiled.c
ghidra-cheri-headless ~/ghidra_projects decomp -import ~/example-c64 -scriptPath ~/ghidra_scripts -postscript decompile.py main
```

Where `~/ghidra_projects` is the path to the directory where Ghidra projects are located, `decomp` is the name of the Ghidra project, `~/example-c64` is the path to the binary to be imported to the project and analysed, and `~/ghidra_scripts` is the directory that contains the `decompile.py` script. `postcript` instructs Ghidra to run the given script after Ghidra auto-analysis passes. 

If the Ghidra project already has imported the target binary, you should not import it again but instead work on the existing state saved in Ghidra project database by supplying the name of the binary to `-process`:
```sh
# Note that you specify the name of the binary as saved in the project database, not the path
ghidra-cheri-headless ~/ghidra_projects decomp -process example-c64 -scriptPath ~/ghidra_scripts -postscript decompile.py main
```

If you don't want to save the target binary in the Ghidra project, you should still specify a project path and name, but add `-readOnly`. It is recommended that large binaries are saved so that you don't duplicate analysis in each run.

More detailed documentation is available at https://github.com/CTSRD-CHERI/ghidra/blob/morello/main/Ghidra/RuntimeScripts/Common/support/analyzeHeadlessREADME.html.


<!-- Unicorn Engine -->

<!-- Pwntools -->
