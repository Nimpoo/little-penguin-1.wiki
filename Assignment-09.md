# Kernel Module for `mountpoints` listing

The goal of this assignment is to create a kernel module that lists all the mount points in the system, located at `/proc/mymounts`. It looks simple but it requires a good understanding of the Linux kernel, file systems, and how to interact with the `/proc` filesystem.

Let's proceed step by step, we begin with the theory, them we will see how to implement the kernel module.

# IMPORTANT WARNING

If you read the [Sources section](https://github.com/Nimpoo/little-penguin-1/blob/main/assignment09/mymounts.c), you will see that there are really more Linux kernel source code files that are used in this assignment, because not everything is well documented. So I try to explain everything by reading the source code, I invite you to read the source code too, there is no other way to understand and do this assignment.

## Theory

### The *Current Process* and the `current` variable

When you wrote a kernel module, a variable called `current` is available to you. This is a macro defined at [`linux/include/asm-generic/current.h`](https://github.com/torvalds/linux/blob/f0100363d8c374bd8e9ea7c9ba02744f0b802ca4/include/asm-generic/current.h#L8-L9), it is assigned to `get_current()`, which returns the current task/process. So, the `current` variable is a pointer to the `task_struct` of the current process. The `task_struct` is a structure that contains all the information about a task/process in the Linux kernel. 

*What is a `task_struct`?*

To keep it simple: in Linux, each process/thread/task is represented by a `task_struct` structure. This structure contains all the information about the process executed in the CPU, such as its state, priority, scheduling information, memory management information, and more. You can find the definition of the `task_struct` structure in [`linux/include/linux/sched.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L835).

*Why do we need this information?*

Because from the `current` pointer, we can access to many information about the **current process** executed in the CPU, and of the information we can access is the `nsproxy` structure (`struct nsproxy`), which contains the namespaces of the current process. And now, we have to understand what is a **namespace** in Linux.

### Namespaces in Linux

A *namespace* wraps a global system resource in an abstraction that makes it appear to the processes within the namespace that they have their own isolated instance of the global resource. So a process can only see the resources that are in its namespace, and cannot access resources that are in other namespaces. For example, a process in a network namespace can only see the network interfaces that are in its namespace, and cannot see the network interfaces that are in other namespaces like PID namespace, mount namespace, etc…

We have 8 different types of namespaces in Linux:
- **Cgroup namespace**: isolates the view of cgroups.
- **IPC namespace**: isolates System V IPC and POSIX message queues.
- **Network namespace**: isolates network resources such as network interfaces, IP addresses, routing tables, and firewall rules.
- **Mount namespace**: isolates the set of filesystem mount points seen by a group of processes.
- **PID namespace**: isolates the process ID number space, allowing processes in different PID namespaces to have the same PID.
- **Time namespace**: isolates the system time and allows processes in different time namespaces to have different views of the system clock.
- **User namespace**: isolates the user and group ID number spaces, allowing processes in different user namespaces to have the same UID and GID.
- **UTS namespace**: isolates the hostname and domain name.

And the namespace that we are interested in is the **mount namespace**, which isolates the set of filesystem mount points seen by a group of processes.
> I recommend you to read the [Linux manual page - namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html) (`man namespace`) to understand better what is a namespace, how its API works, how to use it, etc… We have anything we want to continue, but it's really interesting and useful to understand how Linux works.

So, the `nsproxy` structure contains a pointer to all the namespaces of the current process, and the `mnt_ns` pointer is the one that points to the **mount namespace** structure `mnt_namespace` of the current process.
> The `nsproxy` structure is defined in [`linux/include/linux/nsproxy.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h).

### The `mnt_ns` pointer and the `mnt_namespace` structure

The `mnt_ns` is a `mnt_namespace` structure, defined in [`linux/fs/mount.h:L11-L33`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/mount.h#L11-L33). From this structure, we can access the `root` pointer ([`linuxfs/mount.h:L13`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/mount.h#L13)), which is a `mount` structure AND represents the root mount point of the namespace. To list all mount points, we traverse the mount namespace tree starting from `/`. This traversal gives us access to all mounted filesystems in the current namespace (`/dev`, `/proc`, `/sys`, `/home`, etc…, the same output as `cat /proc/mounts`).
> See [`linux/fs/mount.h:L46`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/mount.h#L46) for the `mount` structure definition.

---

Okay, we have all the theory we need to implement our kernel module. Let's summarize what we have learned:
- The `current` variable is a pointer to the `task_struct` of the current process, directly accessible because it is a macro ([`linux/arch/x86/include/asm/current.h](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/arch/x86/include/asm/current.h#L20-L28)).
- The `task_struct` structure contains all the information about a process, including a pointer to the `nsproxy` structure, which contains pointers to all the namespaces of the current process ([`linux/include/linux/sched.h:struct task_struct {}`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L835)).
- The `nsproxy` structure contains a pointer to the `mnt_namespace` structure, which represents the **mount namespace** of the current process ([`linux/include/linux/nsproxy.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h)).
- A *namespace* is a feature of the Linux kernel that allows processes to have their own isolated view of system resources, such as mount points, network interfaces, and process IDs. The **mount namespace** isolates the set of filesystem mount points seen by a group of processes.
- The `mnt_namespace` structure contains a pointer to the root mount point of the namespace, which allows us to traverse the mount namespace tree and list all mounted filesystems in the current namespace ([`linux/fs/mount.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h#L32-L43)).

*Now, scotch to your chair for the implementation part.*

## Implementation

### The `/proc/mymounts` file

We'll write a kernel module, so first let's write the `init` and `exit` functions:
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("Kernel Module for mountpoints listing. Go see [FILE REPO]");

static int __init mymounts_init(void)
{
	pr_info("mymounts: Initializing module.\n");

	return 0;
}

static void __exit mymounts_exit(void)
{
	pr_info("mymounts: Exiting module.\n");
}

module_init(mymounts_init);
module_exit(mymounts_exit);

```

The step after is to create a file in the `/proc` filesystem, we have to use the `proc_creat_single()` function, which creates a file in the `/proc` filesystem, BUT without associating it with a `struct file_operations` structure. This function is a macro declared in [`linux/include/linux/proc_fs.h:L108`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/proc_fs.h#L108), wich is defined as `proc_creat_single_data()`,another macro defined in [`linux/fs/proc/generic.c:L670`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/proc/generic.c#L670) BUT, with the last argument set to `NULL`. Here's the definition of the `proc_creat_single_data()` macro:
```c
struct proc_dir_entry *proc_create_single_data(
  const char *name,
  umode_t mode,
	struct proc_dir_entry *parent,
	int (*show)(struct seq_file *, void *),
  void *data
)
```
- `struct proc_dir_entry`: This structure represents a file or directory in the `/proc` filesystem. It contains information about the file or directory, such as its name, permissions, and associated operations.
- `const char *name`: This is a string that specifies the name of the file to be created in the `/proc` filesystem. In our case, it will be `"mymounts"`.
- umode_t `mode`: This is a set of file permission bits that specify the access permissions for the file.
- `struct proc_dir_entry *parent`: This is a pointer to the parent directory in which the new file will be created. If this is `NULL`, the file will be created in the root of the `/proc` filesystem.
- `int (*show)(struct seq_file *, void *)`: This is a pointer to a function that will be called when the file is read. This function should take a `struct seq_file *` and a `void *` as arguments and return an `int`. The `seq_file` structure is used for sequential file output, and the `void *` argument can be used to pass additional data to the function. *To be straight to the point*, this is a function we will implement ourselves for retrieving the mount points and writing them to the file when it is read.
- `data`: This is a pointer to additional data that will be passed to the `show` function when the file is read. In our case, we will set this to `NULL` because we will use `proc_create_single()` instead of `proc_create_single_data()`.

Let's take a look to the `struct seq_file` structure:
```c
struct seq_file {
	char *buf;
	size_t size;
	size_t from;
	size_t count;
	size_t pad_until;
	loff_t index;
	loff_t read_pos;
	struct mutex lock;
	const struct seq_operations *op;
	int poll_event;
	const struct file *file;
	void *private;
};
```

*What is a `seq_file`?*
- Simple answer: it represents the current file being read in the `/proc` filesystem. `int (*show)(struct seq_file *, void *)` is a function pointer that points to a function that will be called when the file is read, and the argument `struct seq_file *` will be the current file we will "configure its comportment" when it is read, it will be the file with `const char *name` name in the `proc_create_single_data()` function, so the `mymounts` file in our case.
- Complex answer: the `seq_file` structure is used to create virtual files (like debugfs) that can be read sequentially. It provides a way to output data in a structured manner, allowing for easy reading of large amounts of data without having to load it all into memory at once. The `seq_file` structure contains a buffer for storing the output data, as well as various fields for managing the state of the file and its associated operations. It is used in conjunction with the `seq_operations` structure, which defines the operations that can be performed on the file, such as opening, reading, and closing it. The `seq_file` structure is commonly used in the Linux kernel for creating virtual files in the `/proc` and `/sys` filesystems, as well as for implementing various debugging and monitoring tools.

With that, we have the `seq_printf()` function that will be really useful for us, it is a function that prints formatted output to a `seq_file`. It is similar to the standard `printf()` function, but it is designed to work with the `seq_file` structure. The `seq_printf()` function takes a `struct seq_file *` as its first argument, followed by a format string and any additional arguments needed for formatting. It writes the formatted output to the buffer associated with the `seq_file`, which can then be read by user-space applications when they access the corresponding `/proc` file.
```c
void seq_printf(struct seq_file *m, const char *f, ...)
```

Let's put these concepts into practice. First, use `proc_create_single()` in the `init` function to create `/proc/mymounts`. Store its return value in a `struct proc_dir_entry *` variable. This structure represents the new file in the `/proc` filesystem, much like the `struct dentry *foo_file` used in [Assignment 07](). So we have to create a global variable `struct proc_dir_entry *mymounts_proc_entry` to store the return value of `proc_create_single()`. Then, in the `exit` function, we will use `proc_remove()` to remove the file from the `/proc` filesystem.
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("Kernel Module for mountpoints listing. Go see [FILE REPO]");

static struct proc_dir_entry *mymounts_proc_entry;

static int __init mymounts_init(void)
{
	pr_info("mymounts: Initializing module.\n");

	mymounts_proc_entry = proc_create_single("mymounts", 0666, NULL, mymounts_show);

	return 0;
}

static void __exit mymounts_exit(void)
{
	pr_info("mymounts: Exiting module.\n");
}

module_init(mymounts_init);
module_exit(mymounts_exit);

```

### The `int (*show)(struct seq_file *, void *)` function (or the `show()` function that will be called `mymounts_show()`)

Ok, now let's implement this function `int (*show)(struct seq_file *, void *)` that will be called when the file is read. This function will be responsible for retrieving the mount points and writing them to the `seq_file`. We will use the `current` variable to access the `task_struct` of the current process, then access the `nsproxy` structure to get the `mnt_namespace`, and finally traverse the mount namespace tree to list all mounted filesystems.
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("Kernel Module for mountpoints listing. Go see [FILE REPO]");

static struct proc_dir_entry *mymounts_proc_entry;

static int mymounts_show(struct seq_file *m, void *v)
{
	// Get the mount namespace of the current process
	struct mnt_namespace *mount_ns = current->nsproxy->mnt_ns;

	if (!mount_ns) {
		seq_puts(m, "Erro: No mount namespace found for the current process.\n");
		return 0;
	}

	// Traverse the mount namespace tree and list all mounted filesystems
	traverse_mounts(mount_ns->root, m);

	return 0;
}

static int __init mymounts_init(void)
{
	pr_info("mymounts: Initializing module.\n");

	mymounts_proc_entry = proc_create_single("mymounts", 0666, NULL, mymounts_show);

	return 0;
}

static void __exit mymounts_exit(void)
{
	pr_info("mymounts: Exiting module.\n");
}

module_init(mymounts_init);
module_exit(mymounts_exit);

```

### Traversing the mount namespace tree

Our `traverse_mounts()` function will be a recursive function that takes a `struct mount *` and a `struct seq_file *` as arguments. It will print the mount point information to the `seq_file` and then recursively call itself for each child mount point. For that, we will need:
- `struct mount *mnt`: This is a pointer to the current mount point that we are traversing. It represents a single mounted filesystem in the mount namespace tree, and for going to the next mount point, we will use the `mnt->mnt_mounts` list, which is a linked list of child mount points of the current mount point. We will use the `list_for_each_entry()` macro to iterate over this list and access each child mount point.
- `struct seq_file *m`: For keeping the same `seq_file` structure that we will use to print the mount point information to the `/proc/mymounts` file.
- `struct mount *child`: It represents each child mount point of the current mount point. We will use the `list_for_each_entry()` macro to iterate over the list of child mount points. We can access to `child->mnt_root` to get the root of the child mount point, and `child->mnt_devname` to get the name of the device that is mounted on the child mount point.
- `struct path path`: For storing the path of the current mount point.
- `char *buf`: For storing the string representation of the path of the current mount point. We will use the `d_path()` function to get the path of the current mount point and store it in this buffer. Some memory allocation is needed for this buffer, we will use `kmalloc()` to allocate memory with `PATH_MAX` size (which is equal to 4096 bytes), and `kfree()` to free the memory when we are done with it.

They all will be our variables in the `traverse_mounts()` function. Let's keep a look to the other functions we need:
- `list_for_each_entry()`: This is a macro that iterates over a list of entries in a linked list. It takes three arguments: a pointer to the current entry, a pointer to the head of the list, and the name of the member in the structure that represents the list. In our case, we will use it to iterate over the list of child mount points of the current mount point.
```c
list_for_each_entry_reverse(pos, head, member)
```
- `d_path()`: This function takes a `struct path *`, a buffer, and the size of the buffer as arguments. It returns the path of a `dentry` as a string. In our case, we will use it to get the path of the current mount point and store it in the `buf` variable.
```c
char *d_path(const struct path *path, char *buf, int buflen)
```

---

### Traversal schema for sum-up

Think of the namespace as a tree. The function processes one node, then
recursively processes each child node:

```text
traverse_mounts(current, output)
|
|-- Allocate a PATH_MAX buffer
|     `-- On failure: print an error and stop this branch
|
|-- Build the current mount's path
|     |-- path.mnt    = &current->mnt
|     |-- path.dentry = current->mnt_root
|     `-- name        = d_path(&path, buffer, PATH_MAX)
|
|-- Print name (after checking whether d_path() returned an error)
|
|-- For each child in current->mnt_mounts
|     `-- traverse_mounts(child, output)
|
`-- Free the buffer
```

The variables in this part describe the location of the mount being visited:

- `current` is a pointer to the current `struct mount`.
- `path` is a temporary `struct path` containing the mount and its directory entry. It is passed to `d_path()` so the kernel can build a pathname.
- `path.mnt = &current->mnt` stores the address of the current mount object in the `mnt` field. The `&` operator means “address of”; no new mount is created.
- `path.dentry = current->mnt_root` stores the address of the root directory of the current mount inthe `dentry` field.
- `buffer` is the `PATH_MAX`-sized memory area where `d_path()` writes the pathname, and `name` points to the resulting string.

In short, `path.mnt` identifies which mounted filesystem to use, while
`path.dentry` identifies where it is mounted. Together they let `d_path()`
convert the kernel objects into a printable path, **which is a mount point**.

This is a depth-first traversal: the parent is printed before its children.
The list member used by `list_for_each_entry()` is `mnt_child`:

```c
list_for_each_entry(child, &mnt->mnt_mounts, mnt_child)
	traverse_mounts(child, m);
```

Keep the responsibilities separate:
- `path` identifies the mount and dentry.
- `d_path()` converts them to text.
- `seq_printf()` writes the result.
- The recursive call visits descendants.
- Always call `kfree(buf)` before returning from a successfully allocated invocation.

---

Now, let's try to write the `traverse_mounts()` function:
```c
…
static void traverse_mounts(struct mount *mnt, struct seq_file *m)
{
	struct mount *child;
	struct path path;
	char *buf = kmalloc(PATH_MAX, GFP_KERNEL);

	if (!buf) {
		seq_puts(m, "Error: Unable to allocate memory for path buffer.\n");
		return;
	}

	list_for_each_entry(child, &mnt->mnt_mounts, mnt_child) {
		path.mnt = &child->mnt;
		path.dentry = path.mnt->mnt_root;

		seq_printf(m, "%-15s%s\n", child->mnt_devname, d_path(&path, buf, PATH_MAX));

		kfree(buf);
		traverse_mounts(child, m);
	}
}
…
```
> `child->mnt_devname` is the name of the device that is mounted on the mount point, and `d_path(&path, buf, PATH_MAX)` is the path of the mount point.

Now we have all the pieces:
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/init.h>

#include <linux/module.h>
#include <linux/fs.h>
#include <linux/proc_fs.h>
#include <linux/seq_file.h>
#include <linux/nsproxy.h>
#include <linux/ns_common.h>
#include <../fs/mount.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Marwan AYOUB");
MODULE_DESCRIPTION("Kernel Module for mountpoints listing. Go see [FILE REPO]");

static struct proc_dir_entry *mymounts_proc_entry;

static void traverse_mounts(struct mount *mnt, struct seq_file *m)
{
	struct mount *child;
	struct path path;
	char *buf = kmalloc(PATH_MAX, GFP_KERNEL);

	list_for_each_entry(child, &mnt->mnt_mounts, mnt_child) {
		path.mnt = &child->mnt;
		path.dentry = path.mnt->mnt_root;

		seq_printf(m, "%-15s%s\n", child->mnt_devname, d_path(&path, buf, PATH_MAX));

		kfree(buf);
		traverse_mounts(child, m);
	}
}

static int mymounts_show(struct seq_file *m, void *v)
{
	// Get the mount namespace of the current process
	struct mnt_namespace *mount_ns = current->nsproxy->mnt_ns;

	if (!mount_ns) {
		seq_puts(m, "Erro: No mount namespace found for the current process.\n");
		return 0;
	}

	// Traverse the mount namespace tree and list all mounted filesystems
	traverse_mounts(mount_ns->root, m);

	return 0;
}

static int __init mymounts_init(void)
{
	pr_info("mymounts: Initializing module.\n");

	mymounts_proc_entry = proc_create_single("mymounts", 0666, NULL, mymounts_show);

	return 0;
}

static void __exit mymounts_exit(void)
{
	pr_info("mymounts: Exiting module.\n");
}

module_init(mymounts_init);
module_exit(mymounts_exit);

```
> The file was normed with `checkpatch.pl`.

## Test time

```bash
$ make
$ sudo insmod mymounts.ko
$ cat /proc/mymounts
/dev/root      /
devtmpfs       /dev
tmpfs          /dev/shm
devpts         /dev/pts
hugetlbfs      /dev/hugepages
mqueue         /dev/mqueue
proc           /proc
systemd-1      /proc/sys/fs/binfmt_misc
sysfs          /sys
cgroup2        /sys/fs/cgroup
efivarfs       /sys/firmware/efi/efivars
tracefs        /sys/kernel/tracing
debugfs        /sys/kernel/debug
tmpfs          /run
tmpfs          /run/credentials/systemd-journald.service
tmpfs          /run/credentials/systemd-resolved.service
tmpfs          /run/credentials/systemd-networkd.service
tmpfs          /run/credentials/getty@tty1.service
tmpfs          /tmp
/dev/sda2      /boot
/dev/sda1      /boot/efi
$ 
```

Everything works :partying_face:!

## Important note

I invite you to "play" with all the functions and structures, see if you can display sometijng better with `seq_printf()`, or what we can access from `mnt_namespace` structure, this is a good way to learn and have a better understanding of this assignment.
Personally, it was really difficult for me to understand all the concepts, because not everything is well documented in the Linux kernel, or event no documentation at all so I just had to read the source code and try to understand it. Read the source code and try to understand it, and if you have a chance, some comments can be found in the source code, but not everything is commented, so you have to read the source code and try to understand it. This is a good way to learn and have a better understanding of the Linux kernel.

# Assignment 09 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [The `/proc` Filesystem - Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/filesystems/proc.html)
- [Cylab - Linux kernel threads and processes management : task_struct](https://cylab.be/blog/347/linux-kernel-threads-and-processes-management-task-struct)
- [Linux manual page - namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [The `seq_file` Interface | #Formatted output - Linux Kernel Documentation](https://docs.kernel.org/filesystems/seq_file.html#formatted-output)
> See all the page [The `seq_file` Interface - Linux Kernel Documentation](https://docs.kernel.org/filesystems/seq_file.html) for more information about the `seq_file` interface.
- [Kernel API - `list_for_each_entry()](https://www.kernel.org/doc/html/v4.15/core-api/kernel-api.html?highlight=list_for_each_entry#c.list_for_each_entry)
- [Linux manual page - d_path(3stap)](https://www.man7.org/linux/man-pages/man3/function::d_path.3stap.html)
- [github/jbettini/Little-Penguin-1 - Wiki - Assignment 09: Listing Mount Points via Kernel Module](https://github.com/jbettini/little-penguin-1/wiki/Assignment-09-%E2%80%90-Listing-Mount-Points-via-Kernel-Module)

Linux Kernel Source Code:
- `current` macro and `get_current()`: [`linux/arch/x86/include/asm/current.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/arch/x86/include/asm/current.h#L20-L28)
- [`linux/include/linux/sched.h:struct task_struct {}`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L835)
- [`linux/include/linux/sched.h:struct task_struct {}` - all the declaration of the `task_struct` structure](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L59-L91)
- [`linux/include/linux/nsproxy.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h)
- `mnt_namespace` structure (the `mnt_ns` pointer inside the `ns_proxy` structure): [`linux/fs/mount.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h#L32-L43)
- [`linux/fs/mount.h:struct mount {}`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/mount.h#L46)
- [`linux/include/linux/path.h:struct path {}`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/include/linux/path.h#L8-L11)
- [`linux/tools/lib/api/fs/fs.h:PATH_MAX`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/tools/lib/api/fs/fs.h#L13)
- [`linux/include/linux/proc_fs.h:proc_creat_single()`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/proc_fs.h#L108)
- [`linux/fs/proc/generic.c:proc_creat_single_data()`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/proc/generic.c#L670)
- [`linux/include/linux/seq_file.h:struct seq_file {}`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/include/linux/seq_file.h#L16-L29)
- [`linux/include/linux/seq_file.h:seq_printf()`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/fs/seq_file.c#L402-L410)
- [`linux/include/linux/seq_file.h:seq_puts()`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/include/linux/seq_file.h#L122-L130)
- [`linux/include/linux/list.h:list_for_each_entry()`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/include/linux/list.h#L828-L837)
- [`linux/fs/d_path.c:d_path()`](https://github.com/torvalds/linux/blob/62f4c998b297cf233997a2b4cd6fc2d2df0319c9/fs/d_path.c#L249-L297)

Files:
- [`Makefile`](https://github.com/Nimpoo/little-penguin-1/blob/main/assignment09/Makefile)
- [`mymounts.c`](https://github.com/Nimpoo/little-penguin-1/blob/main/assignment09/mymounts.c)
