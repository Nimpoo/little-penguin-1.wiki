# Linux Kernel Coding Style (again…) + debugging

Like the [Assignment 03](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-03), we have a broken and unformatted Linux kernel module code. The goal of this assignment is to fix the code formatting and make it compile and run correctly, with the help of the [`checkpatch.pl`](https://github.com/torvalds/linux/blob/9716c086c8e8b141d35aa61f2e96a2e83de212a7/scripts/checkpatch.pl) script.
> Here's the broken code: [`assignment08.c`](https://github.com/Nimpoo/little-penguin-1/blob/6c299901dcd38771a53bce844dfd3248632927eb/assignment08/assignment08.c)

What we can do first before running the `checkpatch.pl` script is to just make the code more readable by fixing the indentation and spacing:

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/slab.h>

// Dont have a license, LOL
MODULE_LICENSE("LICENSE");
MODULE_AUTHOR("Louis Solofrizzo <louis@ne02ptzero.me>");
MODULE_DESCRIPTION("Useless module");

static ssize_t myfd_read(struct file *fp, char __user *user, size_t size, loff_t *offs);
static ssize_t myfd_write(struct file *fp, const char __user *user, size_t size, loff_t *offs);

static struct file_operations myfd_fops = {
	.owner = THIS_MODULE,
	.read = &myfd_read,
	.write = &myfd_write
};

static struct miscdevice myfd_device = {
	.minor = MISC_DYNAMIC_MINOR,
	.name = "reverse",
	.fops = &myfd_fops
};

char str[PAGE_SIZE];
char *tmp;

static int __init myfd_init(void)
{
	int retval;

	retval = misc_register(&(*(&(myfd_device))));
	return 1;
}

static void __exit myfd_cleanup(void)
{
}

ssize_t myfd_read(struct file *fp, char __user *user, size_t size, loff_t *offs)
{
	size_t t, i;
	char *tmp2;

	/***************
	* Malloc like a boss
	***************/
	tmp2 = kmalloc(sizeof(char) * PAGE_SIZE * 2, GFP_KERNEL);
	tmp = tmp2;

	for (t = strlen(str) - 1, i = 0; t >= 0; t--, i++)
		tmp[i] = str[t];

	tmp[i] = 0x0;
	return simple_read_from_buffer(user, size, offs, tmp, i);
}

ssize_t myfd_write(struct file *fp, const char __user *user, size_t size, loff_t *offs)
{
	ssize_t res;

	res = 0;
	res = simple_write_to_buffer(str, size, offs, user, size) + 1;
	// 0x0 = ’\0’
	str[size + 1] = 0x0;
	return res;
}

module_init(myfd_init);
module_exit(myfd_cleanup);

```

Okay it's better, and it should compile.

Now, let's try to understand what the code is doing, let's review each line of the code:

- First, the license is not set correctly, it should be `GPL` or `GPL v2` to avoid warnings when loading the module.
> We will see later about the `MODULE_DESCRIPTION` when we know what the module is doing.
- The line where the `my_fdread` and `my_fdwrite` functions are declared, it means that these functions are defined later in the code, and they are used in the `myfd_fops` structure, but it's completly unecessary to declare them here, we can just define them later in the code, and it will work fine.
- The `myfd_fops` structure is correctly defined, but it takes the reference `&` of the functions. The difference between taking the pointer `*` and the reference `&` is that the pointer holds the address of the variable, while the reference is an alias to the variable. In this case, we can use either one, but it's a good practice to always use the reference `&` when passing a function pointer to a structure. We can notice there is no `release` and `open` functions defined: it means that the module will use the default `open` and `release` functions, which is fine for this assignment. And the strucure should be declared as `const` to avoid accidental modification of the structure.
- The `myfd_device` structure is correctly defined.
- The `str` variable is a global variable that will hold the string that will be reversed, and the `tmp` variable is a global variable that will hold the reversed string. We can notice that the `tmp` variable is not initialized, it will be initialized in the `myfd_read` function. It's completly unecessary to have a global variable for `tmp`, we can just declare it in the `myfd_read` function, and it will work fine. The `str` variable should be initialized after the header includes, it's more readable and cleaner.
- The `myfd_init` function is correctly defined, but it returns `1` instead of `retval`. It should return `retval` to indicate whether the module was loaded successfully or not, and plus, if an error occurs, we don't know what the error is, because we don't print it. We can use the `pr_err` function to print the error message, and we can also use the `pr_info` function to print the success message.
- The `retval = misc_register(&(*(&(myfd_device))));` line is a bit weird: it put in parameter the **reference** of the **pointer** of the **reference** of the `myfd_device` structure.

```text
myfd_device
	│
	└─ &(myfd_device)       address of the structure
		   │
		   └─ *              dereference that address
				│
				└─ &(...)    take the address again

Result: &(*(&(myfd_device))) == &myfd_device
```

So the call is equivalent to the simpler and clearer form:

```c
retval = misc_register(&myfd_device);
```

- The `myfd_cleanup` function is correctly defined, but it doesn't unregister the device. We should call the `misc_deregister` function to unregister the device when the module is unloaded.
- The `myfd_read` function is correctly defined, but many things are uncorrect:
  - declaring two variables `t` and `i` in the same line is not a good practice, we should declare them in separate lines.
	- `char *tmp2;` is unnecessary, we can just use `tmp` directly instead of doing `tmp2 = kmalloc(...)` and then `tmp = tmp2;`. We can just do `tmp = kmalloc(...)`.
	- The `kmalloc` function is used to allocate memory in the kernel, but we should check if the allocation was successful or not. If the allocation fails, we should return an error code, and it should `kfree` in any case to avoid memory leaks. And it's not all about this `kmalloc` allocation, a `PAGE_SIZE * 2` allocation is a bit too much, if the buffer is more than `PAGE_SIZE`, it will be truncated, and the user will not be able to read the whole string. We should use `PAGE_SIZE + 1` to allocate enough memory for the string and the null terminator.
	- The `for` loop is used to reverse the string, BUT how conufing is to define the loop variables `t` and `i` in the same line, and to use `t` as the index for the original string and `i` as the index for the reversed string. It's better to define them in separate lines, and to use more meaningful name for the variable `t`, like `rev_index`, and define it in the same line as its declaration.
	- The decrement of `t` and the increment of `i` in the `for` loop can be confusing, a good old `while` loop is more readable and clearer, like this:
```c
while (rev_index >= 0) {
	tmp[i] = str[rev_index];
	rev_index--;
	i++;
}
```
  - The `tmp[i] = 0x0;` line is used to add the null terminator at the end of the reversed string.
	- After our new loop, we should `kfree(tmp);` to free the allocated memory.
	- We shouldn't directly return the result of the `simple_read_from_buffer` function, we should store it in a variable, check if it's an error or not, and then return it.
	- The `simple_read_from_buffer` function takes the size of the buffer as the second parameter, but we should pass the size of the reversed string instead of `PAGE_SIZE`, so we should pass `i` instead of `PAGE_SIZE`, big error here.
- The `myfd_write` function is correctly defined, but many things are uncorrect:
	- The `res = 0;` line is unnecessary, we can just do `ssize_t res = simple_write_to_buffer(...) + 1;`.
	- The `simple_write_to_buffer` function returns the number of bytes written, but we should check if it's an error or not, and then return it.
	- The `str[size + 1] = 0x0;` line is used to add the null terminator at the end of the string.
--> So, the `myfd_write` function goal here is to write a string to the `str` buffer, and the `myfd_read` function goal is to read the reversed string from the `str` buffer, then send it to the user space with the `simple_read_from_buffer` function. The `myfd_write` function should return the number of bytes written, and the `myfd_read` function should return the number of bytes read.
- The `module_init` and `module_exit` macros are correctly defined, thanks for that.
- And last, the functions are not correctly placed in the file: header includes, global variables, `read` and `write` functions, `fops` and `miscdevice` structures, `init` and `exit` functions, and finally the `module_init` and `module_exit` macros.

We forgot one thing, the compilator should `warning` the `myfd_read` and `myfd_write` functions because "warning: no previous prototype for 'myfd_read'/'myfd_write' [-Wmissing-prototypes]". We removed their declarations at the top of the file, but we should add them back, and add the `static` keyword to avoid the warning.
> The `static` keyword is used to limit the scope of the function to the current file, and it also allows the compiler to optimize the code better.

---

To sum-up, this module is a simple character device that reverses a string written to it, and then returns the reversed string when read. The module uses the `miscdevice` interface to create a character device, and the `simple_read_from_buffer` and `simple_write_to_buffer` functions to handle the read and write operations. The module also uses the `kmalloc` function to allocate memory for the reversed string, and the `kfree` function to free the allocated memory. The module should be loaded with `insmod`, and unloaded with `rmmod`. The device can be accessed through `/dev/reverse`, and can be tested with `echo` and `cat` commands.

Let's re-write the code with all the corrections and improvements we discussed:

```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/slab.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Louis Solofrizzo <louis@ne02ptzero.me>");
MODULE_DESCRIPTION("Reverse string misc device module");

char str[PAGE_SIZE];

static ssize_t myfd_read(struct file *fp, char __user *user, size_t size, loff_t *offs)
{
	size_t rev_index = strlen(str);
	size_t i = 0;
	ssize_t res = 0;
	char *tmp = kmalloc(sizeof(char) * PAGE_SIZE + 1, GFP_KERNEL);

	if (!tmp)
		return -ENOMEM;

	while (rev_index > 0) {
		tmp[i] = str[rev_index];
		rev_index--;
		i++;
	}

	pr_info("reverse read function called, reversed string.\n");

	res = simple_read_from_buffer(user, PAGE_SIZE, offs, tmp, i);
	if (res < 0)
		pr_err("reverse read function failed.\n");
	kfree(tmp);

	return res;
}

static ssize_t myfd_write(struct file *fp, const char __user *user, size_t size, loff_t *offs)
{
	ssize_t res = simple_write_to_buffer(str, size, offs, user, size);

	if (res < 0)
		pr_err("reverse write function failed.\n");
	else
		pr_info("reverse write function called, written string: %s.\n", str);

	return res;
}

static const struct file_operations myfd_fops = {
	.owner = THIS_MODULE,
	.read = &myfd_read,
	.write = &myfd_write
};

static struct miscdevice myfd_device = {
	.minor = MISC_DYNAMIC_MINOR,
	.name = "reverse",
	.fops = &myfd_fops
};

static int __init myfd_init(void)
{
	int retval = misc_register(&myfd_device);

	if (retval) {
		pr_err("reverse: failed to register device.\n");
		return -retval;
	}

	pr_info("reverse: device registered successfully.\n");
	return 0;
}

static void __exit myfd_cleanup(void)
{
	misc_deregister(&myfd_device);
	pr_info("reverse: device unregistered successfully.\n");
}

module_init(myfd_init);
module_exit(myfd_cleanup);

```

We're done! The code is now more readable, and it should compile and run correctly. We fixed the indentation, spacing, and formatting, and we also added error checking and logging to the read and write functions. We also added the `static` keyword to the function declarations to avoid warnings and avoid declaration of the functions at the top of the file.

Time to check the code with the `checkpatch.pl` script:

```bash
$ /sources/linux-next/scripts/checkpatch.pl assignment08_normed.c --no-tree --file --strict
total: 0 errors, 0 warnings, 0 checks, 87 lines checked

assignment08_normed.c has no obvious style problems and is ready for submission.
$ 
```

Ok good, now time to compile and test the module:

```bash
$ make                 
make -C /lib/modules/7.2.0-next-20260828/build M=/home/mayoub/assignment08 modules
make[1]: Entering directory '/sources/linux-next'
make[2]: Entering directory '/home/mayoub/assignment08'
  CC [M]  assignment08_normed.o
  MODPOST Module.symvers
  CC [M]  assignment08_normed.mod.o
  CC [M]  .module-common.o
  LD [M]  assignment08_normed.ko
make[2]: Leaving directory '/home/mayoub/assignment08'
make[1]: Leaving directory '/sources/linux-next'
$ sudo insmod assignment08_normed.ko
$ sudo lsmod
Module                  Size  Used by
assignment08_normed    16384  0
$ dmesg | tail -n 1
[21623.119788] reverse: device registered successfully
$ sudo cat /dev/reverse
$ sudo echo "Hello World!" > /dev/reverse
$ sudo cat /dev/reverse

!dlroW ,olle$ 
```

First, the newline is normal, `echo` adds automatically a newline at the end of the string.
Second, the `H` is missing, so something is wrong.
Let's try to write something else to see I can erase the previous string:

```bash
$ sudo echo "1234" > /dev/reverse
$ sudo cat /dev/reverse

!dlrow ,
432-bash-5.3# 
```

It's definitely weird. Let's review our code…
…
…
…
…
…
Found!!!

Jump into the `myfd_read` function:
```c
…
	while (rev_index > 0) {
		tmp[i] = str[rev_index];
		rev_index--;
		i++;
	}
…
```

We decrement `rev_index` from `strlen(str)` which is the index of the null terminator, so we should/can decrement before assigning the value to `tmp[i]`, like this:

```c
	while (rev_index > 0) {
    rev_index--;
		tmp[i] = str[rev_index];
		i++;
	}
```

Schema (`str = "hello"`):

```text
str:   h    e    l    l    o    \0
index: 0    1    2    3    4     5  <- strlen(str)
                                  ^ null terminator

Read in reverse: 5 ('\0') -> 4 ('o') -> 3 ('l') -> 2 ('l') -> 1 ('e') -> 0 ('h')
tmp:             o    l    l    e    h    \0
```

And we should use `size` instead of `PAGE_SIZE` in the `simple_read_from_buffer` function, because we want to read only the number of bytes written by the user, not the whole buffer.

---

Second, we have seen that if we write to erase the previous string, it doesn't work. The reason is that we don't clear the `str` buffer before writing to it, so if we write a shorter string than the previous one, the previous string will still be there. And we should use `PAGE_SIZE - 1` instead of `PAGE_SIZE` to avoid writing the null terminator at the end of the buffer, because the `simple_write_to_buffer` function will add the null terminator automatically. So we should modify the `myfd_write` function like this:

```c
…
	memset(str, 0, PAGE_SIZE); // Clear the str buffer before writing to it
	res = simple_write_to_buffer(str, PAGE_SIZE - 1, offs, user, size);
…
```

But it's not the last problem, we should also check if the size of the string is greater than `PAGE_SIZE`, including the null terminator, and if it is, we should return an error code, like this:

```c
…
	if (*offs < 0 || *offs > PAGE_SIZE - 1 || size > PAGE_SIZE - 1 - *offs) {
		pr_err("reverse write function failed: string content must fit in PAGE_SIZE - 1 bytes.\n");
		return -EINVAL;
	}
…
```

Let's explain the condition:
- `*offs < 0`: the offset is negative, which is invalid.
- `*offs > PAGE_SIZE - 1`: the offset is greater than the maximum size of the buffer, which is invalid.
- `size > PAGE_SIZE - 1 - *offs`: the size of the string to write is greater than the remaining space in the buffer, which is invalid.
> Reminder: the offset `offs` is the position in the buffer where the write operation will start, and it can be modified by the `simple_write_to_buffer` function. So we should check if the offset is valid before writing to the buffer.

And finally, secure the null terminator at the end of the string, like this:

```c
…
	if (res >= 0)
		str[*offs] = '\0'; // Secure the null terminator at the end of the string
…
```

Let's re-write this file and try to compile and test it again:

[`assignment08_normed.c`](https://github.com/Nimpoo/little-penguin-1/blob/2264d116c4cfd5b1973aa91f1c6e9c335256e116/assignment08/assignment08_normed.c):
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/slab.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Louis Solofrizzo <louis@ne02ptzero.me>");
MODULE_DESCRIPTION("Reverse string misc device module");

char str[PAGE_SIZE];

static ssize_t myfd_read(struct file *fp, char __user *user, size_t size, loff_t *offs)
{
	size_t rev_index = strlen(str);
	size_t i = 0;
	ssize_t res = 0;
	char *tmp = kmalloc(sizeof(char) * PAGE_SIZE + 1, GFP_KERNEL);

	if (!tmp)
		return -ENOMEM;

	while (rev_index > 0) {
		rev_index--;
		tmp[i] = str[rev_index];
		i++;
	}

	pr_info("reverse read function called, reversed string.\n");

	res = simple_read_from_buffer(user, size, offs, tmp, i);
	if (res < 0)
		pr_err("reverse read function failed.\n");
	kfree(tmp);

	return res;
}

static ssize_t myfd_write(struct file *fp, const char __user *user, size_t size, loff_t *offs)
{
	if (*offs < 0 || *offs > PAGE_SIZE - 1 || size > PAGE_SIZE - 1 - *offs) {
		pr_err("reverse write function failed: string content must fit in PAGE_SIZE - 1 bytes.\n");
		return -EINVAL;
	}

	memset(str, 0, PAGE_SIZE);

	ssize_t res = simple_write_to_buffer(str, PAGE_SIZE - 1, offs, user, size);

	if (res >= 0)
		str[*offs] = '\0';

	if (res < 0)
		pr_err("reverse write function failed.\n");
	else
		pr_info("reverse write function called, written string: %s.\n", str);

	return res;
}

static const struct file_operations myfd_fops = {
	.owner = THIS_MODULE,
	.read = &myfd_read,
	.write = &myfd_write
};

static struct miscdevice myfd_device = {
	.minor = MISC_DYNAMIC_MINOR,
	.name = "reverse",
	.fops = &myfd_fops
};

static int __init myfd_init(void)
{
	int retval = misc_register(&myfd_device);

	if (retval) {
		pr_err("reverse: failed to register device.\n");
		return -retval;
	}

	pr_info("reverse: device registered successfully.\n");
	return 0;
}

static void __exit myfd_cleanup(void)
{
	misc_deregister(&myfd_device);
	pr_info("reverse: device unregistered successfully.\n");
}

module_init(myfd_init);
module_exit(myfd_cleanup);

```

Let's compile and test it again:

```bash
sudo rmmod assignment08_normed
make clean
make
sudo insmod assignment08_normed.ko
sudo -i
```

```bash
-bash-5.3# echo "Hello World!" > /dev/reverse
-bash-5.3# cat /dev/reverse

!dlroW olleH-bash-5.3# echo -n "Hello World!" > /dev/reverse
-bash-5.3# cat /dev/reverse
!dlroW olleH-bash-5.3# cat /dev/reverse

praG-bash-5.3# echo $(python3 -c "print('a' * 4096)") > /dev/reverse
-bash: echo: write error: Invalid argument # Intended! `echo` needs to write a `\n` at the end + we add the `\0`, resulting in a total of a * 4096 + 1 + 1 = 4098 bytes, which is greater than `PAGE_SIZE` (4096 bytes)
-bash-5.3# echo $(python3 -c "print('a' * 4095)") > /dev/reverse
-bash: echo: write error: Invalid argument # Same, intended! `echo` needs to write a `\n` at the end + we add the `\0`, resulting in a total of a * 4095 + 1 + 1 = 4097 bytes, which is greater than `PAGE_SIZE` (4096 bytes)
-bash-5.3# echo -n $(python3 -c "print('a' * 4096)") > /dev/reverse
-bash: echo: write error: Invalid argument # Same again, `echo` don't add a `\n` at the end, but we add the `\0`, resulting in a total of a * 4096 + 1 = 4097 bytes, which is greater than `PAGE_SIZE` (4096 bytes)
-bash-5.3# echo -n $(python3 -c "print('a' * 4095)") > /dev/reverse
-bash-5.3# cat /dev/reverse
…
(4095 `a` characters)
…
-bash-5.3# 
```

Everything is working as expected, the module is now complete and functional.

# Assignment 08 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

Documentation:
- [github/Nimpoo/little-penguin-1 - Wiki - Assignment 05: Misc Character Device Driver](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-05)

Functions:
- [`kmalloc()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kmalloc)
- [`kfree()`](https://www.kernel.org/doc/html/latest/core-api/mm-api.html#c.kfree)
- [`simple_read_from_buffer()`](https://docs.kernel.org/7.1/filesystems/api-summary.html#c.simple_read_from_buffer)
- [`simple_write_to_buffer()`](https://docs.kernel.org/7.1/filesystems/api-summary.html#c.simple_write_to_buffer)

Files:
- [`assignment08.c`](https://github.com/Nimpoo/little-penguin-1/blob/2264d116c4cfd5b1973aa91f1c6e9c335256e116/assignment08/assignment08.c)
- [`assignment08_normed.c`](https://github.com/Nimpoo/little-penguin-1/blob/2264d116c4cfd5b1973aa91f1c6e9c335256e116/assignment08/assignment08_normed.c)
