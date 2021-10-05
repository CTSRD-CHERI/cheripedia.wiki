This guide show you how to get started running FreeBSD on CHERI Toooba. Doing this in simulation take quite long, so this guide shows you how to run this on a VCU118.

# Machines with VCU118

There are a number of VCU118 FPGAs available in the Computer Laboratory.
For those with a raven login you can see a list of people who have it [via the CL Wiki](http://www.wiki.cl.cam.ac.uk/clwiki/CompArch/VCU118/BoardsIssued).

In case you have access to it, please lock your VCU118 before using it.
You can do this on the CTSRD/ECATS CHERI project slack in the `#vcu118-machines` channel.
For the reservations we use [yoinkbot](https://yoink.xyz/).
You can lock a resource using `/lock server_name` and release it again using `/release server_name`.
By default your reservation will last 24 hours, but you can extend this to two (or more) days by using `/lock server_name "msg" 2d`, or shortening it to 1 (or more) hours using the `/lock server_name "msg" 1h` command.

## Shared Servers
- `cat`: a beefy server
- `choisi`: server under jdw57's desk

## Personal Desktops
- `cassia`: hmka2's desktop machine

# Notes on Using Personal Desktops

* Please do not use/create scratch spaces on other people's personal desktops as this eats up their disk space.
* Also, build things on other servers or your machines then _scp_ them into your home directory (i.e., do not build things on people's personal desktops).
* To avoid contention, you may want to claim using a VCU118 machine on Slack and notify others when you are done with it.
You can also check the currently active sessions on a machine using the `who` command.

# Guide on Using Cat
For people that have access to the Computer Laboratory network of the University of Cambridge you can use the server `cat` which has a VCU118 attached to it.

## Prerequisites

- Have a University of Cambridge Raven account
- Have a Computer Laboratory account
- Have access to the `ctsrd-build` Jenkins
- Install `openocd`
- Install `python3` and the `pyserial` package
- A build of [the `riscv-gnu-toolchain`](https://github.com/riscv/riscv-gnu-toolchain.git)
- Be part of the `dialout` user group on cat

## SSH in
Get a Computer Laboratory kerberos token from within the University of Cambridge network (for example using the [VPN](https://help.uis.cam.ac.uk/service/network-services/remote-access/uis-vpn)). Make sure to replace `<crsid>` with your crsid:

`$ kinit <crsid>@DC.CL.CAM.AC.UK`

Then SSH into `cat`:

`$ ssh -K <crsid>@cat.cl.cam.ac.uk`

Check that you are part of the `dialout` group by using the following command:

`$ groups`

Please request access from `atm26` in case `dialout` is not listed.

## Download Requirements

Go to where you want your workspace to be. Download `cheri-build`:

`$ git clone https://github.com/CTSRD-CHERI/cheribuild.git`

Prepare the vcu118 folder:
```
$ mkdir vcu118
$ mkdir vcu118/jenkins
```

Download `design_1.bit` and `design_1.ltx` from `bluespec_cheri` P3 in [the gfe-synth Jenkins job](https://ctsrd-build.cl.cam.ac.uk/job/gfe-synth/Implementation=bluespec_cheri,Px=P3/lastSuccessfulBuild/artifact/vivado/soc_bluespec_p3/soc_bluespec_p3.runs/impl_1/).

Download `bbl-gfe-riscv64-purecap` for vanilla, hybrid or purecap CHERI kernels from [the BBL Jenkins artifacts](https://ctsrd-build.cl.cam.ac.uk/job/BBL/job/cheri_purecap/lastSuccessfulBuild/artifact/).

Look in the folder `artifacts-riscv64`, `artifacts-riscv64-hybrid` or `artifacts-riscv64-purecap` in [the CheriBSD-pipeline Jenkins job](https://ctsrd-build.cl.cam.ac.uk/job/CheriBSD-pipeline/job/dev/lastSuccessfulBuild/artifact/) to download your flavor of `kernel-riscv64*GFE-NODEBUG.xz`.
You must decompress this kernel image with the following command `$ unxz kernel-riscv64*GFE-NODEBUG.xz`.

If for some reason the build is currently unavailable, you can find an old working build located on `cat` in the following folder:
`/local/scratch/mv380/vcu118/jenkins75`

## Reprogramming and Running on the FPGA

From the root of your toolchain folder use the following commands to run FreeBSD on Toooba on the VCU118. Make sure to replace `<path-to-toolchain>` with the actual path to your [RISC-V toolchain](https://github.com/riscv/riscv-gnu-toolchain) (by default this is `/opt/riscv`). 
You may also need to change the location of `openocd` depending on where you have it installed.
If `openocd` is in your path you can find out where it is located by running `$ which openocd`.
```
$ cd cheribuild
$ export PATH=/local/ecad/xilinx/Vivado/2019.1/bin:$PATH
$ ./vcu118-run.py --bitfile ../vcu118/jenkins/design_1.bit --ltxfile ../vcu118/jenkins/design_1.ltx --bios ../vcu118/jenkins/bbl-gfe-riscv64-purecap --kernel ../vcu118/jenkins/kernel-riscv64-purecap.CHERI-GFE-NODEBUG --gdb <path-to-toolchain>/bin/riscv64-unknown-elf-gdb --openocd /usr/bin/openocd --num-cores <cores-in-bitfile>
```

(where `<cores-in-bitfile>` is likely 2 for CHERI-Toooba and 1 for everything else)

You should be using Vivado 2019.1 for this.
Using an older version of Vivado is likely to produce errors.
You can check the version of Vivado by using the following command: `$ vivado -help`

On `choisi` Vivado can be found in this path instead: `/local/scratch/jdw57/Xilinx/Vivado/2019.1/bin`

Once you get the picocom prompt, you can start running regular Unix commands.
Congratulations, you're running FreeBSD on the VCU118!

## Running without Reprogramming
In order to run a new kernel but without reprogramming the FPGA, use the following command:
```
$ ./vcu118-run.py --bios ../vcu118/jenkins/bbl-gfe-riscv64-purecap --kernel ../vcu118/jenkins/kernel-riscv64-purecap.CHERI-GFE-NODEBUG --gdb <path-to-toolchain>/bin/riscv64-unknown-elf-gdb --openocd /usr/bin/openocd --num-cores <cores-in-bitfile>
```

Also, you can just connect to the VCU118 as it is currently running with the following command:
```
$ ./vcu118-run.py console
```

## Transferring Files to BSD
If connected to DHCP server (e.g. router) - note the IP address reported (e.g. 10.88.88.2)

`dhclient xae0`

Else if connected directly to server (e.g. cat) - the IP address chosen arbitrary I think

`ifconfig xae0 10.88.88.2 netmask 255.255.255.0 up`

Then
```
mkdir /root/.ssh
cp /etc/ssh/ssh_host_rsa_key.pub /root/.ssh/authorized_keys
cat /etc/ssh/ssh_host_rsa_key
```

Save the output of 'cat' (the private key) on the host machine (e.g. as key.txt) and

`chmod 600 key.txt`

Then on the host:

`scp -r -i key.txt <host_source_dir> root@10.88.88.2:/tmp`

## Hints with errors
If the content on this wiki page becomes stale you might be able to check the `Execute Shell` part of [the cheribsd-gfe-run-fpga Jenkins job](https://ctsrd-build.cl.cam.ac.uk/job/cheribsd-gfe-run-fpga/configure).
