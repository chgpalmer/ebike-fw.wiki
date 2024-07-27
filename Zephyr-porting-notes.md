# SoC porting
There are different levels of integration:

## STM32 case study
STM32 uses thin Zephyr drivers on top of existing Vendor STM32 HAL and LL code (packaged into Zephyr module).
|link|descr|
|---|---|
|[STMicroelectronics/STM32CubeF4](https://github.com/STMicroelectronics/STM32CubeF4)|Vendor firmware packages which are built around STM32Cube rather than Zephyr. Contains CMSIS headers, STM32 HAL and LL drivers|
|[zephyrproject-rtos/hal_stm32](https://github.com/zephyrproject-rtos/hal_stm32/)|The same packages but massaged into a Zephyr module. Includes: `zephyr/module.yml` which describes where to run cmake, `CMakeList.txt` which will recurse if `CONFIG_HAS_STM32CUBE` or `CONFIG_HAS_STM32LIB` is defined. stm32cube `CMakeList.txt` adds `zephyr_library`, adds SoC header files to include path such as [stm32cube/stm32f4xx/soc/stm32f4xx.h](https://github.com/zephyrproject-rtos/hal_stm32/blob/main/stm32cube/stm32f4xx/soc/stm32f4xx.h) which define things like the memory map, and adds driver code for HAL and LL which will use said memory map. **Drivers don't use devicetree info!**|
|[soc/st/stm32/stm32f4x/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/st/stm32/stm32f4x/Kconfig)|Zephyr SoC which selects `HAS_STM32CUBE` config|
|[soc/st/stm32/stm32f4x/soc.h](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/st/stm32/stm32f4x/soc.h)|Zephyr SoC which includes `stm32f4xx.h` from Zephyr module|
|[drivers/flash/flash_stm32.c](https://github.com/zephyrproject-rtos/zephyr/blob/main/drivers/flash/flash_stm32.c)|STM32 flash driver which includes Vendor STM32 code via `soc.h` plus specific headers like `stm32_ll_bus.h` which were added to include path by module. Also defines `DT_DRV_COMPAT st_stm32_flash_controller` which links to binding/dts. **Note: this code actually does do low-level register writes. Through black magic it gets the flash CSR from `struct *device`. It's not clear what populates that in the first place... it should just come from dts right?**|




1. get vendor's HAL and LL