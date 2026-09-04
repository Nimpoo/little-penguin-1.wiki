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
… … … … hello … … … … … …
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

---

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

---

### Main file

`main.c`
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT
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
	if (debugfs_data) {
		pr_info("DebugFS module - removing directory and files.\n");
		debugfs_remove_recursive(debugfs_data.dir);
		kfree(debugfs_data);
	}
	pr_info("DebugFS module exited.\n");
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

---

### Id file

We can create the `id` file in a separate file called `id.c`. We just need to copy the [`hello_misc_device.c`](https://github.com/Nimpoo/little-penguin-1/blob/21851b5086954f7ecfa960cec877a919cac33222/assignment05/hello_misc_device.c) file and make some adjustments.

`id.c`:
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include "assignment07.h"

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

---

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

#include "assignment07.h"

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

	char buf[64];
	u64 jiffies = get_jiffies_64();
	int len = snprintf(buf, sizeof(buf), %llu, jiffies)

	pr_info("jiffies_file debugfs - `id` read called.\n");
	return simple_read_from_buffer(user_bu, user_len, ppos, buf, len);
}

static const struct file_operations jiffies_fops = {
	.owner = THIS_MODULE,
	.read = jiffies_read,
	.open = jiffies_open,
	.release = jiffies_close,
};

EXPORT_SYMBOL(jiffies_fops);
```
Start for the explanations:
- `u64 jiffies = get_jiffies_64();`: retrieves the current value of the `jiffies` timer using the `get_jiffies_64()` function. This function returns a 64-bit unsigned integer representing the number of ticks that have occurred since the system booted.
- `int len = snprintf(buf, sizeof(buf), %llu, jiffies)`: the `sprintf()` function is to format the `jiffies` value as a string and store it in the `buf` buffer. The format specifier `%llu` is used to print the 64-bit unsigned integer value of `jiffies`. The function returns the number of characters written to the buffer, which is stored in the `len` variable.
```c
int snprintf(char *str, size_t size, const char *format, …)
```

- `return simple_read_from_buffer(user_bu, user_len, ppos, buf, len);`: reads the formatted `jiffies` value from the `buf` buffer and copies it to the user-space buffer (`user_buf`). The `simple_read_from_buffer()` function handles the reading operation, taking care of the user-space buffer size and the current file position (`ppos`). It returns the number of bytes read or an error code if the operation fails.
```c
ssize_t simple_read_from_buffer(void __user *to, size_t count, loff_t *ppos, const void *from, size_t available)
```

> *During my research and doing this assignment, I was so confused of **how** we create "files" like that and interact with them differently as usual files. <u>In **Unix**, everything is a file</u>, but not all files are the same. The files we create in the `debugfs` file system are virtual files, and they are not stored on disk. In the other side, regular files are stored on disk and have a physical representation. The virtual files in `debugfs` are created and managed by the kernel, and they provide an interface to access kernel data structures and variables. The file operations we define for these virtual files allow us to customize how they behave when read or written to, enabling us to expose specific kernel information to user space in a controlled manner. <u>IMPORTANT</u>: keep always in mind what is **kernel space** and what is **user space**.*
[Wikipedia - User Space and Kernel Space](https://en.wikipedia.org/wiki/User_space_and_kernel_space)

---

### Foo file

The `foo` file need to:
- be writable root-only and up to one page (4096 bytes or 4 kilobytes)
- be readable by any users
- return the last value written to it when readed
- lock to handle concurrent read/write operations

First, construct our "template":
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include "assignment07.h"

static int foo_open(struct inode *inode, struct file *file)
{
	pr_info("foo_file [%d, %d] - `foo` open called.\n", iminor(inode), imajor(inode));
	return 0;
}

static int foo_close(struct inode *inode, struct file *file)
{
	pr_info("foo_file [%d, %d] - `foo` close called.\n", iminor(inode), imajor(inode));
	return 0;
}

static ssize_t foo_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos)
{
	
}

static ssize_t foo_write(struct file *file, const char __user *user_buf, size_t user_len, loff_t *ppos)
{
	
}

static const struct file_operations foo_fops = {
	.owner = THIS_MODULE,
	.read = foo_read,
	.open = foo_open,
	.release = foo_close,
};

EXPORT_SYMBOL(foo_fops);
```
Before implementing anything, let's review what is a **race condition** and why we need to lock the `foo` file operations.
It is a situation that occurs when multiple threads or processes access shared resources concurrently, and the final outcome depends on the timing of their execution. In our case, if multiple users try to read or write to the `foo` file at the same time, it can lead to inconsistent or unexpected results. For example, if one user is writing a value to the `foo` file while another user is reading from it, the reader may get a partially updated value or an incorrect value. To prevent this, we need to use a locking mechanism to ensure that only one thread can access the shared resource at a time. We have `semaphore`, `spinlock`, and in our case we will use `mutex`.

- A `mutex` is a mutual exclusion lock, only one thread can hold the lock at a time. It prevents the simultaneous execution of a block of code by multiple threads that are running in a single or multiple processes.

- A `mutex` is used as a synchronization primitive in situations where a resource has to be shared by multiple threads simultaneously.

- A `mutex` has ownership, that means the thread that locks the mutex is the only one that can unlock it. If another thread tries to unlock the mutex, it will result in undefined behavior.

In an operating system, a lot of resources are shared between multiple threads, so it can be really complex to handle the access to these resources: **it's multitasking, it is really useful but it can be really complex to handle**.

Here's the `mutex` structure we will use (without the debugging field):
```c
struct mutex {
	atomic_t            count;
	spinlock_t          wait_lock;
	struct list_head    wait_list;
};
```

Let's retake ou `foo` file and begin by implementing our `mutex`:

`foo.c`
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include "assignment07.h"

static char buf[PAGE_SIZE];
static size_t len;
struct mutex foo_mutex;

static int foo_open(struct inode *inode, struct file *file)
{
	if (mutex_lock_interruptible(&foo_mutex)) {
		pr_err("foo_file [%d, %d] - `foo` open function called but mutex lock failed.\n", iminor(inode), imajor(inode));
		return -EINTR;
	}

	pr_info("foo_file [%d, %d] - `foo` open called.\n", iminor(inode), imajor(inode));

	if (file->f_mode & FMODE_WRITE) {
		pr_info("foo_file [%d, %d] - `foo` open function called with write permissions.\n", iminor(inode), imajor(inode));
	}

	if (file->f_mode & FMODE_READ) {
		pr_info("foo_file [%d, %d] - `foo` open function called with read permissions.\n", iminor(inode), imajor(inode));
	}

	return 0;
}

static int foo_close(struct inode *inode, struct file *file)
{
	mutex_unlock(&foo_mutex);
	pr_info("foo_file [%d, %d] - `foo` close called.\n", iminor(inode), imajor(inode));
	return 0;
}

static ssize_t foo_read(struct file *file, char __user *user_buf, size_t user_len, loff_t *ppos)
{
	int ret = simple_read_from_buffer(user_buf, user_len, ppos, buf, len);

	if (!ret) {
		pr_info("foo_file debugfs - `foo` read function called but all the data has been read.\n");
	} else if (ret < 0) {
		pr_err("foo_file debugfs - `foo` read function failed.\n");
	} else {
		pr_info("foo_file debugfs - `foo` read function called, %d bytes read.\n", ret);
	}

	return ret;
}

static ssize_t foo_write(struct file *file, const char __user *user_buf, size_t user_len, loff_t *ppos)
{
	if (user_len + *ppos > PAGE_SIZE) {
		pr_err("foo_file debugfs - `foo` write function called with a size greater than `PAGE_SIZE' (4096 bytes).\n");
		return -EINVAL;
	}

	int ret = simple_write_to_buffer(buf, PAGE_SIZE, ppos, user_buf, user_len);

	len = *ppos;
	pr_info("foo_file debugfs - `foo` write function called, %d bytes written.\n", ret);
	return ret;
}

static const struct file_operations foo_fops = {
	.owner = THIS_MODULE,
	.read = foo_read,
	.open = foo_open,
	.release = foo_close,
};

EXPORT_SYMBOL(foo_fops);
```
It can look a bit complicated, but it's not really, let's explain it:
- `static char buf[PAGE_SIZE];`: declares a static character array named `buf` with a size of `PAGE_SIZE` (4096 bytes). This buffer will be used to store the data written to the `foo` file. `PAGE_SIZE` is a constant defined in the Linux kernel that represents the size of a memory page, which is typically 4096 bytes on most architectures.
- `static size_t len;`: declares a static variable named `len` of type `size_t`, which will be used to keep track of the length of the data currently stored in the `buf` buffer. It is initialized to `0` by default, indicating that the buffer is initially empty.
- `struct mutex foo_mutex;`: declares a `mutex` structure named `foo_mutex`, simply the mutex that will be used to synchronize access to the `foo` file.
- `if (mutex_lock_interruptible(&foo_mutex))`: attempts to acquire the `foo_mutex` lock. If the lock is already held by another thread, the current thread will be put to sleep until the lock becomes available. If the thread is interrupted while waiting for the lock, the function returns a non-zero value, and an error message is printed, returning `-EINTR` to indicate that the operation was interrupted.
```c
int __sched mutex_lock_interruptible(struct mutex *lock)
```

- `mutex_unlock(&foo_mutex);`: releases the `foo_mutex` lock, allowing other threads to acquire the lock and access the `foo` file. It is called in the `foo_close` function to ensure that the lock is released when the file is closed.
```c
void __sched mutex_unlock(struct mutex *lock)
```

- `int ret = simple_read_from_buffer(user_buf, user_len, ppos, buf, len);`: reads data from the `buf` buffer and copies it to the user-space buffer (`user_buf`). The `simple_read_from_buffer()` function handles the reading operation, taking care of the user-space buffer size and the current file position (`ppos`). It returns the number of bytes read or an error code if the operation fails. The result is stored in the `ret` variable (as we have seen just before with the `jiffies` file).
```c
ssize_t simple_read_from_buffer(void __user *to, size_t count, loff_t *ppos, const void *from, size_t available)
```

- `int ret = simple_write_to_buffer(buf, PAGE_SIZE, ppos, user_buf, user_len);`: writes data from the user-space buffer (`user_buf`) to the `buf` buffer. The `simple_write_to_buffer()` function handles the writing operation, taking care of the user-space buffer size and the current file position (`ppos`). It returns the number of bytes written or an error code if the operation fails. The result is stored in the `ret` variable.
```c
ssize_t simple_write_to_buffer(void *to, size_t available, loff_t *ppos, const void __user *from, size_t count)
```

And last, previously we have added `extern struct mutex foo_mutex;` in the `assignment07.h` file for the `foo_mutex` variable, so we can use it in the `main.c` file to initialize it before creating the `foo` file, we will do that next.

---

<u>To sum up</u>:
- Declaration of `buf`, `len`, and `foo_mutex` to store data, track its length, and synchronize access to the `foo` file.
- Implementation of `foo_open` and `foo_close` functions to handle file opening and closing, including acquiring and releasing the mutex lock.
- Implementation of `foo_read` and `foo_write` functions to handle reading from and writing to the `foo` file, using `simple_read_from_buffer()` and `simple_write_to_buffer()` for data transfer between user space and kernel space.
- The `foo_fops` structure defines the file operations for the `foo` file, associating the implemented functions with the corresponding file operations.

### Final

Let's retake our `main.c` file.

`main.c`:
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
	if (debugfs_data) {
		pr_info("DebugFS module - removing directory and files.\n");
		debugfs_remove_recursive(debugfs_data.dir);
		kfree(debugfs_data);
	}
	pr_info("DebugFS module exited.\n");
}

module_init(debugfs_init);
module_exit(debugfs_exit);
```
*What we need to add now?*
- File creation for `id`, `jiffies`, and `foo` files in the `debugfs_init` function, similar to how we created the directory.
- Initialization of the `foo_mutex` before creating the `foo` file to ensure proper synchronization.
- For each file, accord the right permissions: `id` (0666), `jiffies` (0444), and `foo` (0644).
  - `id` (0666): `0` for special permissions, `6` for owner (read and write), `6` for group (read and write), and `6` for others (read and write) --> allows read and write access for everyone.
  - `jiffies` (0444): `0` for special permissions, `4` for owner (read-only), `4` for group (read-only), and `4` for others (read-only) --> allows read-only access for everyone.
  - `foo` (0600): `0` for special permissions, `6` for owner (read and write), `4` for group (read-only), and `4` for others (read-only) --> allows read and write access for the owner (root) and read-only access for others.
- Create a new function when something fails to clean up and not repete.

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

static int error(char *msg)
{
	pr_err("%s\n", msg);
	debugfs_remove_recursive(debugfs_data.dir);
	return -ENOMEM;
}

static int __init debugfs_init(void)
{
	mutex_init(&foo_mutex);

	debugfs_data = kmalloc(sizeof(struct data), GFP_KERNEL);
	if (!debugfs_data)
		return error("Failed to allocate memory for `debugfs_data`.");

	debugfs_data.dir = debugfs_create_dir("fortytwo", NULL);
	if (!debugfs_data.dir) {
		kfree(debugfs_data);
		return error("Failed to create debugfs directory.");
	}

	data->id_file = debugfs_create_file("id", 0666, debugfs_data.dir, NULL, &id_fops);
	if (!debugfs_data.id_file) {
		kfree(debugfs_data);
		return error("Failed to create debugfs id file.");
	}

	data->jiffies_file = debugfs_create_file("jiffies", 0444, debugfs_data.dir, NULL, &jiffies_fops);
	if (!debugfs_data.jiffies_file) {
		kfree(debugfs_data);
		return error("Failed to create debugfs jiffies file.");
	}

	data->foo_file = debugfs_create_file("foo", 0644, debugfs_data.dir, NULL, &foo_fops);
	if (!debugfs_data.foo_file) {
		kfree(debugfs_data);
		return error("Failed to create debugfs foo file.");
	}

	return 0;
}

static void __exit debugfs_exit(void)
{
	if (debugfs_data) {
		pr_info("DebugFS module - removing directory and files.\n");
		debugfs_remove_recursive(debugfs_data.dir);
		kfree(debugfs_data);
	}
	pr_info("DebugFS module exited.\n");
}

module_init(debugfs_init);
module_exit(debugfs_exit);
```

### Makefile

Time to compile our module. But this time we don't have 1 only file, we have 5 files:
- `main.c`
- `id.c`
- `jiffies.c`
- `foo.c`
- `assignment07.h`

`Makefile`:
```makefile
obj-m := assignment07.o
assignment07-objs := main.o id.o jiffies.o foo.o
PWD := $(shell pwd)
KDIR := /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules
clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

## Testing

We have everything now, we can compile and load our module, and test it.

```bash
make
sudo insmod assignment07.ko
sudo lsmod
```
> We can check the kernel log too.

Do we have our directory `fortytwo` in the `/sys/kernel/debug` directory?
```bash
$ sudo ls /sys/kernel/debug
… … … … fortytwo … … …
$ 
```

Is it empty?
```bash
$ sudo ls /sys/kernel/debug/fortytwo
foo  id  jiffies
$ 
```

>Launch this command for avoid typing sudo everytime and permissions errors:
```bash
sudo chmod o+rx /sys/kernel/debug
```

Okay time to test each file, let's start with the `id` file.
It's goal is:
- be writable by any users
- be readable by any users
- return the string "mayoub" when readed
- return error when written with a string different than "mayoub"
```bash
$ cat /sys/kernel/debug/fortytwo/id
mayoub$ echo "Garp" > /sys/kernel/debug/fortytwo/id
echo: write error: Invalid argument
$ echo -n "mayoub" > /sys/kernel/debug/fortytwo/id
$ sudo -i
-bash-5.3# cat /sys/kernel/debug/fortytwo/id
mayoub-bash-5.3# echo "Garp" > /sys/kernel/debug/fortytwo/id
echo: write error: Invalid argument
-bash-5.3# echo -n "mayoub" > /sys/kernel/debug/fortytwo/id
-bash-5.3# 
```

Next, the `jiffies` file. Its goal is:
- be readable by any users
- return the current value of the `jiffies` timer when readed
- be not writable by any users
```bash
$ cat /sys/kernel/debug/fortytwo/jiffies
4296125821$ echo "GTA VI" > /sys/kernel/debug/fortytwo/jiffies
-bash: permission denied: /sys/kernel/debug/fortytwo/jiffies
$ sudo -i
-bash-5.3# echo "TEKKEN 8" > /sys/kernel/debug/fortytwo/jiffies
-bash: echo: write error: Invalid argument
-bash-5.3# cat /sys/kernel/debug/fortytwo/jiffies
4296380405-bash-5.3# 
```

Next, the `foo` file. Its goal is:
- be writable root-only and up to one page (4096 bytes or 4 kilobytes)
- be readable by any users
- return the last value written to it when readed
```bash
$ echo "test" > /sys/kernel/debug/fortytwo/foo
-bash: permission denied: /sys/kernel/debug/fortytwo/foo
$ sudo -i
-bash-5.3# echo "test" > /sys/kernel/debug/fortytwo/foo
-bash-5.3# cat /sys/kernel/debug/fortytwo/foo
test
-bash-5.3# echo $(python3 -c "print('a' * 4096)") > /sys/kernel/debug/fortytwo/foo
-bash: echo: write error: Invalid argument
-bash-5.3# echo $(python3 -c "print('a' * 4095)") > /sys/kernel/debug/fortytwo/foo
-bash-5.3# cat /sys/kernel/debug/fortytwo/foo
a…a # (4095 times)
-bash-5.3# ^D
$ cat /sys/kernel/debug/fortytwo/foo
a…a # (4095 times)
$ 
```

Obviously, we can check everytime the kernel log to see our calls and errors when we interact wit the file, we add a `pr_info()` and `pr_err()` in each function to log the calls and errors. You can see my logs of all the commands I type in this file: [`kernel.log`](https://github.com/Nimpoo/little-penguin-1/blob/main/assignment07/kernel.log).

> I created a [`test.sh`](https://github.com/Nimpoo/little-penguin-1/blob/main/assignment07/test.sh) script to test the module and its files, you can find it in the `assignment07` directory.

So we're done with this long assignment, we have created a kernel module that creates 3 virtual files in the `debugfs` file system, and we have tested them successfully!

# Assignment 07 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [Docs Kernel - debugfs](https://www.kernel.org/doc/html/latest/filesystems/debugfs.html)
- [github/linyaa-kiwi/debugfs-tutorial](https://github.com/linyaa-kiwi/debugfs-tutorial)
- [github/jbettini/Little-Penguin-1 - Wiki - Assignment 07: DebugFS](https://github.com/jbettini/Little-Penguin-1/wiki/Assignment-07:-DebugFS)
- [Litux - The Dentry Object](https://litux.nl/mirror/kerneldevelopment/0672327201/ch12lev1sec7.html)
- [Docs Kernel - Building External Modules](https://docs.kernel.org/kbuild/modules.html)
- [Docs Kernel - Memory Allocation Guide](https://www.kernel.org/doc/html/latest/core-api/memory-allocation.html)
- [Oracle Linux Blog - Jiffies](https://blogs.oracle.com/linux/jiffies-the-heartbeat-of-the-linux-operating-system)
- [Litux - Jiffies](https://litux.nl/mirror/kerneldevelopment/0672327201/ch10lev1sec3.html)
- [Docs Kernel - Generic Mutex Subsystem](https://docs.kernel.org/locking/mutex-design.html)
- [EmbeTronicX - Mutex in Linux Kernel - Linux Device Driver Tutorial Part 22](https://embetronicx.com/tutorials/linux/device-drivers/linux-device-driver-tutorial-mutex-in-linux-kernel)
- [Docs Kernel - Generic Error Codes](https://docs.kernel.org/userspace-api/media/gen-errors.html)

Files:
- [`kernel.log`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/kernel.log)
- [`test.sh`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/test.sh)
- [`Makefile`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/Makefile)
- [`assignment07.h`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/assignment07.h)
- [`foo.c`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/foo.c)
- [`id.c`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/id.c)
- [`jiffies.c`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/jiffies.c)
- [`main.c`](https://github.com/Nimpoo/little-penguin-1/blob/909730e57e12415db065cdc597a4ad95ca972646/assignment07/main.c)
> All the files were normed with the `checkpatch.pl` script from the kernel source code. [`linux/scripts/checkpatch.pl`](https://github.com/torvalds/linux/blob/9716c086c8e8b141d35aa61f2e96a2e83de212a7/scripts/checkpatch.pl)

Functions:
- [`debugfs_create_dir()`](https://www.kernel.org/doc/html/latest/filesystems/api-summary.html#c.debugfs_create_dir)
- [`debugfs_create_file()`](https://manpages.debian.org/testing/linux-manual-4.8/debugfs_create_file.9.en.html)
- [`debugfs_create_u32()`](https://www.kernel.org/doc/html/latest/filesystems/api-summary.html#c.debugfs_create_u32)
- [`debugfs_remove_recursive()`](https://manpages.debian.org/experimental/linux-manual-4.12/debugfs_remove_recursive.9.en.html)
- [`kmalloc()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kmalloc)
- [`kfree()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kfree)
- [`get_jiffies_64()`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/kernel/time/jiffies.c#L47)
- [`snprintf()`](https://linux.die.net/man/3/snprintf)
- [`simple_read_from_buffer()`](https://docs.kernel.org/7.1/filesystems/api-summary.html#c.simple_read_from_buffer)
- [`simple_write_to_buffer()`](https://docs.kernel.org/7.1/filesystems/api-summary.html#c.simple_write_to_buffer)
- [`mutex_lock_interruptible()`](https://manpages.debian.org/testing/linux-manual-4.8/mutex_lock_interruptible.9.en.html)

Linux Kernel Source Code:
- [`linux/fs/debugfs/file.c`](https://github.com/torvalds/linux/blob/786262be6048deab760f68c8acc2c85607165894/fs/debugfs/file.c)
- [`linux/kernel/time/jiffies.c`](https://github.com/torvalds/linux/blob/786262be6048deab760f68c8acc2c85607165894/kernel/time/jiffies.c)
- [`linux/fs/libfs.c:simple_read_from_buffer()`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/fs/libfs.c#L1143)
- [`linux/fs/libfs.c:simple_write_to_buffer()`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/fs/libfs.c#L1178)
- [`linux/include/linux/mutex.h`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/include/linux/mutex.h)
- [`linux/kernel/locking/mutex.c:mutex_lock_interruptible()`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/kernel/locking/mutex.c#L1105)
- [`linux/kernel/locking/mutex.c:mutex_unlock()`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/kernel/locking/mutex.c#L576)
- [`linux/include/vdso/page.h:PAGE_SIZE`](https://github.com/torvalds/linux/blob/940de590b839f71d6dc846160534bf202401b8b7/include/vdso/page.h#L15)
