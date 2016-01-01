Douane components can talk a lot more in the `/var/log/douane.log` file when you'd like to debug. This page will explain how to enable debug mode for the Douane components.

### douane-dkms

In order to get the kernel module logging more information, in the `/var/log/kern.log` file this time, you have to edit [the `Makefile` of the repository and uncomment the line 45](https://github.com/Douane/douane-dkms/blob/master/Makefile#L45):

```makefile
...
# Compilation flags with debug
EXTRA_CFLAGS=-g -DDOUANE_VERSION=\"$(MODULE_VERSION)\" -DDEBUG
...
```

Then run `sudo make rebuilddkms` in order to remove the current running kernel module, re-compile it with the new flags and start it.
Doing a `tail -f /var/log/kern.log` should show you some lines like this:

```

```