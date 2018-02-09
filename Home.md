Welcome to the Douane wiki!

This area is dedicated to developers/packagers and all other people who would like to test it.
I'm going to explain the architecture of the firewall and how to compile it.

 - [The Douane architecture](/Douane/Douane/wiki/Architecture)
 - [The Douane dependencies](/Douane/Douane/wiki/Dependencies)
 - [The Douane compilation](/Douane/Douane/wiki/Compilation)
 - [Debugging Douane](/Douane/Douane/wiki/Debugging)
 - [Douane packages](/Douane/Douane/wiki/Packages)

## Where to ask ?

The project is divided in multiple repositories as the architecture of the project has been designed in order to allow anyone to replace a piece by its own code.
The side effect of this is that users could be confused when opening issues.

So let's solve this by a simple list of possible place where to open issues:

 - [douane-dkms](/Douane/douane-dkms) Open an issue here when your request relates to the Linux Kernel Module.
 - [douane-daemon](/Douane/douane-daemon) Open an issue here when your request relates to the daemon process which is started during the boot or when you start/stop the firewall.
 - [douane-dialog](/Douane/douane-dialog) Open an issue here when your request relates to the dialog window appearing in order to ask you if you allow or deny the network activities of an application.
 - [douane-configurator](/Douane/douane-configurator) Open an issue here when your request relates to the configurator.
 - [gtktwitterbox](/zedtux/gtktwitterbox) Open an issue here when your request relates the Twitter column in the configurator.