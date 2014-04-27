Douane is composed of multiple parts which are going to be describe in the next paragraphs.

## Linux kernel module

The first peace is the kernel module. Its role is to detect new work activities, lookup for the owner of the packets, block or allow it based on a set of rules.

In order to detect the packets, the kernel module uses [Netfilter](http://www.netfilter.org/). This library provide a bunch of hooks which allow a kernel module to be executed for each packets at different level of the Linux kernel.

The sources of the kernel module is at https://github.com/Douane/douane-dkms.
