# Linux Kernel Coding Style

Linus TORVALDS has defined a coding style for the Linux Kernel for maintaining the Linux Kernel source code clean and consistent. **This coding style must be also followed for the Linux kernel modules source code**.

A script is also available in the Linux Kernel source tree for checking the coding style of a source file called `checkpatch.pl`, located in the `/linux/scripts/` directory.

## Normalisation of a Linux kernel module source code

Here's an example of a Linux kernel module source code without the correct coding style:
```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/delay.h>
#include <linux/slab.h>
MODULE_LICENSE("GPL");
int do_work(int *my_int, int retval) {
int x;
int y = *my_int;
int z;
for (x = 0; x < my_int; ++x)
{
udelay(10);
}
if (y < 10)
/* That was a long sleep, tell userspace about it */
pr_info("We slept a long time!");
z = x * y;
return z;
return 1;
}
int my_init(void)
{
int x = 10;
x = do_work(&x, x);
return x;
}
void my_exit(void)
{
}
module_init(my_init);
module_exit(my_exit)
```

Let's run the `checkpatch.pl` script on this source file:
```bash
$ /usr/src/linux-7.0/scripts/checkpatch.pl assignment03.c
WARNING: Commit log lines starting with '#' are dropped by git as comments
#2: 
#include <linux/kernel.h>

WARNING: Commit log lines starting with '#' are dropped by git as comments
#3: 
#include <linux/delay.h>

WARNING: Commit log lines starting with '#' are dropped by git as comments
#4: 
#include <linux/slab.h>

ERROR: Does not appear to be a unified-diff format patch

total: 1 errors, 3 warnings, 0 lines checked

NOTE: For some of the reported defects, checkpatch may be able to
      mechanically convert to the typical style using --fix or --fix-inplace.

assignment03.c has style problems, please review.

NOTE: If any of the errors are false positives, please report
      them to the maintainer, see CHECKPATCH in MAINTAINERS.
$ 
```

> The flags `--strict` enable more subjective checks, and `--no-tree` disable the check for the presence of a git tree.

And here's the same source file with the correct coding style:
```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/delay.h>
#include <linux/slab.h>

MODULE_LICENSE("GPL");

int do_work(int *my_int, int retval)
{
        int x;
        int y = *my_int;
        int z;

        for (x = 0; x < my_int; ++x)
                usleep_range(10, 20);
        if (y < 10)
        /* That was a long sleep, tell userspace about it */
                pr_info("We slept a long time!");
        z = x * y;
        return z;
        return 1;
}

int my_init(void)
{
        int x = 10;

        x = do_work(&x, x);
        return x;
}

void my_exit(void)
{
}

module_init(my_init);
module_exit(my_exit);
```

A last problem need to correct is the logic of this module.

```c
// SPDX-License-Identifier: GPL-2.0 OR MIT

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/delay.h>
#include <linux/slab.h>

MODULE_LICENSE("GPL");

int do_work(int *my_int, int my_int_shallow)
{
        int my_int_copy = *my_int;
        int ret;
        int i;

        for (i = 0; i < my_int_shallow; ++i)
                usleep_range(10, 20);
        if (my_int_copy < 10)
                pr_info("We slept a long time!\n");
        ret = i * my_int_copy;
        return ret;
}

int my_init(void)
{
        int x = 10;
        int result;

        result = do_work(&x, x);
        pr_info("do_work() returned %d\n", result);
        return 0;
}

void my_exit(void)
{
        pr_info("Goodbye, world!\n");
}

module_init(my_init);
module_exit(my_exit);
```

Ah its better now.

# Assignment 03 - Done ✅

![Armstrong and Raiden handshake](assets/mg_rising.gif)

# Sources

- [Linux Kernel Coding Style](https://www.kernel.org/doc/html/v4.10/process/coding-style.html)
- [`checkpatch.pl` script](https://github.com/torvalds/linux/blob/fd179f8a05be3ccae366b9b96e176b51fbe54aab/scripts/checkpatch.pl)
- [`usleep_range()`](https://manpages.debian.org/testing/linux-manual-4.8/usleep_range.9.en.html)
