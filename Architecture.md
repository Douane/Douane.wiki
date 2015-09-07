Douane is composed of multiple parts which are going to be describe in the next paragraphs.

## Linux kernel module

The first peace is the kernel module. Its role is to detect new work activities, lookup for the owner of the packets, block or allow it based on a set of rules.

In order to detect the packets, the kernel module uses [Netfilter](http://www.netfilter.org/). This library provides a bunch of hooks which allow a kernel module to be executed for each packets at different level of the Linux kernel.

The daemon has a copy of the rules (to define if an application is allowed or not to emit network traffic) in order to reply as fast as possible. You will find a set of methods in order to manage them, at the begin on the C file. (Methods `print_rules`, `append_rule`, `clear_rules`, ...)

When an activity is detected, where there's no rule in the linked list, the Linux kernel module blocks the activity (using the `NF_QUEUE` status). All activities are pushed to the daemon process using a network_activity struct described here: https://github.com/Douane/douane-dkms/blob/master/network_activity_message.h.

The sources of the kernel module are available at https://github.com/Douane/douane-dkms.

## The daemon

The daemon is the process which communicates with the kernel module, using a Netlink socket (Within the [NetlinkListener](https://github.com/Douane/douane-daemon/blob/master/netlink_listener.cpp) class). The kernel module will push messages to the daemon for each packets, and the daemon will push the rules to the kernel module.

Also in order to keep the Linux kernel module fast, when a new message arrive from the kernel module, a new thread is created with the message (Executed class is [NetlinkMessageHandler](https://github.com/Douane/douane-daemon/blob/master/netlink_message_handler.cpp)), and then a reply is sent immediately to the kernel module, so that it can immediately block or allow the network activity.

Then a D-Bus server (described in the git sub module https://github.com/Douane/douane-dbus) exposes some methods which will allow a process, like the [douane-dialog](https://github.com/Douane/douane-dialog), to show the detected applications to the user and inform the daemon if the user has allowed or denied its activities.

The daemon is started when the machine is booting up, and it will store the detected activities from the kernel module until the X server is available. The douane-dialog (or any other client to the D-Bus server) starts and will receive all the pending activities.

Finally the daemon is responsible to persist the rules on the disk. They are saved as JSON, in a file restricted to the root user.

Here is an example of rules file (`/opt/douane/rules`):

```JSON
{
    "00e7832b1075ea72990227f446b85db204aec302deda54ae4f460148ab88f2fa":
    {
        "path": "\/usr\/lib\/gvfs\/gvfsd-smb",
        "allowed": "true"
    },
}
```
The key is the SHA256 sum of the executable, which allows to ensure that the file at located `/usr/lib/gvfs/gvfsd-smb` is the correct one, and also to treat it as a new application if it is updated.
The `path` attribute is the path to the executable, used to retrieve the information about the process to be shown on the dialog window.
And finally the **allowed** attribute to define if the process has been allowed or rejected by the user.

The sources of the daemon are available at https://github.com/Douane/douane-daemon.

## Dialog window process

This process is very simple. It is composed of a D-Bus client, which connects to the daemon when stating the application, and a GTK window (for the official process) will be shown when an unknown activity is emitted from the daemon.

The sources of the official dialog process are available at https://github.com/Douane/douane-dialog.

## The configurator

This process will allow the user to:

- Enable/disable the firewall (which means that the kernel module will allow all activities without pushing messages to the daemon)
- Enable/disable the autostart of the dialog process

It also list the existing rules, fetched from the daemon process, through the D-Bus server.

The sources of the configurator are available at https://github.com/Douane/douane-configurator.