# Kernel Module for `mountpoints` listing

The goal of this assignment is to create a kernel module that lists all the mount points in the system, located at `/proc/mymounts`. It looks simple but it requires a good understanding of the Linux kernel, file systems, and how to interact with the `/proc` filesystem.

Let's proceed step by step, we begin with the theory, them we will see how to implement the kernel module.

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

Let's take a look to the `struct seq_file` structure.






























# Sources

Documentation:
- [The `/proc` Filesystem - Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/filesystems/proc.html)
- [Cylab - Linux kernel threads and processes management : task_struct](https://cylab.be/blog/347/linux-kernel-threads-and-processes-management-task-struct)
- [Linux manual page - namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)

Linux Kernel Source Code:
- `current` macro and `get_current()`: [`linux/arch/x86/include/asm/current.h](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/arch/x86/include/asm/current.h#L20-L28)
- [`linux/include/linux/sched.h:struct task_struct {}`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L835)
- [`linux/include/linux/sched.h` - all the declaration of the `task_struct` structure](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/sched.h#L59-L91)
- [`linux/include/linux/nsproxy.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h)
- `mnt_namespace` structure (the `mnt_ns` pointer inside the `ns_proxy` structure): [`linux/fs/mount.h`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/nsproxy.h#L32-L43)
- `mount` structure: [`linux/fs/mount.h:L46`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/mount.h#L46)
- [`linux/include/linux/proc_fs.h:proc_creat_single()`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/include/linux/proc_fs.h#L108)
- [`linux/fs/proc/generic.c:proc_creat_single_data()`](https://github.com/torvalds/linux/blob/fe2ec83746e501645709761605c2464a44fd2929/fs/proc/generic.c#L670)
- [``]()
