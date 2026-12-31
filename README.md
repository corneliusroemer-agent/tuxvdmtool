# Apple Silicon to Apple Silicon VDM tool

This tool lets you get a serial console on an Apple Silicon device and reboot it remotely, using only another Apple Silicon device running Linux and a standard Type C cable.

It can also simulate unplugging and replugging a device on one of the local Type C ports, which needs no second computer and no special cable. See [below](#bringing-back-a-usb-device-that-dropped-off-the-bus).

## Copyright

This is based on [macvdmtool](https://github.com/AsahiLinux/macvdmtool) without replicating portions of [ThunderboltPatcher](https://github.com/osy/ThunderboltPatcher) and licensed under Apache-2.0.

* Copyright (C) 2019 osy86. All rights reserved.
* Copyright (C) 2021 The Asahi Linux Contributors

Thanks to t8012.dev and mrarm for assistance with the VDM and Ace2 host interface commands.

## Building

Install Rust cargo and type `cargo build`.

## Usage

Connect the two devices via their DFU ports. That's:
 - the rear port on MacBook Air and 13" MacBook Pro
 - the port next to the MagSafe connector on the 14" and 16" MacBook Pro
 - the port nearest to the power plug on Mac Mini (M1 and M2)

You need to use a *USB 3.0 compatible* (SuperSpeed) Type C cable. USB 2.0-only cables, including most cables meant for charging, will not work, as they do not have the required pins. Thunderbolt cables work too.

Note that the numbering of the i2c busses is not stable and the default bus `/dev/i2c-0` will be wrong randomly. To find the correct buse use `grep cd321x /sys/class/i2c-dev/i2c-?/device/?-0038/name`.

Alternatively the `--connector` parameter will find a controller by matching its argument against the USB-C connector labels.
Use `grep -a 'USB-C ' /sys/class/i2c-dev/i2c-?/device/*/of_node/connector/label` to list all USB-C connectors.

Run it as root (`sudo ./tuxvdmtool`).

```
USAGE:
    linuxvdmtool [OPTIONS] [SUBCOMMAND]

OPTIONS:
    -a, --address [<ADDRESS>...]    i2c target address of the USB-C controller device. [default:
                                    0x38]
    -b, --bus [<BUS>...]            i2c bus of the USB-C controller device. [default: /dev/i2c-0]
    -c, --connector [<CONNECTOR>...]    (Partial) connector label of the USB-C controller device.
    -h, --help                    Print help information
    -V, --version                 Print version information

SUBCOMMANDS:
    dfu              put the target into DFU mode
    disconnect       simulate USB unplug/plug
    help             Print this message or the help of the given subcommand(s)
    nop              Do nothing
    reboot           reboot the target
    reboot serial    reboot the target and enter serial mode
    serial           enter serial mode on both ends
```

Use `/dev/ttySAC0` on the local machine as your serial device. To use it with m1n1, `export M1N1DEVICE=/dev/ttySAC0`.

For typical development, the command you want to use is `tuxvdmtool reboot serial`. This will reboot the target, and immediately put it back into serial mode, with the right timing to make it work.

## Bringing back a USB device that dropped off the bus

`disconnect` makes a Type C port on the local machine behave as if the cable had been pulled and plugged in again. This recovers a device, for example an external SSD, that no longer appears in `lsusb` although it is still plugged in.

First find the controller of the port. Each Type C port has its own address:

```
sudo modprobe i2c-dev
grep -a 'USB-C ' /sys/class/i2c-dev/i2c-?/device/*/of_node/connector/label
```

On an M2 Mac mini, `0-0038` is "USB-C Back-left" and `0-003f` is "USB-C Back-right". For the right port:

```
sudo tuxvdmtool -b /dev/i2c-0 -a 0x3f disconnect
```

Everything on that port is disconnected, including hubs and network adapters. Unmount file systems on it first. A file system that lost its drive has to be unmounted and mounted again.
