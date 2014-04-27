Douane is composed of multiple parts which are going to be describe in the next paragraphs.

## Linux kernel module

The first peace is the kernel module. Its role is to detect new work activities, lookup for the owner of the packets, block or allow it based on a set of rules.

In order to detect the packets, the kernel module uses [Netfilter](http://www.netfilter.org/). This library provide a bunch of hooks which allow a kernel module to be executed for each packets at different level of the Linux kernel.

The daemon has a copy of the rules (to define if an application is allowed or not to emit network traffic) in order to reply as fast as possible. You will find a set of methods in order to manage them, at the begin on the C file. (Methods `print_rules`, `append_rule`, `clear_rules`, ...)

The sources of the kernel module is at https://github.com/Douane/douane-dkms.

## The daemon

The daemon is the process which communicates with the kernel module. The kernel module will push messages to the daemon for each packets, and the daemon will push the rules to the kernel module.