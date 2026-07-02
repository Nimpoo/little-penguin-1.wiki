# Auto-loading of a kernel module for a USB keyboard

Here, we have to auto-load the kernel module from the [Assignment 01](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-01) when an USB keyboard is plugged in.

---

The first step is to simulate the USB keyboard hotplug, and we can do this with QEMU. We'll modify our QEMU command as follows:

- Adding the `-monitor stdio`: it allows us to interact with the QEMU monitor, which is a command-line interface for controlling and manipulating the virtual machine directly from the terminal.
- Adding the `-device qemu-xhci`: it adds a USB 3.0 controller to the virtual machine, which is necessary for simulating USB devices like keyboards.
> XHCI (eXtensible Host Controller Interface) is the moderne standard for USB 3.0 host controllers, which allows the virtual machine to support USB 3.0 devices. It exists also EHCI (Enhanced Host Controller Interface) for USB 2.0 and OHCI (Open Host Controller Interface) for USB 1.1, but XHCI is the most recent and widely used standard. More precisly, XHCI is a hardware interface specification that defines how USB 3.0 host controllers should communicate with the operating system and USB devices. It provides a standardized way for the operating system to manage USB 3.0 devices, including data transfer, power management, and device enumeration. For  more information about XHCI: https://en.wikipedia.org/wiki/Extensible_Host_Controller_Interface.
- Remove the `-daemonize` option: it runs QEMU in the background as a daemon, which is not compatible with the `-monitor stdio` option.

We have this [script](https://github.com/Nimpoo/little-penguin-1/blob/a3cec81ae7fa0f6d7a1caeadd1aa25b63314bab0/assignment04/start_lfs_efi_interactive.sh) now:
```sh
#!/bin/bash

qemu-system-x86_64 \
	-enable-kvm \
	-m 28G \
	-smp cores=16,threads=2,sockets=1 \
	-cpu host \
	-net nic,model=virtio -net user,hostfwd=tcp::22222-:22 \
	-device virtio-balloon \
	-vga virtio \
	-full-screen \
	-monitor stdio \
	-device qemu-xhci \
	-drive if=pflash,format=raw,readonly=on,file=./OVMF_CODE.fd \
	-drive if=pflash,format=raw,file=./OVMF_VARS.fd \
	-hda lfs-assignment02.qcow2
```

Once running the script, we can interact with the VM through the QEMU monitor:
```bash
(qemu) help
```

We can now *hotplug* an USB keyboard (emulated) with the `device_add` command:
```bash
(qemu) device_add usb-kbd,id=my-kbd
```

We can check the kernel logs with `dmesg` to see if the kernel module was successfully loaded and if there are any errors or warnings:
```bash
[ 1072.924251] usb 1-1: new high-speed USB device number 2 using xhci_hcd
[ 1073.050416] usb 1-1: New USB device found, idVendor=0627, idProduct=0001, bcdDevice= 0.00
[ 1073.050873] usb 1-1: New USB device strings: Mfr=1, Product=4, SerialNumber=11
[ 1073.051119] usb 1-1: Product: QEMU USB Keyboard
[ 1073.051365] usb 1-1: Manufacturer: QEMU
[ 1073.051564] usb 1-1: SerialNumber: 68284-0000:00:05.0-1
[ 1073.052702] input: QEMU QEMU USB Keyboard as /devices/pci0000:00/0000:00:05.0/usb1/1-1/1-1:1.0/0003:0627:0001.0001/input/input4
[ 1073.127404] hid-generic 0003:0627:0001.0001: input,hidraw0: USB HID v1.11 Keyboard [QEMU QEMU USB Keyboard] on usb-0000:00:05.0-1/input0
```

The emulated USB keyboard is now successfully detected! We can now use this emulated USB keyboard to plug and unplug it, andwork with that for the kernel module auto-loading.

---

Now, it's time to write a `udev rule`.

A `udev rule` is a configuration file that defines how the `udev` device manager should handle specific devices when they are added or removed from the system. It allows you to specify actions to be taken when certain events occur, such as loading a kernel module, creating device nodes, or running scripts.

Some `udev rules` are already written in the `/usr/lib/udev/rules.d` directory, and our custom `udev rule` will be placed in the `/etc/udev/rules.d` directory.
> For a reminder of what is `udev` and how it works: [Linux From Scratch - Overview of Device and Module Handling](https://www.linuxfromscratch.org/lfs/view/systemd/chapter09/udev.html).

At his stage, it's complicated to me to explain how to write a `udev rule`, so let's run the command `udevadm info --attribute-walk --name=/dev/input/event3` for example. It will show us the attributes of the device, and we can use these attributes to write our `udev rule`. The output will look like this:
```bash
  looking at device '/devices/pci0000:00/0000:00:05.0/usb1/1-4/1-4:1.0/0003:0627:0001.0004/input/input7/event3':
    KERNEL=="event3"
    SUBSYSTEM=="input"
    DRIVER==""
    ATTR{power/control}=="auto"
    ATTR{power/runtime_active_time}=="0"
    ATTR{power/runtime_status}=="unsupported"
    ATTR{power/runtime_suspended_time}=="0"

  looking at parent device '/devices/pci0000:00/0000:00:05.0/usb1/1-4/1-4:1.0/0003:0627:0001.0004/input/input7':
    KERNELS=="input7"
    SUBSYSTEMS=="input"
    DRIVERS==""
    ATTRS{capabilities/abs}=="0"
    ATTRS{capabilities/ev}=="120013"
    ATTRS{capabilities/ff}=="0"
    ATTRS{capabilities/key}=="1000000000007 ff9f207ac14057ff febeffdfffefffff fffffffffffffffe"
    ATTRS{capabilities/led}=="1f"
    ATTRS{capabilities/msc}=="10"
    ATTRS{capabilities/rel}=="0"
    ATTRS{capabilities/snd}=="0"
    ATTRS{capabilities/sw}=="0"
    ATTRS{id/bustype}=="0003"
    ATTRS{id/product}=="0001"
    ATTRS{id/vendor}=="0627"
    ATTRS{id/version}=="0111"
    ATTRS{inhibited}=="0"
    ATTRS{name}=="QEMU QEMU USB Keyboard"
    ATTRS{phys}=="usb-0000:00:05.0-4/input0"
    ATTRS{power/control}=="auto"
    ATTRS{power/runtime_active_time}=="0"
    ATTRS{power/runtime_status}=="unsupported"
...
```
> A great sage from an unknown era in a far away land once said: "If you want to search something about devices, check the `/dev` directory."

In this output, we can see the attributes of the device, such as `KERNEL`, `SUBSYSTEM`, `ATTRS{id/vendor}`, and `ATTRS{id/product}`. We can use these attributes to write our `udev rule` to auto-load the kernel module when the USB keyboard is plugged in for example, but for staying simple, we will do a `udev rule` that will auto-load the kernel module when any USB keyboard is plugged in.
```rules
SUBSYSTEM=="input", ACTION=="add", ENV{ID_BUS}=="usb", ENV{ID_INPUT_KEYBOARD}=="1", \
RUN+="/usr/sbin/insmod /home/mayoub/assignment04/hello_world_rules.ko"

SUBSYSTEM=="input", ACTION=="remove", ENV{ID_BUS}=="usb", ENV{ID_INPUT_KEYBOARD}=="1", \
RUN+="/usr/sbin/rmmod hello_world_rules"
```

- `SUBSYSTEM=="input"`: This condition matches devices that belong to the "input" subsystem, which includes input devices like keyboards, mice, and touchscreens.
- `ACTION=="add"`: This condition matches when a device is added to the system.
- `ENV{ID_BUS}=="usb"`: This condition matches devices that are connected via the USB bus. It ensures that the rule only applies to USB input devices.
- `ENV{ID_INPUT_KEYBOARD}=="1"`: This condition matches devices that are identified as keyboards. The `ID_INPUT_KEYBOARD` environment variable is set to "1" for keyboard devices, it means that the rule will only apply to USB keyboards.
- `RUN+="/usr/sbin/insmod /home/mayoub/assignment04/hello_world_rules.ko"`: This action specifies the command to run when the conditions are met. In this case, it runs the `insmod` command to insert the `hello_world_rules.ko` kernel module located at `/home/mayoub/assignment04/`.
> The `udevadm` command is used to manage device events and trigger actions based on the rules defined in the udev configuration files, by reading its `man` page, you can constat and learn a lot of things about `udev` and how it works: [`udevadm`](https://www.man7.org/linux/man-pages/man8/udevadm.8.html).

We have our `udev rule` written, we have to reload the `systemd-udevd` service to apply the new rule:
```bash
udevadm control --reload
```

Don't forget to compile the kernel module and copy it to the right location.
> Check the [Assignment 01 - Compiling and loading the module](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-01#compiling-and-loading-the-module) part for compiling and loading the kernel module.

And finally, we can hotplug the virtual QEMU USB keyboard from the QEMU monitor:
```bash
(qemu) device_add usb-kbd,id=my-kbd
```

Check the kernel logs:
```bash
$ dmesg | tail -9
[14646.243306] usb 1-2: new high-speed USB device number 7 using xhci_hcd
[14646.369022] usb 1-2: New USB device found, idVendor=0627, idProduct=0001, bcdDevice= 0.00
[14646.370265] usb 1-2: New USB device strings: Mfr=1, Product=4, SerialNumber=11
[14646.371280] usb 1-2: Product: QEMU USB Keyboard
[14646.372196] usb 1-2: Manufacturer: QEMU
[14646.373235] usb 1-2: SerialNumber: 68284-0000:00:05.0-2
[14646.374434] input: QEMU QEMU USB Keyboard as /devices/pci0000:00/0000:00:05.0/usb1/1-2/1-2:1.0/0003:0627:0001.0006/input/input9
[14646.449507] hid-generic 0003:0627:0001.0006: input,hidraw0: USB HID v1.11 Keyboard [QEMU QEMU USB Keyboard] on usb-0000:00:05.0-2/input0
[14646.463556] Hello, USB Keyboard!
$ 
```

Great! The kernel module is successfully loaded when the USB keyboard is plugged in, and we can see the "Hello, USB Keyboard!" message in the kernel logs.

We can obviously check with `lsmod` command if the kernel module is loaded:
```bash
$ lsmod
Module                  Size  Used by
hello_world_rules            12288  0
vfat                   24576  1
efivarfs               28672  1
$ 
```

Now let's unplug the virtual QEMU USB keyboard from the QEMU monitor:
```bash
(qemu) device_del my-kbd
```

```bash
$ dmesg | tail -2
[15028.084357] usb 1-2: USB disconnect, device number 7
[15028.151535] Goodbye, USB Keyboard!
$ 
```

Same here, we can check with `lsmod` command if the kernel module is unloaded:
```bash
$ lsmod
Module                  Size  Used by
vfat                   24576  1
efivarfs               28672  1
$ 
```

I hadn't go really through the `udev` rules and how to write them, but I think I have a good understanding of how it works now. I will try to write more complex `udev` rules in the future. It opens a lot of possibilities for automating tasks and managing devices in Linux systems.

# Assignment 04 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [QEMU - System Emulation - Device Emulation - USB Emulation](https://www.qemu.org/docs/master/system/devices/usb.html)
- [QEMU - System Emulation - QEMU Monitor](https://www.qemu.org/docs/master/system/monitor.html) (for more concise information about the QEMU monitor: [QEMU QED - Using the QEMU Monitor](https://eaasi.gitlab.io/program_docs/qemu-qed/usage/qemu_monitor/))<br />
- [The Linux Device Model](https://static.lwn.net/images/pdf/LDD3/ch14.pdf)
- [Zeren Li - Udev rules tutorial](https://lizerengeorge.com/posts/2024/09/udev1/)
- [Tutorial on how to write basic udev rules in Linux](https://linuxconfig.org/tutorial-on-how-to-write-basic-udev-rules-in-linux)
- [How to Use Udev for Device Detection and Management in Linux](https://www.tecmint.com/udev-for-device-detection-management-in-linux/)

Command:
- [`udevadm`](https://www.man7.org/linux/man-pages/man8/udevadm.8.html)

Files:
- [`start_lfs_efi_interactive.sh`](https://github.com/Nimpoo/little-penguin-1/blob/f2319c5af8fdbb7602406f3f17b4f33a8ccfe98d/assignment04/start_lfs_efi_interactive.sh)
- `udev rule` file: [`99-auto-load-hello-world-kbd-input.rules`](https://github.com/Nimpoo/little-penguin-1/blob/f2319c5af8fdbb7602406f3f17b4f33a8ccfe98d/assignment04/99-auto-load-hello-world-kbd-input.rules)
- [`hello_world_rules.c`](https://github.com/Nimpoo/little-penguin-1/blob/f2319c5af8fdbb7602406f3f17b4f33a8ccfe98d/assignment04/hello_world_rules.c)
- [`Makefile`](https://github.com/Nimpoo/little-penguin-1/blob/f2319c5af8fdbb7602406f3f17b4f33a8ccfe98d/assignment04/hello_world_rules.c)
