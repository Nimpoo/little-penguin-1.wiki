# Misc Character Device Driver

Before introduce anything, let's see and clarify a bunch of definitions and concepts that can help us to understand the Misc Character Device Driver:

- **Linux Kernel Module**: A Linux kernel module is a piece of code that can be loaded into the kernel at runtime to extend its functionality. It allows developers to add new features or device drivers without recompiling the entire kernel (we already see this before, nothing new here, just a reminder).

A **Loadable kernel module** (LKM) is useful for not having to recompile the kernel every time we want to add a new device. It's different from a **User Program**: both of them are pieces of code that can be executed by the operating system, but there is the differences:
- **Kernel Module** have separate memory space from the user space, and it runs in kernel mode, which means it has access to all system resources and can execute privileged instructions. It can also interact directly with hardware devices and the kernel itself.
- **User Program** runs in user mode, which means it has limited access to system resources, and it cannot execute privileged instructions. It can only interact with the kernel through system calls, which are a set of predefined functions that allow user programs to request services from the kernel.

**Loadable kernel modules** (LKM) serves various purposes, the most common are: **Linux Device Drivers**, **Filesystem Drivers**, **System Calls**.

- **Linux Device Driver**: is a specific type of kernel module that allows the operating system to communicate with hardware devices. It acts as a bridge between the hardware and the software, enabling the OS to control and interact with the device, without knowing the details of how the hardware works.

**Linux Kernel Modules** are different from **Linux Device Drivers**: both of them are pieces of code that can be loaded into the kernel at runtime, but there is the differences:
- **Linux Kernel Module** is a bit of compiled code that can be inserted into the kernel at run-time, and it can serve various purposes, such as adding new features or functionality to the kernel, or providing support for new hardware devices. Loaded with `insmod` or `modprobe` commands.
- **Linux Device Driver** is a bit of code that runs in the kernel to talk to some hardware device. It is a specific type of kernel module that provides an interface between the operating system and the hardware device, allowing the OS to control and interact with the device. *Remember a **Device Driver** <u>drives</u> the hardware device, and it is a piece of software that allows the operating system to communicate with the hardware device. Almost every piece of hardware has an associated Device Driver.*

<u>Let's focus on **Linux Device Drivers** for now.</u>

We already have seen that a **Linux Device Driver** is a piece of code that allows the operating system to communicate with hardware devices. It acts as a bridge between the hardware and the software, enabling the OS to control and interact with the device, without knowing the details of how the hardware works, it acts as a translator between the two.

A **Linux Device Driver** has several types, and the one that we are interested is the **Character Device Driver**.
A **Character Device Driver** is a type of device driver that allows the operating system to communicate with character devices, which are devices that transmit data one character at a time, such as keyboards, mice, and serial ports. It provides a simple interface for reading and writing data to the device, and it can be accessed through special files in the `/dev` directory.
A concrete example of a **Character Device Driver** is the `/dev/null` device, which discards any data written to it and returns an end-of-file (EOF) when read from. Another example is the `/dev/tty` device, which represents the terminal and allows the user to interact with the system through a command-line interface.
A **Character Device Driver** has a *major number* and a *minor number*, which are used to identify the device and its associated driver. The major number identifies the driver associated with the device, while the minor number identifies the specific device instance. For example, the `/dev/ttyS0` device has a major number of 4 and a minor number of 64, which corresponds to the first serial port on the system.

<u>From now, we have the minimum to understand what a **Misc Character Device Driver** is, before going through the conception of it.</u>

A **Misc Character Device Driver** is a type of character device driver that provides a simple interface for communicating with *miscellaneous* devices ("misc" for "miscellaneous"), which can be any type of devices. It allows the operating system to communicate with these devices through special files in the `/dev` directory, and it can be accessed using standard file operations such as read, write, and ioctl.

In comparation of **Character Device Driver**, a **Misc Character Device Driver** has a fixed major number `10`, which is reserved for miscellaneous devices, the minor number is user-defined. And the device file is automatically created in the `/dev` directory, whereas for a **Character Device Driver** you have to create the device file manually.

## Writing a Misc Character Device Driver

We can take our previous "Hello, keyboard!" kernel module and modify it to be a **Misc Character Device Driver**.

### 1. Create a `struct miscdevice` and fill it with the following fields

```c
#include <linux/miscdevice.h>

static struct miscdevice fortytwo_misc_device = {
		.minor = MISC_DYNAMIC_MINOR,  // Use dynamic minor number
		.name = "fortytwo",           // Name of the device
		.fops = &hello_fops,          // Pointer to file operations structure
};
```

We have to create a `struct miscdevice` and fill it with the following fields:
```c
struct miscdevice {
	int minor;
	const char *name;
	struct file_operations *fops;
	struct miscdevice *next, *prev;
};
```
- **`minor`**: The minor number of the device. If set to `MISC_DYNAMIC_MINOR`, the kernel will assign a dynamic minor number to the device, it's recommended to put this macro because every misc driver need to have a different minor number. This integer is the link between the device file and the driver, and it is used to identify the specific device instance.
- **`name`**: The name of the device. This is used to create the device file in the `/dev` directory, and it should be unique for each device. The name is also used to identify the device in the kernel log messages.
- **`fops`**: A pointer to a `struct file_operations` that defines the file operations for the device. This structure contains function pointers for the various file operations that can be performed on the device, such as open, read, write, and ioctl. The `fops` field is used to associate the device with its corresponding file operations, allowing the kernel to handle requests for the device appropriately (the `struct file_operations` will be explained better with its writting in the misc driver we actually write). For more information: [EmbeTroniX - Cdev structure and File Operations – Linux Device Driver Tutorial Part 6](https://embetronicx.com/tutorials/linux/device-drivers/cdev-structure-and-file-operations-of-character-drivers/).
- **`next`** and **`prev`**: Pointers to manage the linked list of miscellaneous devices. These fields are used internally by the kernel to maintain a list of all registered miscellaneous devices, allowing for efficient management and lookup of devices.

### 2. Register and deregister the device with the kernel

```c
static int __init my_init(void) {
	int status;

	printk(KERN_INFO "fortytwo_misc_device - Hello, misc device!\n");
	status = misc_register(&fortytwo_misc_device); // Register the device with the kernel, return 0 on success, negative error code on failure
	if (status) {
		printk(KERN_ERR "fortytwo_misc_device - Unable to register misc device.\n");
		return status;
	}
	return 0;
}
```
The `misc_register()` function is used to register the miscellaneous device with the kernel. It takes a pointer to the `struct miscdevice` as an argument and returns 0 on success or a negative `errno` code on failure. If the registration is successful, the device will be available for use, and the kernel will create a corresponding device file in the `/dev` directory.

```c
static void __exit my_exit(void) {
	printk(KERN_INFO "fortytwo_misc_device - Goodbye, misc device!\n");
	misc_deregister(&fortytwo_misc_device); // Deregister the device from the kernel
}
```
`misc_deregister()` function is used to deregister the miscellaneous device from the kernel. It takes a pointer to the `struct miscdevice` as an argument and removes the device from the kernel's list of registered devices. After deregistration, the device will no longer be available for use, and the corresponding device file in the `/dev` directory will be removed. It returns nothing.

### 3. Implement the file operations for the device

```c
static const struct file_operations fops = {
	.owner = THIS_MODULE,
	.read = my_read,
	.write = my_write,
	.open = my_open,
	.release = my_close,
};
```
`file_operations` is a structure that looks like this:
```c
struct file_operations {
    struct module *owner;
    loff_t (*llseek) (struct file *, loff_t, int);
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    ssize_t (*read_iter) (struct kiocb *, struct iov_iter *);
    ssize_t (*write_iter) (struct kiocb *, struct iov_iter *);
    int (*iterate) (struct file *, struct dir_context *);
    int (*iterate_shared) (struct file *, struct dir_context *);
    unsigned int (*poll) (struct file *, struct poll_table_struct *);
    long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
    long (*compat_ioctl) (struct file *, unsigned int, unsigned long);
    int (*mmap) (struct file *, struct vm_area_struct *);
    int (*open) (struct inode *, struct file *);
    int (*flush) (struct file *, fl_owner_t id);
    int (*release) (struct inode *, struct file *);
    int (*fsync) (struct file *, loff_t, loff_t, int datasync);
    int (*fasync) (int, struct file *, int);
    int (*lock) (struct file *, int, struct file_lock *);
    ssize_t (*sendpage) (struct file *, struct page *, int, size_t, loff_t *, int);
    unsigned long (*get_unmapped_area)(struct file *, unsigned long, unsigned long, unsigned long, unsigned long);
    int (*check_flags)(int);
    int (*flock) (struct file *, int, struct file_lock *);
    ssize_t (*splice_write)(struct pipe_inode_info *, struct file *, loff_t *, size_t, unsigned int);
    ssize_t (*splice_read)(struct file *, loff_t *, struct pipe_inode_info *, size_t, unsigned int);
    int (*setlease)(struct file *, long, struct file_lock **, void **);
    long (*fallocate)(struct file *file, int mode, loff_t offset,
              loff_t len);
    void (*show_fdinfo)(struct seq_file *m, struct file *f);
#ifndef CONFIG_MMU
    unsigned (*mmap_capabilities)(struct file *);
#endif
    ssize_t (*copy_file_range)(struct file *, loff_t, struct file *,
            loff_t, size_t, unsigned int);
    int (*clone_file_range)(struct file *, loff_t, struct file *, loff_t,
            u64);
    ssize_t (*dedupe_file_range)(struct file *, u64, u64, struct file *,
            u64);
};
```
It's scary... But we don't need to implement all of them, we can implement only the ones we need. The most common ones are:
- **`struct module *owner`** (*`owner`*): This is not an operation, but a pointer to the module that owns the file operations. It is used to prevent the module from being unloaded while it is in use. The `THIS_MODULE` macro (initialized in `<linux/module.h>`) is used to set this field to the current module.
- **`ssize_t (*read) (struct file *, char __user *, size_t, loff_t *)`** (*`read`*): This is used to retrieve data from the device. It should return the number of bytes read or a negative error code on failure. A null pointer in this position causes the read system call to fail with `-EINVAL` (“Invalid argument”).
- **`ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *)`** (*`write`*): It used to send data to the device. If `NULL`, `-EINVAL` is returned to the program calling the write system call. The return value, if non-negative, represents the number of bytes successfully written.
- **`int (*open) (struct inode *, struct file *)`** (*`open`*): This is called when the device file is opened. It should return 0 on success or a negative error code on failure.
- **`int (*release) (struct inode *, struct file *)`** (*`release`*): This is called when the device file is closed. It should return 0 on success or a negative error code on failure.

And now we can implement the file operations for our device. Let's begin by implementing the `open` and `release` functions:

```c
static int my_open(struct inode *inode, struct file *file) {
	printk(KERN_INFO "fortytwo_misc_device [%d, %d] - my_open() called\n", iminor(inode), imajor(inode));
	return 0;
}

static int my_close(struct inode *inode, struct file *file) {
	printk(KERN_INFO "fortytwo_misc_device [%d, %d] - my_close() called\n", iminor(inode), imajor(inode));
	return 0;
}
```
`iminor()` and `imajor()` are macros that retrieve the minor and major numbers from the `struct inode` respectively. These numbers are used to identify the specific device instance being accessed.

```c
#define LOGIN_SIZE 6
#define LOGIN "mayoub"

static ssize_t my_write(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos) {
	char buf[LOGIN_SIZE];

	if (user_len > LOGIN_SIZE) {
		printk(KERN_ERR "fortytwo_misc_device - my_write() called with: user_len > LOGIN_SIZE.\n");
		return -EINVAL;
	}

	if (copy_from_user(buf, user_buf, user_len)) {
		printk(KERN_ERR "fortytwo_misc_device - my_write() called with: copy_from_user() failed.\n");
		return -EFAULT;
	}

	if (memcmp(buf, LOGIN, LOGIN_SIZE) != 0) {
		printk(KERN_INFO "fortytwo_misc_device - my_write() called with incorrect login.\n");
		return -EINVAL;
	}

	printk(KERN_INFO "fortytwo_misc_device - my_write() called\n");
	return user_len;
}
```
The goal of the `my_write()` function is to check if the user input matches a predefined login string.
- Checks if the length of the user input exceeds the defined `LOGIN_SIZE`. If it does, it returns an error code `-EINVAL`.
- Uses `copy_from_user()` to safely copy data from user space to kernel space. If this operation fails, it returns an error code `-EFAULT`. `copy_from_user()` is a kernel function that safely copies data from user space to kernel space, handling any potential issues with memory access, the user write from the user space, and for security reasons, the kernel cannot directly access user space memory, so this function is used to perform the copy operation safely.
- Compares the copied data with the predefined login string using `memcmp()`. If they do not match, it returns an error code `-EINVAL`.
- If all checks pass, it logs a message indicating that the write operation was successful and returns the length of the user input.
> `-EINVAL` is a standard error code in Linux that stands for "Invalid argument." It is used to indicate that a function received an argument that is not valid or appropriate for the operation being performed. `-EFAULT` is another standard error code in Linux that stands for "Bad address."

```c
static ssize_t my_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos) {
	if (!user_buf) {
		printk(KERN_ERR "fortytwo_misc_device - my_read() called with: user_buf is NULL.\n");
		return -EINVAL;
	}

	if (*ppos >= LOGIN_SIZE) {
		printk(KERN_INFO "fortytwo_misc_device - my_read() called with: *ppos >= LOGIN_SIZE.\n");
		return 0; // EOF
	}

	int len = user_len < LOGIN_SIZE - *ppos ? user_len : LOGIN_SIZE - *ppos;

	if (copy_to_user(user_buf, LOGIN + *ppos, len)) {
		printk(KERN_ERR "fortytwo_misc_device - my_read() called with: copy_to_user() failed.\n");
		return -EFAULT;
	}

	printk(KERN_INFO "fortytwo_misc_device - my_read() called\n");
	*ppos += len;
	return len;
}
```
- The `my_read()` function is responsible for reading data from the device and sending it to user space.
- It first checks if the `user_buf` pointer is `NULL`. If it is, it returns an error code `-EINVAL`. If it's `NULL`, it means that the user space program did not provide a valid buffer to store the read data.
- It then checks if the current position (`*ppos`) is greater than or equal to `LOGIN_SIZE`. If it is, it returns 0, indicating that the end of the file (EOF) has been reached. If not, it calculates the number of bytes to read based on the remaining data and the requested length.
- It uses `copy_to_user()` to safely copy data from kernel space to user space. If this operation fails, it returns an error code `-EFAULT`. `copy_to_user()` is a kernel function that safely copies data from kernel space to user space, handling any potential issues with memory access. The kernel cannot directly access user space memory, so this function is used to perform the copy operation safely.
- If the copy operation is successful, updates the current position (`*ppos`) by the number of bytes read, and returns the number of bytes read.

## The final code of the Misc Character Device Driver

```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/miscdevice.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("A simple Linux misc character device driver");

#define LOGIN_SIZE 6
#define LOGIN "mayoub"

static ssize_t my_write(struct file *file, const char __user *user_buf, size_t user_len, loff_t *ppos)
{
	char buf[LOGIN_SIZE];

	if (user_len != LOGIN_SIZE) {
		pr_err("fortytwo_misc_device - My write function called with incorrect login length.\n");
		return -EINVAL;
	}

	if (copy_from_user(buf, user_buf, user_len)) {
		pr_err("fortytwo_misc_device - Copy from user failed.\n");
		return -EFAULT;
	}

	if (memcmp(buf, LOGIN, LOGIN_SIZE) != 0) {
		pr_err("fortytwo_misc_device - Incorrect login.\n");
		return -EINVAL;
	}

	pr_info("fortytwo_misc_device - My write called.\n");
	return user_len;
}

static ssize_t my_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos)
{
	if (!user_buf) {
		pr_err("fortytwo_misc_device - My read function called with a NULL user' buffer.\n");
		return -EINVAL;
	}

	if (*ppos >= LOGIN_SIZE) {
		pr_info("fortytwo_misc_device - My read function called but all the data has been read.\n");
		return 0; // EOF
	}

	int len = user_len < LOGIN_SIZE - *ppos ? user_len : LOGIN_SIZE - *ppos;

	if (copy_to_user(user_buf, LOGIN + *ppos, len)) {
		pr_err("fortytwo_misc_device - Copy to user failed.\n");
		return -EFAULT;
	}

	pr_info("fortytwo_misc_device - My read called.\n");
	*ppos += len;
	return len;
}

static int my_open(struct inode *inode, struct file *file)
{
	pr_info("fortytwo_misc_device [%d, %d] - My open called.\n", iminor(inode), imajor(inode));
	return 0;
}

static int my_close(struct inode *inode, struct file *file)
{
	pr_info("fortytwo_misc_device [%d, %d] - My close called.\n", iminor(inode), imajor(inode));
	return 0;
}

static const struct file_operations hello_fops = {
	.owner = THIS_MODULE,
	.read = my_read,
	.write = my_write,
	.open = my_open,
	.release = my_close,
};

static struct miscdevice fortytwo_misc_device = {
		.minor = MISC_DYNAMIC_MINOR,  // Use dynamic minor number
		.name = "fortytwo",           // Name of the device
		.fops = &hello_fops,          // Pointer to file operations structure
};

static int __init my_init(void)
{
	int status;

	pr_info("fortytwo_misc_device - Hello, misc device!\n");

	// Register the device with the kernel, return 0 on success, negative error code on failure
	status = misc_register(&fortytwo_misc_device);
	if (status) {
		pr_err("fortytwo_misc_device - Unable to register misc device.\n");
		return status;
	}
	return 0;
}

static void __exit my_exit(void)
{
	pr_info("fortytwo_misc_device - Goodbye, misc device!\n");
	misc_deregister(&fortytwo_misc_device); // Deregister the device from the kernel
}

module_init(my_init);
module_exit(my_exit);
```
> Everything was normalized.

Time to compile and test our Misc Character Device Driver.

```bash
$ make
$ insmod fortytwo_misc_device.ko
$ ls -la /dev/fortytwo
crw------- 1 root root 10, 258 Aug 12 13:36 /dev/fortytwo
$ 
```

Ok the device file is created, now let's test it with the `cat` and `echo` commands.

```bash
$ echo -n "test" > /dev/fortytwo
-bash: echo: write error: Invalid argument
$ echo -n "mayoub" > /dev/fortytwo
# The command success.
$ cat /dev/fortytwo
mayoub$ dmesg | tail -n 10
[ 2408.370624] fortytwo_misc_device - Hello, misc device!
[ 2477.169297] fortytwo_misc_device [258, 10] - My open called.
[ 2477.169468] fortytwo_misc_device - My write function called with incorrect login length.
[ 2477.169668] fortytwo_misc_device [258, 10] - My close called.
[ 2484.345400] fortytwo_misc_device [258, 10] - My open called.
[ 2484.345582] fortytwo_misc_device - My write called.
[ 2484.345680] fortytwo_misc_device [258, 10] - My close called.
[ 2518.413952] fortytwo_misc_device [258, 10] - My open called.
[ 2518.415274] fortytwo_misc_device - My read called.
[ 2518.415570] fortytwo_misc_device - My read function called but all the data has been read.
[ 2518.415827] fortytwo_misc_device [258, 10] - My close called.
$ 
```

Ok everything is working as expected.

# Assignment 05 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [The Linux Kernel - Character device drivers](https://linux-kernel-labs.github.io/refs/heads/master/labs/device_drivers.html)
- [EmbeTroniX - Misc Device Driver – Linux Device Driver Tutorial Part 32](https://embetronicx.com/tutorials/linux/device-drivers/misc-device-driver/)
> Tutorial from the beginning: [EmbeTroniX - Linux Device Driver Tutorial – Part 1 | Introduction](https://embetronicx.com/tutorials/linux/device-drivers/linux-device-driver-part-1-introduction/)
- [Let's code a Linux Driver - 27: Misc device - The easy way to use device files in a LKM](https://youtu.be/kX7Mqw_e3JA?si=bOYKuvnPMcR91IC2) - [Johannes 4GNU_Linux](https://youtube.com/@johannes4gnu_linux96?si=lkYIPMEJKNMFz5W4)
> The full playlist: [Let's code a Linux Driver](https://www.youtube.com/watch?v=DZrb9oSEzlU&list=PLCGpd0Do5-I3b5TtyqeF1UdyD4C-S-dMa)
- [Null device `/dev/null`](https://en.wikipedia.org/wiki/Null_device)
- [Docs Kernel - Generic Error Codes](https://docs.kernel.org/userspace-api/media/gen-errors.html)

Functions:
- [`copy_from_user()`](https://manpages.debian.org/testing/linux-manual-4.8/__copy_from_user.9.en.html)
- [`copy_to_user()`](https://manpages.debian.org/testing/linux-manual-4.8/__copy_to_user.9.en.html)

Files:
- [`hello_misc_device.c`](https://github.com/Nimpoo/little-penguin-1/blob/21851b5086954f7ecfa960cec877a919cac33222/assignment05/hello_misc_device.c)
- [`Makefile`](https://github.com/Nimpoo/little-penguin-1/blob/21851b5086954f7ecfa960cec877a919cac33222/assignment05/Makefile)
