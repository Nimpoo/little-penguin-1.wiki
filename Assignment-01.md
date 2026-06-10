# Creation and loading of a "Hello, world!" kernel module

### 

## What is a *kernel module*?

For understanding what a *kernel module* is, we need to know first what is a **_Loadable Kernel Module_** (LKM) in software engineering.

A *Loadable Kernel Module* is a an executable library that extends the functionality of the kernel without the need to reboot the system. It can be loaded and unloaded dynamically, allowing for flexibility and modularity in the operating system. LKMs are commonly used for device drivers, file systems, and other kernel-level functionalities; each OS has its own implementation of LKMs, such as Linux kernel modules for the Linux operating system.

## Kernel modules in Linux

In Linux, a kernel module is a piece of code that can be loaded into the kernel at runtime to add functionality or support for hardware devices **OR** can be directly compiled into the binary of the kernel itself (`vmlinuz` file).
> When we compile the Linux kernel, some option can take the value "None" `< >` to not include the feature, "Module" `<M>` to compile the feature as a loadable kernel module, or "Built-in" `<*>` to compile the feature directly into the kernel binary. This is how we can decide whether a feature will be available as a loadable kernel module or will be directly included in the kernel binary.

## Kernel modules management

Loadables kernel modules (in Linux) are loaded and unloaded using the `insmod` and `rmmod` commands, They are all located in the `/lib/modules/` or `/usr/lib/modules/` directory, and they have the `.ko` extension ("*kernel object*"). The `lsmod` command can be used to list all the loaded kernel modules in the system, while `modinfo` can be used to display information about a specific kernel module.

## Creating a "Hello, world!" kernel module

A kernel module (in Linux) is first created as a `C` source file. Two macros are used to define the entry and exit points of the module:
- **`__init`**: macro is used to mark the function that will be called when the module is loaded into the kernel. This function is responsible for initializing the module and setting up any necessary resources. It is important to note that the code marked with `__init` will be discarded after the module is loaded, so it should only contain initialization code.
- **`__exit`**: macro is used to mark the function that will be called when the module is unloaded from the kernel. This function is responsible for cleaning up any resources that were allocated by the module and performing any necessary cleanup tasks.

<u>Clearly, these macros are essential for defining the lifecycle of a kernel module, as they specify the functions that will be executed during the loading and unloading processes. However, they do not automatically register these functions with the kernel; this is where the `module_init()` and `module_exit()` macros come into play.</u>

---

Two additional macros are essential to register these entry and exit functions with the kernel:
- **`module_init(init_function)`**: This macro tells the kernel which function to call when the module is loaded. Without this, the kernel won't know which `__init` function to execute. It registers the initialization function as the module's entry point, allowing the kernel to locate and invoke it during module insertion.
- **`module_exit(exit_function)`**: This macro tells the kernel which function to call when the module is unloaded. Without this, the kernel won't know which `__exit` function to execute. It registers the cleanup function as the module's exit point, ensuring proper resource deallocation during module removal.

<u>In essence, `module_init()` and `module_exit()` act as registration mechanisms that create the necessary metadata in the compiled kernel module, allowing the kernel's module loader (`insmod`/`modprobe`) to identify and invoke the correct initialization and cleanup functions at the appropriate times.</u>

---

And finally, we can add our `Hello, world!` message with the `printk()` function, which  allows us to print messages to the kernel log, which can be viewed using the `dmesg` command.

So, let's write this module:
```c
#include <linux/module.h>
#include <linux/init.h>
#include <linux/kernel.h>

static int __init my_init(void) {
  printk(KERN_INFO "Hello, world!\n");
  return 0;
}

static void __exit my_exit(void) {
  printk(KERN_INFO "Goodbye, world!\n");
}

module_init(my_init);
module_exit(my_exit);
```

- `#include <linux/module.h>`: This header file is required for all kernel modules, as it contains the necessary definitions and functions for module programming.
- `#include <linux/init.h>`: This header file contains the definitions for the `__init` and `__exit` macros, which are used to mark the initialization and cleanup functions respectively.
- `#include <linux/kernel.h>`: This header file contains the definition for the `printk()` function, which is used to print messages to the kernel log.
- `printk(KERN_INFO "Hello, world!\n");`: This line prints the message "`Hello, world!`" to the kernel log with the log level `KERN_INFO`, which indicates that this is an informational message.
- `return 0;`: A non-zero return value from the initialization function indicates that the module failed to load, while a return value of `0` indicates successful loading.
- `printk(KERN_INFO "Goodbye, world!\n");`: This line prints the message "`Goodbye, world!`" to the kernel log when the module is unloaded.
- `module_init(my_init);`: This macro registers the `my_init` function as the initialization function for the module, allowing the kernel to call it when the module is loaded.
- `module_exit(my_exit);`: This macro registers the `my_exit` function as the cleanup function for the module, allowing the kernel to call it when the module is unloaded.

## Compiling and loading the module

A kernel module si compiled a bit differently than a regular user-space program, using what we called the **_kbuild system_**, which requires a prebuilt kernel (or at least its headers) to compile the module against it. The kbuild system uses a `Makefile` to specify how the module should be compiled, and it relies on the kernel's build system to handle the compilation process, this `Makefile` is located in the `/lib/modules/$(uname -r)/build/` directory, and it is used to compile external kernel modules against the currently running kernel.

---

And now, it's time to create our `Makefile` for compiling our kernel module:
```makefile
obj-m := hello_world.o
PWD = $(shell pwd)
KDIR = /lib/modules/$(shell uname -r)/build

all :
	make -C $(KDIR) M=$(PWD) modules
clean : 
	make -C $(KDIR) M=$(PWD) clean 
```

> You can notice that a lot of files with different extension are generated after compiling the module. The most important one is the `hello_world.ko` file, which is the compiled kernel module that we can load into the kernel. A great sage once said me: "Don't ask questions, it's just some linux magic. Focus on the `.ko` file.". For more information: [kbuild - Linux Kernel Documentation](https://docs.kernel.org/kbuild/kbuild.html).

## Licensing and Module documentation

If you try to compile the module without specifying a license, you will get an error message from the Makefile, because the Linux kernel requires that all modules specify a license. This is done to ensure that the module is compatible with the kernel and to prevent potential legal issues. To specify a license for your module, you can use the `MODULE_LICENSE()` macro in your source code, like this:
```c
#include <linux/module.h>
#include <linux/init.h>
#include <linux/kernel.h>

MODULE_LICENSE("GPL");

static int __init my_init(void) {
  printk(KERN_INFO "Hello, world!\n");
  return 0;
}

static void __exit my_exit(void) {
  printk(KERN_INFO "Goodbye, world!\n");
}

module_init(my_init);
module_exit(my_exit);
```

By the way, you can also add some additional information about your module using the `MODULE_AUTHOR()` and `MODULE_DESCRIPTION()` macros, which can be useful for documentation purposes and for providing information about the module when it is loaded into the kernel. For example:
```c
#include <linux/module.h>
#include <linux/init.h>
#include <linux/kernel.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Nimpô");
MODULE_DESCRIPTION("A simple \"Hello, world!\" kernel module");

static int __init my_init(void) {
  printk(KERN_INFO "Hello, world!\n");
  return 0;
}

static void __exit my_exit(void) {
  printk(KERN_INFO "Goodbye, world!\n");
}

module_init(my_init);
module_exit(my_exit);
```

> For more information about kernel module licensing and documentation: [The Linux Kernel Module Programming Guide - Licensing and Module Documentation](https://tldp.org/LDP/lkmpg/2.6/html/x279.html).

And now, the kerel module can compiled!
```bash
$ make
make -C /lib/modules/7.0.0/build M=/home/mayoub/hello_kernel modules
make[1]: Entering directory '/sources/linux-7.0'
make[2]: Entering directory '/home/mayoub/hello_kernel'
  CC [M]  hello_world.o
  MODPOST Module.symvers
  LD [M]  hello_world.ko
make[2]: Leaving directory '/home/mayoub/hello_kernel'
make[1]: Leaving directory '/sources/linux-7.0'
$ 
```

## Loading the module

- We use the `insmod` command to load the module into the kernel:
```bash
insmod hello_world.ko
```

- We can check that the module is loaded with the `lsmod` command:
```bash
lsmod | grep hello_world
hello_world            12288  0
```

- We can also check the kernel log with the `dmesg` command to see the message printed by our module:
```bash
dmesg | tail
[  932.681463] Hello, world!
```

- Finally, we can unload the module with the `rmmod` command:
```bash
rmmod hello_world
```

- And we can check the kernel log again to see the message printed by our module when it is unloaded:
```bash
dmesg | tail
[ 1021.390280] Goodbye, world!
```

- And see that the module is unloaded with the `lsmod` command:
```bash
lsmod | grep hello_world
```

Additionally, we can use the `modinfo` command to display information about our module:
```bash
$ modinfo hello_world.ko
filename:       /home/mayoub/hello_kernel/hello_world.ko
description:    A simple "Hello, world!" kernel module
author:         Jean-Proute De La Villardiaire
license:        GPL
depends:        
name:           hello_world
retpoline:      Y
vermagic:       7.0.0 SMP preempt mod_unload 
$ 
```

# Assignment 01 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [Loadable Kernel Module - Wikipedia](https://en.wikipedia.org/wiki/Loadable_kernel_module#Linux)
- [The Linux Kernel Module Programming Guide](https://tldp.org/LDP/lkmpg/2.6/html/index.html)
- [Building External Modules - Linux Kernel Documentation](https://docs.kernel.org/kbuild/modules.html)

Commands:
- [`lsmod`](https://www.man7.org/linux/man-pages/man8/lsmod.8.html)
- [`insmod`](https://www.man7.org/linux/man-pages/man8/insmod.8.html)
- [`rmmod`](https://www.man7.org/linux/man-pages/man8/rmmod.8.html)
- [`modinfo`](https://www.man7.org/linux/man-pages/man8/modinfo.8.html)
- [`dmesg`](https://www.man7.org/linux/man-pages/man1/dmesg.1.html)

Function:
- [`printk()`](https://www.kernel.org/doc/html/latest/core-api/printk-basics.html)

Files:
- [`Makefile`](https://github.com/Nimpoo/little-penguin-1/blob/6d2d5c52c915009b0af25ce8ce98b20db703838f/assignment01/Makefile)
- [`hello_world.c`](https://github.com/Nimpoo/little-penguin-1/blob/6d2d5c52c915009b0af25ce8ce98b20db703838f/assignment01/hello_world.c)
