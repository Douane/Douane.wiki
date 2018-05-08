This page list all the dependencies of the Douane project.

## General

The very first thing to install is the compilation tools.

On Debian and Ubuntu the package is named `build-essential`.

## The Linux kernel module

You only need to install [dkms](http://linux.dell.com/dkms/).

On Debian and Ubuntu the package is named `dkms`.

## The daemon

You have to install the following libraries development headers:

 - [Boost](http://www.boost.org/) : filesystem, regex and signals
 - [policykit](http://www.freedesktop.org/wiki/Software/polkit/)
 - [dbus-c++](http://dbus-cplusplus.sourceforge.net/)
 - [log4cxx](http://logging.apache.org/log4cxx/)

On Debian and Ubuntu the packages are `libboost-filesystem-dev libboost-regex-dev libboost-signals-dev policykit-1 libdbus-c++-dev libdbus-1-dev liblog4cxx10-dev libssl-dev`.

**WARNING** the project isn't compatible with g++ 7 yet so please use version 6. In order to do so, here is a command from issue [#91](https://github.com/Douane/Douane/issues/91#issuecomment-386935663):

```
sudo update-alternatives --install /usr/bin/g++ g++ '/usr/bin/g++-6' 1
```

## The dialog process

You have to install the following libraries development headers:

 - [Boost](http://www.boost.org/) : signals
 - [dbus-c++](http://dbus-cplusplus.sourceforge.net/)
 - [GTKmm](http://www.gtkmm.org/)

On Debian and Ubuntu the packages are `libboost-signals-dev libdbus-c++-dev libdbus-1-dev liblog4cxx10-dev libgtkmm-3.0-dev`.

## The configurator

This project is a python project. You need to install the following libraries:

 - [Python 3](https://www.python.org/)
 - [Python GI](https://wiki.gnome.org/action/show/Projects/PyGObject?action=show&redirect=PyGObject)
 - [Python D-Bus](http://dbus.freedesktop.org/doc/dbus-python/doc/tutorial.html)
 - [policykit](http://www.freedesktop.org/wiki/Software/polkit/)
 - [GTKTwitterBox](https://github.com/zedtux/gtktwitterbox)
 - [GTK+](http://www.gtk.org/)


On Debian and Ubuntu the packages are `gtk+3.0 python3 python3-gi policykit-1 python3-dbus`.