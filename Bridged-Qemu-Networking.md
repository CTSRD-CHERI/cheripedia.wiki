# Introduction

By default, `cheribuild` runs `qemu` with its so-called "user-mode networking" stack (i.e., SLiRP).  This allows the emulated (CHERI) guest to make outbound TCP connections, additional command line options allow for bridging host TCP ports to in-guest listeners, and `cheribuild` even has `qemu` run `smbd` for the guest, but it's still a pretty restrictive networking setup.  As such, we've had some requests for a *bridged* setup, where the emulated guest is on equal network footing with the machine running it.  This not something `cheribuild` can completely automate away (one might speculate as to how firmly UNIX network stacks remain stuck in 1990, but that's another matter) and so will require some work if you wish to adopt this kind of setup, but we can hope to make the process as painless as possible.

# Overview

In broad strokes, we're going to:

1. Create a network *bridge* device on the host
2. Move the host's current network interface under that bridge
3. Move the host's network setup to configure the bridge instead
4. Create a *persistent* TAP device under the bridge for qemu's use
5. Run qemu with modified network flags

# Steps 1 - 4

## FreeBSD Hosts

1. Steps 1 through 3 can all be accomplished by changing `/etc/rc.conf` and rebooting.  Use `ifconfig` to determine which network interface is the default (on many VM images it's `em0` or `hn0`).  Assuming that's `em0` (and that you're using DHCP to get your network configuration) add to `rc.conf` these lines (or adjust appropriately):

   ```
   cloned_interfaces="bridge0"
   ifconfig_bridge0="addm em0 SYNCDHCP"
   ifconfig_em0="up"
   ```

   I suggest you verify that networking continues to function on the host before proceeding.  `ifconfig bridge0` should show a sensible address, at least.

4. Creating a persistent TAP device for user use requires several steps...

   1. setting some sysctls.  Add to `/etc/sysctl.conf` these lines:

      ```
      net.link.tap_user_open=1
      net.link.tap.up_on_open=1
      ```

   2. add a devd rule to `/etc/devd.conf` to control ownership of the TAP device.  Replace `user` with your username on the host.  If you routinely run everything as root (which we cannot recommend), you can skip this step.

      ```
      attach 100 {
        match "system" "ETHERNET";
        match "type" "IFATTACH";
        match "subsystem" "tap0";
        action "chown user /dev/tap0";
      };
      ```

   3. run `ifconfig` per boot; add to `/etc/rc.local` (or create it with just these lines):

      ```
      ifconfig tap0 create
      ifconfig bridge0 addm tap0
      ```

   Again I suggest rebooting to verify that everything is still functional and iterating until that's so.  (`ls -l /dev/tap*` should show a `/dev/tap0` owned by your user.)

# Step 5: Running qemu guests with TAP networking

Now that the host OS is ready, we can run the guest with networking via this new TAP device.  The simplest way to do this, so far, is to *add* a second network device to the `qemu` guests spawned by `cheribuild`:

   ```
   .../cheribuild.py run-riscv64-purecap --run/extra-options="-netdev tap,id=tapnet,ifname=tap0,script=no,downscript=no -device virtio-net-pci,netdev=tapnet,mac=52:54:AA:BB:CC:DD"
   ```

The guest should automatically bring up DHCP on `vtnet0` and `vtnet1` both (that is, on the qemu SLiRP network *and* the TAP network).