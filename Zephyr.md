# Notes on Zephyr

The getting started guide: https://docs.zephyrproject.org/latest/develop/getting_started/index.html

Nordic course on Zephyr here: https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/

## install dependencies (cmake, python, dts)
## clone zephyr and modules into a west workspace
It's huge!
```
$ du -sh ./*
15M     ./bootloader
4.1G    ./modules
20M     ./tools
998M    ./zephyr
```
This includes HAL, drivers, board dts for dozens of manufacturers.
STM32 drivers:
```
$ ll modules/hal/stm32/stm32cube/stm32f4xx/drivers/src/ | head -n10
total 5.1M
drwxr-xr-x 2 charlie charlie 4.0K Jul 23 15:26 Legacy
-rw-r--r-- 1 charlie charlie  19K Jul 23 15:26 stm32f4xx_hal_gpio.c
-rw-r--r-- 1 charlie charlie 5.0K Jul 23 15:26 stm32f4xx_hal_fmpsmbus_ex.c
-rw-r--r-- 1 charlie charlie 102K Jul 23 15:26 stm32f4xx_hal_fmpsmbus.c
-rw-r--r-- 1 charlie charlie 8.3K Jul 23 15:26 stm32f4xx_hal_fmpi2c_ex.c
-rw-r--r-- 1 charlie charlie 254K Jul 23 15:26 stm32f4xx_hal_fmpi2c.c
-rw-r--r-- 1 charlie charlie 5.9K Jul 23 15:26 stm32f4xx_hal_flash_ramfunc.c
-rw-r--r-- 1 charlie charlie  49K Jul 23 15:26 stm32f4xx_hal_flash_ex.c
-rw-r--r-- 1 charlie charlie  24K Jul 23 15:26 stm32f4xx_hal_flash.c
```
But there's also stm32 drivers here:
```
zephyr/drivers/flash/flash_stm32.c
```
I imagine that's so you can use the STM API or the Zephyr API in your applications whilst still generally using Zephyr.

Apparently you can restrict this: https://docs.zephyrproject.org/latest/develop/west/manifest.html#manifest-imports

* install zephyr sdk