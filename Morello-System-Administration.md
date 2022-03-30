# Stable Device Naming

You may find it convenient to give deterministic names to Morello boards' UARTs and MCC USB mass storage devices.

## udev tty rules for WSL

Using https://docs.microsoft.com/en-us/windows/wsl/connect-usb it is possible to delegate USB devices to WSL2.
The default WSL kernels do not include `usb-storage` but do include `usb-serial`, restricting this particular game to the UARTs.
Having delegated the USB UART devices, it becomes possible to use `udev` to assign names, but there will be no hierarchy among the USB devices (they will all be children of the root controller).
As such perhaps the best that can be done is to match on the serial numbers of USB devices.
Something like the following should suffice; names come from section 2.4 of the Morello TRM.
NB: Replace 40992009 with the serial number of your board.

```
KERNEL=="ttyUSB*", SUBSYSTEMS=="usb", ATTRS{serial}=="00FT40992009A", GOTO="uart1"
KERNEL=="ttyUSB*", SUBSYSTEMS=="usb", ATTRS{serial}=="00FT40992009B", GOTO="uart2"
KERNEL=="*", GOTO="uart-end"

LABEL="uart1"
ATTRS{bInterfaceNumber}=="00", SYMLINK+="morello/tty-mcc", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="01", SYMLINK+="morello/tty-pcc", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="02", SYMLINK+="morello/tty-ap0", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="03", SYMLINK+="morello/tty-scp", GROUP="plugdev", MODE="0660"
KERNEL=="*", GOTO="uart-end"

LABEL="uart2"
ATTRS{bInterfaceNumber}=="00", SYMLINK+="morello/tty-mcp", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="01", SYMLINK+="morello/tty-fpga0", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="02", SYMLINK+="morello/tty-fpga1", GROUP="plugdev", MODE="0660"
ATTRS{bInterfaceNumber}=="03", SYMLINK+="morello/tty-ap2", GROUP="plugdev", MODE="0660"
KERNEL=="*", GOTO="uart-end"

LABEL="uart-end"
```