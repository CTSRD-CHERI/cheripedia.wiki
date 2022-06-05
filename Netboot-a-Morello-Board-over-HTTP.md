Morello boards' UEFI firmware supports netboot (with DHCP and HTTP) as of [revision 1.4](https://git.morello-project.org/morello/manifest/-/tree/morello/release-1.4).
Here is at least one way of taking advantage of that fact.
(It also appears to support the older PXE boot mechanisms, but here's to the modern world or something.)

There is automation tooling for this approach available at https://github.com/microsoft/msr-morello-automation

# Prerequisites

* A Morello Board (naturally enough)

* A MFS image from `cheribuild`'s `disk-image-mfs-root-morello-purecap` target, usually `~/cheri/output/cheribsd-mfs-root-morello-purecap.img`

* A subset of the contents of `/boot`, usually `~/cheri/output/rootfs-morello-purecap/boot`:
  * `/boot/loader_lua.efi`
  * `/boot/lua/*`
  * `/boot/defaults/loader.conf`

# One-time Setup

1. Be sure that your board is running version 1.4 or later of the [Morello SoC Firmware files](https://git.morello-project.org/morello/board-firmware/-/tree/morello/mainline/SOFTWARE).
   (Should you wish to build your own,
   see [Arm's documentation](https://git.morello-project.org/morello/docs/-/blob/morello/mainline/user-guide.rst) but don't despair,
   you need only build the [Firmware](https://git.morello-project.org/morello/docs/-/blob/morello/mainline/user-guide.rst#firmware-only) not all of Android.)

2. Serve the subset of `/boot` above over HTTP, perhaps out of `~/public_html` if you can.
   We assume that `http://example.com:8080/foo/boot/loader_lua.efi` maps to the `loader_lua.efi` binary above.
   Serve the MFS image as `${bar}/boot/mfs.img` where `loader_lua.efi` is at `${foo}/boot/loader_lua.efi`.

   Serve `/boot/loader.conf.local` containing these lines:

       mdroot_load="YES"
       mdroot_type="md_image"
       mdroot_name="/boot/mfs.img"
       rootdev="ufs:/dev/md0"

3. If you have control of your network's DHCP server, it *should* be possible to configure it to serve a particular file to the board.
   This slightly simplifies the steps below, but we proceed assuming that the DHCP server is a black box.
   (If it isn't, you will want to have the server *send* a DHCP Vendor Class Identifier, option 60, of `HTTPClient`, in addition to the path to `loader_lua.efi` -- see below -- as the boot file name.)

   This has not yet been tested, to the best of the author's knowledge.

4. Boot the Morello board and when it (on the AP0 UART) says "Press ESCAPE for boot options", take it up on the offer.

5. Make your way through the menu system to the network device by selecting `Device Manager`, `Network Device List`, and then the only network device available (listed using its MAC address).

6. Configure network addressing (e.g., IPv4 DHCP) appropriately by using the `VLAN Configuration`, `IPv4 Network Configuration`, and `IPv6 Network Configuration` menu entries.

   The board should configure the network in the background.
   If you are in doubt, drop to the `UEFI Shell` boot menu entry (see below) and run `ifconfig -l eth0`.

7. If you have not configured your DHCP server to serve a URI, use the `HTTP Boot Configuration` menu entry to create a new boot menu entry.

   1. By default, it will be named just `UEFI HTTP` *without suffix*.  Feel free to adjust the description.
   2. Select v4 or v6 for reaching the HTTP server.
   3. Enter `http://example.com:8080/foo/boot/loader_lua.efi` into the URI field.  The UART does not have flow control enabled, so don't paste!
   4. Hit `F10` to save, then `Y` at the confirmation prompt.
   5. Back out of the submenus using `Esc` (each will take a moment, don't panic) and select `Boot Manager`.

8. In the `Boot Manager` list, select the `UEFI HTTP` entry you created above
   (or `UEFI HTTPv4` or `UEFI HTTPv6` if you have control over your network's DHCP server).

9. In a few moments, and with perhaps an abundance of debugging spew, you will be at the beastie loader menu.
   Letting the system boot will see the CheriBSD system bring up `sshd` and drop to a root prompt.

   You can customize the loader's behaviour by further altering `loader.conf.local`.

# Operation

Having done all that, it should be the case that on subsequent reboots, the machine attempts to DHCP its primary interface and netboot happily without manual interaction.
You can change the machine's boot behavior by, again, taking "Press ESCAPE for boot options" up on its offer.