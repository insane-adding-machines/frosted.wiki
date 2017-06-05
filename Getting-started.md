#Getting started#

- Automated dev env setup:
  - `. scripts/frosted-dev-env` for boards dev env.
  - `. scripts/frosted-qemu-env` for QEMU dev env.

In order to get started with Frosted you will need a couple things:
- Frosted ARM toolchain
- Frosted repository
- [texanes st-link](https://github.com/texane/stlink) installed in your PATH (only for boards, not QEMU)

Check our [toolchain releases](https://github.com/insane-adding-machines/crosstool-ng/releases) and get the latest one. Extract it and then add the arm-frosted-eabi bin directory to your PATH like:

    export PATH=$PATH:/home/user/arm-frosted-eabi/bin

Precompiled arm-frosted-eabi (by Jenkins): <http://archive.trexotech.com:8081/>

Then clone the [Frosted GitHub repository](https://github.com/insane-adding-machines/frosted).
Enter the frosted root directory and first off do:

    git submodule init && git submodule update

Due to the double presence of the `frosted-headers` repository (kernel and userspace), before attempting to compile the full system you should also enter the `frosted-userland` directory and run:

    git submodule init && git submodule update

Next run:

    make menuconfig

from the frosted root directory, and select the hardware depending on your target:
- [QEMU](https://github.com/insane-adding-machines/frosted/wiki/Running-on-QEMU)
- [STM32](https://github.com/insane-adding-machines/frosted/wiki/Running-on-STM-targets)


You can also run:
    make menuconfig

from the `frosted-userland` directory in order to select userspace components to include in the final system.
