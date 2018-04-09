## Hardware support ##
At the moment, only ARM Cortex M0/M3/M4/M7 CPUs are supported.

Here is a list of the platforms that are currently supported:

* LM3S (e.g. qemu-system-arm or TI stellaris)
* STM32 (e.g. ST Discovery boards)
* LPC17XX (e.g. Seeed studio ArchPRO or early 1768-Mbed boards)
* NRF51/NRF52 (e.g. BleNano)

And one with all current build targets that have been currently tested:

- LM3S
  - LM3S6965
  - [LM3S "Virtual" - to run on modified QEMU](https://github.com/insane-adding-machines/frosted/wiki/Running-on-QEMU)
- STM32
  - [STM32f407 Discovery](https://github.com/insane-adding-machines/frosted/wiki/STM32F407VG-Discovery)
  - STM32F411 Nucleo-64
  - STM32F429 Discovery
  - STM32F746 Discovery
  - STM32F746 Nucleo-144
  - STM32F769 Discovery
  - PyBoard (v.1.0, v.1.1, v.1.0Lite) from [Micropython Store](https://store.micropython.org/)
- LPC17XX
  - Seeed Studio ArchPRO
- Nordic
   - nRF51
   - nRF52