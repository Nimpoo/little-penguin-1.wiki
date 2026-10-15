# `little-penguin-1` - Introduction to Linux Kernel Development

The goal of this project is to provide a comprehensive introduction to Linux kernel development, covering the basics of kernel architecture, module programming, and device driver development.

# What you will find in this project

The project is divided into 9 sections (called `assignment{0..9}`), each containing an exercise related to something specific in the Linux kernel. Each section will have a `README.md` file that explains how I approached each section and what I learned from it.

# About the *Sources* section in each Assignment

Every assignment has a *Sources* section that contains links to documentation, articles, tutorials, Linux kernel source code, and other resources that I used to complete the assignment and for supporting everything I wrote in this wiki section.
To avoid confusion when I link to kernel source code, I always link to a [permalink](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) for the Linux kernel source files I used for reference. This ensures that the links do not point to the most recent code, but rather to the specific version of the source code I used while writing this wiki.
For time being, I used the Linux kernel version 7.0 at the beginning, and as I made progress on the project, versions 7.1 and 7.2 were released, so I updated the links to the source code to point to the latest version of the Linux kernel source code I used for reference.

# Requirements

- For this project, I use my own [*Linux From Scratch*](https://www.linuxfromscratch.org/lfs/view/systemd/) system as a development environment (where you can find how it was built in this repository here: [`ft_linux`](https://github.com/Nimpoo/ft_linux)).
- You can find my script for launching my *LFS* system in the current repository here: [`start_lfs_efi.sh`](https://github.com/Nimpoo/little-penguin-1/blob/main/start_lfs_efi.sh).
- To not recreate the `.config` file for the kernel compilation, I configured the kernel once with `make menuconfig` and then I copied the generated `.config` file at the root of the project, so you can find it here: [`.config`](https://github.com/Nimpoo/little-penguin-1/blob/main/.config).
- I use the `linux-7.0` kernel version: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tag/?h=v7.0

# Summary

- [<u>Assignment 00</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-00): **Compilation** and **installation** of the <u>custom Linux kernel</u>.
- [<u>Assignment 01</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-01): **Creation** and **loading** of a "`Hello, world!`" <u>kernel module</u>.
- [<u>Assignment 02</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-02): Kernel version patch
- [<u>Assignment 03</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-03): Linux Kernel Coding Style
- [<u>Assignment 04</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-04): **Auto-loading** of a kernel module for a **USB keyboard**
- [<u>Assignment 05</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-05): **Misc Character Device Driver**
- [<u>Assignment 06</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-06): **Linux Next**
- [<u>Assignment 07</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-07): **`debugfs`**' File System
- [<u>Assignment 08</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-08): Linux Kernel Coding Style (again…) + debugging
- [<u>Assignment 09</u>](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-09): Kernel Module for `mountpoints` listing
