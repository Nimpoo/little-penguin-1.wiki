# Custom Kernel compilation and installation

As we have seen in [`ft_linux - V. Making The LFS System Bootable`](https://github.com/Nimpoo/ft_linux/wiki/V-%E2%80%90-Making-The-LFS-System-Bootable#3---compiling-the-linux-kernel) (Linux compiling part), the Linux kernel is a complex piece of software that requires a lot of configuration and compilation steps to be properly installed on a system. In this section, we simply recompile it, with a more recent version, and add it as a second entry in the GRUB menu, so we can choose which kernel to boot at startup.

I redirect you to the [Official *Linux From Scratch* book - Chapter 10: kernel compilation](https://www.linuxfromscratch.org/lfs/view/systemd/chapter10/kernel.html) for the details and the correct way to compile and install the Linux kernel.

- First `mrproper` will be used to clean the kernel source tree, so we can start with a fresh configuration:
```sh
make mrproper
```

- Then (if you don't have a `.config` file), you can use `make menuconfig` to configure the kernel options, or simply copy the `.config` file that I generated and put it at the [root of the project](https://github.com/Nimpoo/little-penguin-1/blob/6d2d5c52c915009b0af25ce8ce98b20db703838f/.config):
```sh
make menuconfig
```

- Then, we can compile the kernel and its modules:
```sh
make
make modules_install
```

- Finally, we copy these [*3 importants files*](https://github.com/Nimpoo/ft_linux/wiki/V-%E2%80%90-Making-The-LFS-System-Bootable#3---compiling-the-linux-kernel:~:text=And%20now%2C%20you%20have%203%20importants%20files) to the `/boot` directory:
```sh
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-7.0-nimpo
cp -iv System.map /boot/System.map-7.0
cp -iv .config /boot/config-7.0-nimpo
```

- And don't forget to update the GRUB configuration file to add the new kernel entry. GRUB will automatically detect the new kernel and add it to the boot menu, so you can choose which kernel to boot at startup:
```sh
grub-mkconfig -o /boot/grub/grub.cfg
```

> You can create directly a `grub.cfg` file in the `/boot/grub` directory without using `grub-mkconfig`. For a more manual approach or understanding of how GRUB works. You can see more information about GRUB configuration I used for my *LFS* system: [`ft_linux` - V. Making The LFS System Bootable](https://github.com/Nimpoo/ft_linux/wiki/V-%E2%80%90-Making-The-LFS-System-Bootable#43---installation-and-configuration-of-grub2) (GRUB2 configuration part). Additionally, you can add manually the new entry in your `grub.cfg` file.

<u>And now, we can reboot the system and choose the new kernel entry in the GRUB menu to boot with our custom kernel.</u>

![GRUB menu with the new kernel entry](assets/Assignment-00/menuentry.png)

We can select `Advanced options for GNU/Linux` and then select the new kernel entry `GNU/Linux, with Linux 7.0-nimpo` to boot with our custom kernel.

![Booting with the new kernel](assets/Assignment-00/menuentry_selection.png)

And you're done! You can check the kernel logs with `dmesg` or `journalctl -d` to see if everything the kernel was successfully loaded and if there are any errors or warnings.

```sh
# Check the kernel logs to see if everything is fine. The `-b` flag shows current boot or the specified boot
journalctl -b

# Print or control the kernel ring buffer. is used to examine or control the kernel ring buffer. The default action is to display all messages from the kernel ring buffer.
dmesg
```

# Assignment 00 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [Linux From Scratch - Chapter 10. Making the LFS System Bootable - 10.3. Linux](https://www.linuxfromscratch.org/lfs/view/systemd/chapter10/kernel.html)
- [Linux From Scratch - Chapter 10. Making the LFS System Bootable - 10.4. Using GRUB to Set Up the Boot Process](https://www.linuxfromscratch.org/lfs/view/systemd/chapter10/grub.html)
- [Nimpoo/ft_linux wiki - V. Making The LFS System Bootable](https://github.com/Nimpoo/ft_linux/wiki/V-%E2%80%90-Making-The-LFS-System-Bootable)
- [Docs Kernel - Lockless Ring Buffer Design](https://docs.kernel.org/trace/ring-buffer-design.html)

Files:
- [Linux Kernel 7.0 release](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tag/?h=v7.0)
- [`.config` file](https://github.com/Nimpoo/little-penguin-1/blob/6d2d5c52c915009b0af25ce8ce98b20db703838f/.config)

Commands:
- [`grub-mkconfig`](https://manpages.debian.org/unstable/grub2-common/grub-mkconfig.8.en.html)
- [`journalctl`](https://www.man7.org/linux/man-pages/man1/journalctl.1.html)
- [`dmesg`](https://www.man7.org/linux/man-pages/man1/dmesg.1.html)
