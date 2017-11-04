## Getting started ##

- Automated dev env setup: (using bash and Debian-based distro specifics)
  - `. scripts/frosted-dev-env` for boards dev env.
  - `. scripts/frosted-qemu-env` for QEMU dev env.

In order to get started with Frosted you will need a couple things:
- Frosted ARM toolchain
- Frosted repository
- [texanes st-link](https://github.com/texane/stlink) installed in your PATH (only for boards, not QEMU)

Our toolchains are automatically generated after every change in libc, headers and other system tools. Compiling the toolchain from source is possible via [our crosstool-ng repository](https://github.com/insane-adding-machines/crosstool-ng).

However, it's easier to check our [toolchain binary releases](https://archive.trexotech.com/frosted/) and get the latest one. Extract it and then add the arm-frosted-eabi bin directory to your PATH like:

    export PATH=$PATH:/home/user/frosted-dev/arm-frosted-eabi/bin

Then clone the [Frosted GitHub repository](https://github.com/insane-adding-machines/frosted).
Enter the frosted root directory and first off do:

    git submodule update --init --recursive

Next run:

    make menuconfig

from the frosted root directory, and select the hardware depending on your target:
- [QEMU](https://github.com/insane-adding-machines/frosted/wiki/Running-on-QEMU)
- [STM32](https://github.com/insane-adding-machines/frosted/wiki/Running-on-STM-targets)


You can also run:

    make menuconfig

from the `frosted-userland` directory in order to select userspace components to include in the final system.
