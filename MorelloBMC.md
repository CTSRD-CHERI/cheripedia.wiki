# Remote management

Morello boards lack a built-in remote management solution, such as IMPI, iLO or DRAC.  It is quite easy to build one using a BeagleBone Black to provide remote console access and a virtual USB thumbdrive that can be used to boot and install CheriBSD without having physical access to the board.

Required parts:

* BeagleBone Black
* MicroSD card
* MiniUSB (not MicroUSB) cable
* 5V, center-positive power supply
* Ethernet cable to connect BBB to the network

Preparations:

1. Fetch [stock ARM FreeBSD](https://download.freebsd.org/releases/arm/armv7/ISO-IMAGES/13.1/FreeBSD-13.1-RELEASE-arm-armv7-GENERICSD.img.xz)
1. Write the image directly to the SD card using software of choice, eg dd(1).
1. Connect BBB to the power supply and nothing else, and plug it into the wall.  You should see a faint blue LED inside the case.  If you don't, you probably need another power supply - and likely a new BBB.
1. Plug the SD card into BBB, connect BBB's ethernet to network, and connect a laptop to BBB's MicroUSB port.
1. Wait.  First boot on BBB will take a few minutes.  When it's finished you'll see a virtual USB serial console appear to the laptop.
1. Connect to that serial console; login 'root', password 'root'
1. Change root password, remove the default "freebsd" user and group
1. Configure BBB's ethernet as needed (typically by appending 'ifconfig_cpsw0="DHCP"' to /etc/rc.conf); for machines in the Lab it looks like this:

```
hostname="morello-bbb"
ifconfig_cpsw0="inet 128.232.18.37 netmask 255.255.255.0"
defaultrouter="128.232.18.1"
```

 You'll probably also need resolv.conf:

```
search cl.cam.ac.uk
nameserver 128.232.1.1
nameserver 128.232.1.2
nameserver 128.232.1.3
```

 9. Reboot the BBB, to set up networking
 9. Set the time via NTP:
```
ntpdate pool.ntp.org
```
10. Append "hw.usb.template=8" to /boot/loader.conf
10. Create an empty directory /var/cfumass/
11. Append "cfumass_enable=YES" to /etc/rc.conf
12. Copy CheriBSD installation image to /var/tmp/cfumass.img; this is the image that will be "served" to Morello board as virtual USB thumb drive.  For example:
```
fetch https://download.cheribsd.org/releases/arm64/aarch64c/22.12/cheribsd-memstick-arm64-aarch64c-22.12.img.xz
unxz -dc cheribsd-memstick-arm64-aarch64c-22.12.img.xz > /var/tmp/cfumass.img
```
13. Remove the "freebsd" account, or change its password.
14. Connect Morello USB B (labeled XXX) to BBB's USB A.
15. Connect BBB's MiniUSB to one of Morello USB A ports.
16. Reboot BBB, to make sure everything correctly comes up.

To connect from the BBB's root shell to Morello MCC (this is used for power cycling the board), use:

    cu -s 115200 -l /dev/cuaU1

To connect from the BBB's root shell to Morello UEFI / CheriBSD console, use:

    cu -s 115200 -l /dev/cuaU2

Use the UEFI console in the usual manner to boot CheriBSD installer.

## Upgrading the firmware

**This section is currently unreliable and not recommended**

It is advisable to upgrade the Morello firmware on first boot.

1. On the BBB, download the firmware prebuilds:
```
pkg install git
git clone https://git.morello-project.org/morello/board-firmware.git
```
2. In the MCC console, turn on the USB:
```
Cmd> USB_ON
Enabling debug USB...
```
3. You should ensure the USB storage device from the MCC shows in the FreeBSD dmesg:
```
dmesg
```
```
ugen1.5: <ARM Ltd M1SDP> at usbus1
umass0 on uhub2
umass0: <USBMSC> on usbus1
da0 at umass-sim0 bus 0 scbus1 target 0 lun 0
da0: <ARM M1SDP > Removable Direct Access SCSI device
da0: Serial Number 500541683146
da0: 1.000MB/s transfers
da0: 1915MB (3921920 512 byte sectors)
da0: quirks=0x2<NO_6_BYTE>
```
4. Mount the USB storage device on the BBB:
```
mount -t msdosfs /dev/da0s1 /mnt
ls /mnt
```
You should see the firmware tree from the USB device:
```
root@morello-bbb:~ # ls /mnt
LICENSES                        SOFTWARE                        ee0364b.txt
LOG.TXT                         System Volume Information
MB                              config.txt
```
5. Backup the old firmware and copy over the new:
```
```