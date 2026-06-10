# Kernel version patch

Linux can be really modular, its Makefile can be modified to add or remove some features, and create a new custom kernel version. When something is modified, we can create a patch, give it to colleagues, and they can apply it.

In this section, we will create a new kernel version, create a patch with the `git format-patch` command, and then see how to apply this patch to the kernel source tree to create a new kernel version with our modifications with `git am`.

First, let's clone the official [Linux kernel source tree repository version 7.0](https://github.com/torvalds/linux/releases/tag/v7.0):
```sh
git clone --depth 1 --branch v7.0 --single-branch https://github.com/torvalds/linux.git
```

We can simply add an `EXTRAVERSION` to our custom kernel. We can modify it from the `Makefile` in the root of the kernel source tree:
```makefile
# SPDX-License-Identifier: GPL-2.0
VERSION = 7
PATCHLEVEL = 0
SUBLEVEL = 0
EXTRAVERSION = -thor_kernel
NAME = Baby Opossum Posse
…
```

> The `EXTRAVERSION` variable is often used for the *release candidate* version of the kernel, these versions are used for testing and debugging purposes before the final release of the kernel.

We can `git add` the modified `Makefile`, `commit` the changes, and then create a patch with the `git format-patch` command:
```sh
git add Makefile
git commit -S -m \"Adding \`EXTRAVERSION\` to \`-thor_kernel\`\"
git format-patch HEAD^
```

## \`git format-patch\` command

The `git format-patch` command is used to create a patch file from a commit or a range of commits. It generates a file with the `.patch` extension that contains the changes made in the specified commit(s). It's commonly used for e-mailing patches to maintainers or sharing changes with other developers. The generated patch file includes the commit message, author information, and the actual changes in a format that can be applied to another repository using `git am` or `git apply`.

Here's what the generated patch file looks like:
`0001-Adding-EXTRAVERSION-to-thor_kernel.patch`
```patch
From b10dc21f5e31a77c2047d1030905e8f6e00d195c Mon Sep 17 00:00:00 2001
From: Nimpoo <marwan.ayoub.pro@gmail.com>
Date: Wed, 10 Jun 2026 13:48:18 +0000
Subject: [PATCH] Adding `EXTRAVERSION` to `-thor_kernel`

---
 Makefile | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/Makefile b/Makefile
index 36d0a32fb..49f728bbb 100644
--- a/Makefile
+++ b/Makefile
@@ -2,7 +2,7 @@
 VERSION = 7
 PATCHLEVEL = 0
 SUBLEVEL = 0
-EXTRAVERSION =
+EXTRAVERSION = -thor_kernel
 NAME = Baby Opossum Posse

 # *DOCUMENTATION*
-- 
2.50.1
```

And we can compile our new kernel version with the `EXTRAVERSION` added:
> Don't forget to using your `.config` file generated earlier
```sh
cd ~/sources/linux-7.0
curl -O https://raw.githubusercontent.com/Nimpoo/little-penguin-1/refs/heads/main/.config
make
make modules_install
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-7.0-thor_kernel
cp -iv System.map /boot/System.map-7.0-thor_kernel
cp -iv .config /boot/config-7.0-thor_kernel
grub-mkconfig -o /boot/grub/grub.cfg
systemctl reboot
```

![GRUB menu with the new kernel entry](assets/Assignment-02/menuentry_thor.png)

```sh
$ uname -r
7.0.0-thor_kernel-gb10dc21f5e31
$ 
```

## `git am` command

For testing purposes, let's reclone the kernel source tree, and then apply the generated patch with the `git am` command:
```sh
$ git am 0001-Adding-EXTRAVERSION-to-thor_kernel.patch
Applying: Adding `EXTRAVERSION` to `-thor_kernel`
$ head -n 5 Makefile
# SPDX-License-Identifier: GPL-2.0
VERSION = 7
PATCHLEVEL = 0
SUBLEVEL = 0
EXTRAVERSION = -thor_kernel
$ 
```

The patch is applied, and ready to be compiled!

# Assignment 02 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [Linux kernel source tree repository](https://github.com/torvalds/linux)
- [Makefile - Linux Kernel Documentation - Kbuild variables](https://www.kernel.org/doc/html/latest/kbuild/makefiles.html#kbuild-variables)

Commands:
- [`git format-patch`](https://git-scm.com/docs/git-format-patch)
- [`git am`](https://git-scm.com/docs/git-am)

Files:
- [`kernel_boot.log`](https://github.com/Nimpoo/little-penguin-1/blob/63088bbc457f039546b2351a6d0a551572a0db86/assignment02/kernel_boot.log)
- [`0001-Adding-EXTRAVERSION-to-thor_kernel.patch`](https://github.com/Nimpoo/little-penguin-1/blob/63088bbc457f039546b2351a6d0a551572a0db86/assignment02/0001-Adding-EXTRAVERSION-to-thor_kernel.patch)
