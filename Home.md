# What is the project?
SWATCHDOG is a Open Source project that provides a system service, a Windows service or UNIX Daemon depending on the OS that starts a given application and ensures that if, the application is terminated, the same application is restarted.

# What is it for?
Multi-platform OS service to provide an application with an extra availability layer.
The project ensures that an application is always running in the event of a crash.

# Current status
The project concept is still ongoing.

# Dependencies
The project depends on the OSAPI and OSAPI Plus libraries for the OS interface.

# Supported platforms
While the project is multi-platform it's dependent on the the availability of the OSAPI libraries and, in particular, the OSAPI C library which provides the OS API wrapping.
The project doesn't provide the instructions on how to integrate the service with each OS Service Manager but such instructions are easily available in the internet.


# What Swatchdog provides?
The project deliverable is an executable that is intended to be configured as a system service.
Upon starting up by the OS Service Manager, the service reads a configuration file to import a configuration.
The configuration is used to:
1. Plugin into the OS Log Service
2. Plugin into the OS Service Manager
3. Launch the managed application
4. Wait for an event and depending on the event:
* Either restart the crashed managed application
* Terminate the application and itself

This service depends on the OSAPI libraries for OS interface wrapping.

# How to build it?

After cloning the GIT repository to a local directory (let's use `$HOME/repository/swatchdog` for the example bellow):
1. Add SWATCHDOG_DIR variable to your environment
* Linux

  `SWATCHDOG_DIR=$HOME/repository/swatchdog; export SWATCHDOG_DIR`

2. Go to the Release directory
* Linux

  `cd $SWATCHDOG_DIR/Release`

3. Execute make command

The resulting executable is placed in the Release directory. 

# API documentation
The API documentation is still under development and will be placed under the project **docs** folder.

The detailed description for the project is [here](https://jmpcosta.github.io/swatchdog).

# Supported baselines
The support of different OS types and versions by the library is only limited by what is provided by the OS Wrapper API of the OSAPI (C) library. Check this last one for this information.

The library itself only imposes the requirement of the usage of the C++ Standard which is C++14.

# Build tools

* Linux
1. GCC/Clang supporting C++14 is required (advise is to use the latest available)
2. GNU Make version 4.2.1 or above (older versions may be supported but were not tested)

# License
The project license is the MIT license which means that the project can be used as you wish.
However, your contribution is welcome in order to develop it so that others (and yourself) reap the benefits.




