# `debugfs`' File System

The `debugfs` file system is a special-purpose file system used for debugging and testing in the Linux kernel. You can, for example, inspect kernel data structures from the **kernel space** to the **user space**. It is a virtual file system that provides a way to access kernel information and debug features through a simple file interface.

As I said, it's a virtual **file system**, and that is mounted at `/sys/kernel/debug` by default. It's complicated to visualze how we can debug with the help of a directory mounted with the `debugfs` file system, so, let's explore it with some examples.
> If the `debugfs` file system is not mounted, you can mount it manually with the following command:
```bash
sudo mount -t debugfs none /sys/kernel/debug
```

With the help of this repository [Lina Versace - debugfs-tutorial](https://github.com/linyaa-kiwi/debugfs-tutorial), let's write a simple kernel module that creates a file in the `debugfs` file system:

### [Example 1](https://github.com/linyaa-kiwi/debugfs-tutorial/blob/e17e6475eb5cb28e152371463b07593b15af0247/example1/debugfs_example1.c)

```c
// SPDX-License-Identifier: GPL-2.0 OR MIT
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/debugfs.h>

MODULE_LICENSE("GPL");

static struct dentry *dir = 0;

static u32 hello = 123;

static int __init hello_init(void)
{
    dir = debugfs_create_dir("hello", NULL);
    if (!dir) {
        pr_err("Failed to create debugfs directory\n");
        return -1;
    }

    debugfs_create_u32("hello", 0644, dir, &hello);

    return 0;
}

static void __exit hello_exit(void)
{
    debugfs_remove_recursive(dir);
}
module_init(hello_init);
module_exit(hello_exit);
```
- `static struct dentry *dir = 0;`: is a pointer to a `dentry` structure, which represents a directory entry in the `debugfs` file system. It is initialized to `0`, indicating that it does not point to any directory entry yet.
> If you want to know more about the `dentry` object, you can read this [Litux - The Dentry Object](https://litux.nl/mirror/kerneldevelopment/0672327201/ch12lev1sec7.html) article, the structure is explained in detail.

- `static u32 hello = 123;`: is a variable of type `u32` (unsigned 32-bit integer) that will be used to store a value that can be read and written through the `debugfs` file system, we will see right after how to. It is initialized to `123`.
- `struct dentry *file;`: is a pointer to a `dentry` structure that will be used to represent the file created in the `debugfs` file system.
- `dir = debugfs_create_dir("hello", NULL);`: creates a directory named "hello" in the `debugfs` file system. The second argument is `NULL`, indicating that the directory will be created at the root of the `debugfs` file system. If the directory creation fails, an error message is printed, and the function returns `-1`.
```c
struct dentry *debugfs_create_dir(const char *name, struct dentry *parent);
```

- `debugfs_create_u32("hello", 0644, dir, &hello);`: creates a file named "hello" in the "hello" directory of the `debugfs` file system. The file will have read and write permissions for the owner and read-only permissions for others (0644). The value of the `hello` variable will be associated with this file, allowing users to read and write its value through the `debugfs` interface. It return no
```c
void debugfs_create_u32(const char *name, umode_t mode, struct dentry *parent, u32 *value);
```

- `debugfs_remove_recursive(dir);`: removes the "hello" directory and all its contents from the `debugfs` file system when the module is unloaded. We have to remove it manually in the `hello_exit` function to clean up the resources allocated by the module.

Now if you compile and load the module, you will see a new directory called `hello` in `/sys/kernel/debug`, and inside that directory, there will be a file named `hello`. You can read the value of the `hello` variable by reading the contents of the file, and you can change its value by writing to the file.
```bash
$ sudo ls /sys/kernel/debug
... ... ... ... hello ... ... ... ... ... ...
$ sudo cat /sys/kernel/debug/hello/hello
123
$ 
```
When you unload the module, the `hello` directory and its contents will be removed from the `debugfs` file system.

That's how we can use the `debugfs` file system to create a simple interface for debugging and testing kernel code. It provite many functions/tools to create files, directories, and other objects in the `debugfs` file system, allowing developers to expose kernel data structures and variables to user space for inspection and manipulation.

Now let's do the same, but with files operations, we will create a file that can be read and written to, and we will implement the `read` and `write` operations for that file.

### [Example 2](https://github.com/linyaa-kiwi/debugfs-tutorial/blob/e17e6475eb5cb28e152371463b07593b15af0247/example2/debugfs_example2.c)

```c
// SPDX-License-Identifier: GPL-2.0 OR MIT
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/debugfs.h>

MODULE_LICENSE("GPL");

static struct dentry *dir = 0;

static u32 sum = 123;

static int add_write_op(void *data, u64 val)
{
    sum += val;
    return 0;
}

DEFINE_SIMPLE_ATTRIBUTE(add_fops, NULL, add_write_op, "%llu\n");

static int __init hello_init(void)
{
    struct dentry *file;

    dir = debugfs_create_dir("hello", NULL);
    if (!dir) {
        pr_err("Failed to create debugfs directory\n");
        return -1;
    }

    file = debugfs_create_file("add", 0222, dir, NULL, &add_fops);
    if (!file) {
        pr_err("Failed to create debugfs file\n");
        debugfs_remove_recursive(dir);
        return -1;
    }

    debugfs_create_u32("sum", 0444, dir, &sum);

    return 0;
}

static void __exit hello_exit(void)
{
    debugfs_remove_recursive(dir);
}
module_init(hello_init);
module_exit(hello_exit);
```
- `static u32 sum = 123;`: is a variable of type `u32` (unsigned 32-bit integer) that will be used to store a value that can be read and written through the `debugfs` file system.
- `static int add_write_op(void *data, u64 val)`: is a function that will be called when a user writes to the "add" file in the `debugfs` file system. It takes two parameters: a pointer to user data (not used in this case) and a 64-bit unsigned integer value (`val`) that is written by the user. The function adds the value of `val` to the `sum` variable and returns `0`.
- `DEFINE_SIMPLE_ATTRIBUTE(add_fops, NULL, add_write_op, "%llu\n");`: is a macro that defines a simple file operations structure (`add_fops`) for the "add" file. It specifies that the file has no read operation (NULL), uses the `add_write_op` function for write operations, and formats the output as an unsigned long long integer ("%llu\n").
> [linux/include/linux/fs.h:DEFINE_SIMPLE_ATTRIBUTE - L.3546](https://github.com/torvalds/linux/blob/786262be6048deab760f68c8acc2c85607165894/include/linux/fs.h#L3546)

- `dir = debugfs_create_dir("hello", NULL);`: same as before, creates a directory named "hello" in the `debugfs` file system.
- `file = debugfs_create_file("add", 0222, dir, NULL, &add_fops);`: creates a file named "add" in the "hello" directory of the `debugfs` file system. The file will have write-only permissions for the owner (0222). The `add_fops` structure is passed as the file operations for this file, allowing users to write values to the file, which will be processed by the `add_write_op` function. If the file creation fails, an error message is printed, and the function cleans up by removing the "hello" directory and its contents before returning `-1`.
```c
struct dentry *debugfs_create_file(const char *name, umode_t mode, struct dentry *parent, void *data, const struct file_operations *fops);
```
- `debugfs_create_u32("sum", 0444, dir, &sum);`: creates a file named "sum" in the "hello" directory of the `debugfs` file system. The file will have read-only permissions for the owner and others (0444). The value of the `sum` variable will be associated with this file, allowing users to read its value through the `debugfs` interface.

Concretly, this module creates a directory named "hello" in the `debugfs` file system and a write-only file named "add" inside that directory. When a user writes a value to the "add" file, the `add_write_op` function is called, which adds the written value to the `sum` variable. The module provides a simple interface for users to interact with kernel data structures through the `debugfs` file system.

```bash
$ sudo ls /sys/kernel/debug/hello/
add  sum
$ sudo cat /sys/kernel/debug/hello/add
cat: /sys/kernel/debug/hello/add: Permission denied
$ sudo cat /sys/kernel/debug/hello/sum
123
$ sudo cat /sys/kernel/debug/hello/sum
126
$ 
```

The module works as expected, the `sum` variable is updated when we write to the `add` file, and we can read the updated value from the `sum` file.

## Multi source kernel module

Let's do something more complex now, while creating a kernel module which creates a directory, and inside 3 different files with their utilities:
- `id`: Same as the [Assignment 05 misc device driver `hello_misc_device.c`](https://github.com/Nimpoo/little-penguin-1/blob/21851b5086954f7ecfa960cec877a919cac33222/assignment05/hello_misc_device.c), takes a string as input ("mayoub") or fails, and returns ("mayoub") if it's readed.
- `jiffies`: Returns the current value of the `jiffies` timer when readed. Read-only by any users.
- `foo`: Data written should be stored. Readable by any users, written-only by root.

We have multiple things to do, we can do everything in the same file but we don't, shame if I explain why.

### Header

First, let's write a header file, where our `dentry` structure will be defined, for the directory and the files.

`assignment07.h`
```c
/* SPDX-License-Identifier: GPL-2.0 */
#ifndef ASSIGNMENT07_H
#define ASSIGNMENT07_H

struct module_debugfs {
    struct dentry *dir;
    struct dentry *id_file;
    struct dentry *jiffies_file;
    struct dentry *foo_file;
};

extern const struct file_operations id_fops;
extern const struct file_operations jiffies_fops;
extern const struct file_operations foo_fops;   

// I explain this later.
extern struct mutex foo_mutex;

#endif
```
- `struct module_debugfs`: is a structure that contains pointers to `dentry` structures for the directory and the files created in the `debugfs` file system. It has four members:
  - `dir`: a pointer to the `dentry` structure representing the "hello" directory.
  - `id_file`: a pointer to the `dentry` structure representing the "id" file.
  - `jiffies_file`: a pointer to the `dentry` structure representing the "jiffies" file.
  - `foo_file`: a pointer to the `dentry` structure representing the "foo" file.

- `extern const struct file_operations [id_fops - jiffies_fops - foo_fops];`: declares an external constant structure of type `file_operations` for the "id" file. This structure defines the file operations (read, write, etc.) for each file.

### Main file

`main.c`
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/debugfs.h>

#include "assignment07.h"

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("Kernel module that create 3 virtual files for debug purposes.");

struct data *debugfs_data;

static int __init debugfs_init(void)
{
    debugfs_data = kmalloc(sizeof(struct data), GFP_KERNEL);
    if (!debugfs_data) {
        pr_err("Failed to allocate memory for `debugfs_data`.\n");
        return -ENOMEM;
    }

    debugfs_data.dir = debugfs_create_dir("fortytwo", NULL);
    if (!debugfs_data.dir) {
        pr_err("Failed to create debugfs directory.\n");
        kfree(debugfs_data);
        return -ENOMEM;
    }
}

static void __exit debugfs_exit(void)
{
    debugfs_remove_recursive(debugfs_data.dir);
    kfree(debugfs_data);
}
module_init(debugfs_init);
module_exit(debugfs_exit);
```
- `struct data *debugfs_data;`: as we have seen before, a pointer to a structure that will hold the `dentry` structures for the directory and files created in the `debugfs` file system. It is used to manage the resources allocated for the module.
- `debugfs_data = kmalloc(sizeof(struct data), GFP_KERNEL);`: allocates memory for the `debugfs_data` structure using `kmalloc`. The size of the structure is determined by `sizeof(struct data)`, and the allocation is done with the `GFP_KERNEL` flag, which indicates that the allocation can sleep if necessary. *The allocation can sleep?* It means that the allocation can block the current thread until memory becomes available, which is allowed in kernel space when the allocation is not in an interrupt context. If the allocation fails, an error message is printed, and the function returns `-ENOMEM`, indicating that there was not enough memory to allocate the structure.
> Go see: [Docs Kernel - Memory Allocation Guide - Get Free Page flags](https://www.kernel.org/doc/html/next/core-api/memory-allocation.html#get-free-page-flags)

- `debugfs_data.dir = debugfs_create_dir("fortytwo", NULL);`: same as before, creates a directory named "fortytwo" in the `debugfs` file system. If the directory creation fails, an error message is printed, the allocated memory for `debugfs_data` is freed using `kfree`, and the function returns `-ENOMEM`.
- `debugfs_remove_recursive(debugfs_data.dir);`: removes the "fortytwo" directory and all its contents from the `debugfs` file system when the module is unloaded. It cleans up the resources allocated for the module.
- `kfree(debugfs_data);`: frees the memory allocated for the `debugfs_data` structure when the module is unloaded, preventing memory leaks.

Okay, unitil now it was not really complicated, because we had all the theory. Time for the files now.

### Id file

We can create the `id` file in a separate file called `id.c`. We just need to copy the [`hello_misc_device.c`](https://github.com/Nimpoo/little-penguin-1/blob/21851b5086954f7ecfa960cec877a919cac33222/assignment05/hello_misc_device.c) file and make some adjustments.
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

#define LOGIN_SIZE 6
#define LOGIN "mayoub"

static ssize_t id_write(struct file *file, const char __user *user_buf, size_t user_len, loff_t *ppos)
{
	char buf[LOGIN_SIZE];

	if (user_len != LOGIN_SIZE) {
		pr_err("id_file debugfs - `id` write function called with incorrect login length.\n");
		return -EINVAL;
	}

	if (copy_from_user(buf, user_buf, user_len)) {
		pr_err("id_file debugfs - Copy from user failed.\n");
		return -EFAULT;
	}

	if (memcmp(buf, LOGIN, LOGIN_SIZE) != 0) {
		pr_err("id_file debugfs - Incorrect login.\n");
		return -EINVAL;
	}

	pr_info("id_file debugfs - `id` write called.\n");
	return user_len;
}

static ssize_t id_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos)
{
	if (!user_buf) {
		pr_err("id_file debugfs - `id` read function called with a NULL user' buffer.\n");
		return -EINVAL;
	}

	if (*ppos >= LOGIN_SIZE) {
		pr_info("id_file debugfs - `id` read function called but all the data has been read.\n");
		return 0; // EOF
	}

	int len = user_len < LOGIN_SIZE - *ppos ? user_len : LOGIN_SIZE - *ppos;

	if (copy_to_user(user_buf, LOGIN + *ppos, len)) {
		pr_err("id_file debugfs - Copy to user failed.\n");
		return -EFAULT;
	}

	pr_info("id_file debugfs - `id` read called.\n");
	*ppos += len;
	return len;
}

static int id_open(struct inode *inode, struct file *file)
{
	pr_info("id_file debugfs [%d, %d] - `id` open called.\n", iminor(inode), imajor(inode));
	return 0;
}

static int id_close(struct inode *inode, struct file *file)
{
	pr_info("id_file debugfs [%d, %d] - `id` close called.\n", iminor(inode), imajor(inode));
	return 0;
}

static const struct file_operations id_fops = {
	.owner = THIS_MODULE,
	.read = id_read,
	.write = id_write,
	.open = id_open,
	.release = id_close,
};
EXPORT_SYMBOL(id_fops);
```
- `__init` and `__exit` are removed because we don't need them anymore, the module is already initialized in the `main.c` file.
- `EXPORT_SYMBOL(id_fops);`: makes the `id_fops` structure available to other kernel modules. This allows the `main.c` file to access the `id_fops` structure and use it when creating the "id" file in the `debugfs` file system.

Now we can create the `id` file in the `debugfs_init` function in the `main.c` file, after creating the directory:
```c
debugfs_data.id_file = debugfs_create_file("id", 0666, debugfs_data.dir, NULL, &id_fops);
if (!debugfs_data.id_file) {
    pr_err("Failed to create debugfs id file.\n");
    debugfs_remove_recursive(debugfs_data.dir);
    kfree(debugfs_data);
    return -ENOMEM;
}
```

### Jiffies file

First at all: what is a `jiffy`?
A `jiffy` is the unit of time used by the Linux kernel to measure time intervals: the interval between two system timer interrupt ticks. The jiffies hold the number of ticks that have occurred since the system booted. The variable is initialized by the kernel to zero at boot, and it is increased by one at each timer interrupt. **Each increment is called a <u>tick</u>**.
> An article from the [Oracle Linux Blog - Jiffies](https://blogs.oracle.com/linux/jiffies-the-heartbeat-of-the-linux-operating-system) explore its source code more in depth, and explain deeper how to use it, read it!

Let's learn how to use `jiffies` in a kernel module. We have to create a file that is read-only, and when readed, it returns the current value of the `jiffies` timer.
So we need to define the file operations and its`file_operations` structure for the `jiffies` file:
- `open` operation
- `close` operation
- `read` operation

`jiffies.c`
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/jiffies.h>

static int jiffies_open(struct inode *inode, struct file *file)
{
    pr_info("jiffies_file [%d, %d] - `jiffies` open called.\n", iminor(inode), imajor(inode));
    return 0;
}

static int jiffies_close(struct inode *inode, struct file *file)
{
    pr_info("jiffies_file [%d, %d] - `jiffies` close called.\n", iminor(inode), imajor(inode));
    return 0;
}

static ssize_t jiffies_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos)
{
    if (!user_buf) {
        pr_err("jiffies_read - `jiffies` read function called with a NULL user' buffer.\n");
        return -EINVAL;
    }

    
}

static const struct file_operations jiffies_fops = {
    .owner = THIS_MODULE,
    .read = jiffies_read,
    .open = jiffies_open,
    .release = jiffies_close,
};
EXPORT_SYMBOL(jiffies_fops);
```






























# Sources

Documentation:
- [Docs Kernel - debugfs](https://www.kernel.org/doc/html/latest/filesystems/debugfs.html)
- [github/linyaa-kiwi/debugfs-tutorial](https://github.com/linyaa-kiwi/debugfs-tutorial)
- [github/jbettini/Little-Penguin-1 - Wiki](https://github.com/jbettini/Little-Penguin-1/wiki/Assignment-07:-DebugFS)
- [Litux - The Dentry Object](https://litux.nl/mirror/kerneldevelopment/0672327201/ch12lev1sec7.html)
- [Docs Kernel - Building External Modules](https://docs.kernel.org/kbuild/modules.html)
- [Docs Kernel - Memory Allocation Guide](https://www.kernel.org/doc/html/latest/core-api/memory-allocation.html)
- [Oracle Linux Blog - Jiffies](https://blogs.oracle.com/linux/jiffies-the-heartbeat-of-the-linux-operating-system)
- [Docs Kernel - Generic Error Codes](https://docs.kernel.org/userspace-api/media/gen-errors.html)

Files:
- 

Functions:
- [`debugfs_create_dir()`](https://www.kernel.org/doc/html/latest/filesystems/api-summary.html#c.debugfs_create_dir)
- [`debugfs_create_file()`](https://manpages.debian.org/testing/linux-manual-4.8/debugfs_create_file.9.en.html)
- [`debugfs_create_u32()`](https://www.kernel.org/doc/html/latest/filesystems/api-summary.html#c.debugfs_create_u32)
- [`debugfs_remove_recursive()`](https://manpages.debian.org/experimental/linux-manual-4.12/debugfs_remove_recursive.9.en.html)
- [`kmalloc()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kmalloc)
- [`kfree()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kfree)

Linux Kernel Source Code:
- [`linux/fs/debugfs/file.c`](https://github.com/torvalds/linux/blob/786262be6048deab760f68c8acc2c85607165894/fs/debugfs/file.c)
- [`linux/kernel/time/jiffies.c`](https://github.com/torvalds/linux/blob/786262be6048deab760f68c8acc2c85607165894/kernel/time/jiffies.c)
