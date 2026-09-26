# Linux Next

_The [*linux-next tree*](https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git) is the holding area for patches aimed at the next kernel merge window. If you're doing bleeding edge kernel development, you may want to work from that tree rather than Linus Torvalds' mainline tree._
> [Linux Kernel Documentation - Linux Next](https://www.kernel.org/doc/man-pages/linux-next.html)

Linux Next is a Git repository that contains the latest development code for the Linux kernel. It serves as a staging area for patches that are intended to be merged into the mainline kernel. Developers can use Linux Next to test new features, identify bugs, and ensure compatibility before the code is officially included in the mainline kernel. If someone wants to contribute to the Linux Kernel, it's the right place to start.

Let's download and compile the latest Linux Next kernel source code.

```bash
# Clone the latest Linux Next kernel source code from the official repository
git clone --depth 1 --single-branch https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git
cd linux-next
make mrproper

# Download the `.config` file from for not to have to configure the kernel manually
curl -O https://raw.githubusercontent.com/Nimpoo/little-penguin-1/refs/heads/main/.config
make
make modules_install
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-7.0-next
cp -iv System.map /boot/System.map-7.0
cp -iv .config /boot/config-7.0-next
grub-mkconfig -o /boot/grub/grub.cfg
```
> All the details of the compilation process can be found in the on the first assignment [Assignment 00](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-00) explaination.

The subject invites to more explore what is really the Linux Next tree. [`linux/Documentation/process/development-process.rst`](https://github.com/torvalds/linux/blob/fd179f8a05be3ccae366b9b96e176b51fbe54aab/Documentation/process/development-process.rst) documents the development process of the Linux kernel, how we can contribute to it. Instead of that, this assignment will only focus on the build of a Linux Next kernel and boot it.

# Assignment 06 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources
- [Linux Kernel Documentation - Linux Next](https://www.kernel.org/doc/man-pages/linux-next.html)
- [`linux/Documentation/process/development-process.rst`](https://github.com/torvalds/linux/blob/fd179f8a05be3ccae366b9b96e176b51fbe54aab/Documentation/process/development-process.rst)
