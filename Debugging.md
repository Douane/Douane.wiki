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
Jan  1 12:32:03 debian kernel: [ 2679.822497] douane:1055:netfiler_packet_hook: NF_ACCEPT (No daemon).
Jan  1 12:32:13 debian kernel: [ 2689.838386] douane:658:task_has_open_file: fd_null_max: 0 | MAX_FD_NULL: 9
Jan  1 12:32:13 debian kernel: [ 2689.838390] douane:754:print_tcp_packet: TCP | [seq:3031605401|ack_seq:82200042]	FLAGS=-A---- | TGID 0:	10.0.2.15:51836 --> 52.27.123.81:443 (/usr/lib/iceweasel/iceweasel|swapper/0) {W:65320|0} NF_ACCEPT.
Jan  1 12:32:13 debian kernel: [ 2689.838391] douane:1055:netfiler_packet_hook: NF_ACCEPT (No daemon).
```

### douane-daemon & douane-dialog

The douane-daemon and douane-dialog processes have a `-D` flag to enable the debug logs.

#### douane-daemon

This flag can be passed manually, executing the following in a terminal:

```
/opt/douane/douaned -D
```

or in [the `/etc/init.d/douane` file setting the `DOUANEOPTIONS`](https://github.com/Douane/douane-daemon/blob/master/init.d/douane#L19) as the following:

```
...
DOUANEOPTIONS="-D"
...
```

#### douane-dialog

This flag can be passed manually, executing the following in a terminal:

```
/opt/douane/bin/douane-dialog -D
```