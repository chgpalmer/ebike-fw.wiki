The goal is to avoid IDE dependencies and use modern tools and practices.

## Dependencies

My personal approach will be:
* Windows with WSL and USB/serial passthrough via usbip
* VS code remote extension to WSL
* Open OCD

## Dependencies
### Zephyr
It's what the cool kids are using these days.
* Provides RTOS, HAL and drivers
* Driver APIs are generic
* Vendor agnostic
* Wide architecture support (arm/x86/riscv/mips/...)
* Highly configurable/modular
* Optionally provides entire SDK+IDE experience
* Open Source
* Most actively maintained RTOS
* Supported by big names (Intel, NXP, Synopsys, TI, Nordic, ...)
* Linux foundation
* Written in C

https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/

To get started

Reviewing modern embedded code it seems the sane approach is something like:
* Zephyr based as it is the modern RTOS
* Dockerfile for dependencies?
* STM HAL/LL code

Zephyr compatible STM32 HAL and LL library code here:
https://github.com/zephyrproject-rtos/hal_stm32

AT32413 support?
Does it work STM drivers?