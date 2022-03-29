Morello boards' UEFI firmware supports netboot (with DHCP and HTTP) as of [revision 1.4](https://git.morello-project.org/morello/manifest/-/tree/morello/release-1.4).
Here is at least one way of taking advantage of that fact.
(It also appears to support the older PXE boot mechanisms, but here's to the modern world or something.)

# Prerequisites

* A Morello Board (naturally enough)

* A MFS kernel from `cheribuild`'s `cheribsd-mfs-root-kernel-morello-purecap` target, usually one of
  * `~/cheri/output/kernel-morello-purecap.GENERIC-MORELLO-MFS-ROOT` (purecap userspace, hybrid kernel)
  * `~/cheri/output/kernel-morello-purecap.GENERIC-MORELLO-PURECAP-MFS-ROOT` (both kernel and userspace purecap)

* A subset of the contents of `/boot`, usually `~/cheri/output/rootfs-morello-purecap/boot`:
  * `/boot/loader.efi`
  * `/boot/lua/*`
  * `/boot/defaults/loader.conf`

# One-time Setup

1. Until there is a 1.4 (or later) binary release of the [Morello SoC Firmware files](https://git.morello-project.org/morello/board-firmware/-/tree/morello/mainline/SOFTWARE), you will have to build your own.
   See [Arm's documentation](https://git.morello-project.org/morello/docs/-/blob/morello/mainline/user-guide.rst) but don't despair,
   you need only build the [Firmware](https://git.morello-project.org/morello/docs/-/blob/morello/mainline/user-guide.rst#firmware-only) not all of Android.

2. Serve the subset of `/boot` above over HTTP, perhaps out of `~/public_html` if you can.
   We assume that `http://example.com:8080/foo/boot/loader.efi` maps to the `loader.efi` binary above.
   Serve the MFS kernel as `${bar}/boot/kernel/kernel` where `loader.efi` is at `${foo}/boot/loader.efi`.

3. If you have control of your network's DHCP server, it *should* be possible to configure it to serve a particular file to the board.
   This slightly simplifies the steps below, but we proceed assuming that the DHCP server is a black box.
   (If it isn't, you will want to have the server *send* a DHCP Vendor Class Identifier, option 60, of `HTTPClient`, in addition to the path to `loader.efi` -- see below -- as the boot file name.)

   This has not yet been tested, to the best of the author's knowledge.

# Operation

Tragically, the board does not actually store UEFI variables in NVRAM, so these steps must be repeated every boot.

1. Boot the Morello board and when it (on the AP0 UART) says "Press ESCAPE for boot options", take it up on the offer.

2. Make your way through the menu system to the network device by selecting `Device Manager`, `Network Device List`, and then the only network device available (listed using its MAC address).

3. Configure network addressing (e.g., IPv4 DHCP) appropriately by using the `VLAN Configuration`, `IPv4 Network Configuration`, and `IPv6 Network Configuration` menu entries.

   The board should configure the network in the background.
   If you are in doubt, drop to the `UEFI Shell` boot menu entry (see below) and run `ifconfig -l eth0`.

4. If you have not configured your DHCP server to serve a URI, use the `HTTP Boot Configuration` menu entry to create a new boot menu entry.

   1. By default, it will be named just `UEFI HTTP` *without suffix*.  Feel free to adjust the description.
   2. Select v4 or v6 for reaching the HTTP server.
   3. Enter `http://example.com:8080/foo/boot/loader.efi` into the URI field.  The UART does not have flow control enabled, so don't paste!
   4. Hit `F10` to save, then `Y` at the confirmation prompt.
   5. Back out of the submenus using `Esc` (each will take a moment, don't panic) and select `Boot Manager`.

5. In the `Boot Manager` list, select the `UEFI HTTP` entry you created above
   (or `UEFI HTTPv4` or `UEFI HTTPv6` if you have control over your network's DHCP server).

6. In a few moments, and with perhaps an abundance of debugging spew, you will be at the beastie loader menu.
   Letting the system boot will see the CheriBSD system bring up `sshd` and drop to a root prompt.

   You can customize the loader's behaviour with a `loader.conf.local` next to `loader.efi`.

# Automation

Soon (TM)?