# SoC porting
There are different levels of integration:

## STM32 case study
STM32 Zephyr flash driver uses STM32 Vendor library (packaged into Zephyr module) to access the flash controller CSRs.
|link|descr|
|---|---|
|[STMicroelectronics/STM32CubeF4](https://github.com/STMicroelectronics/STM32CubeF4)|Vendor firmware packages which are built around STM32Cube rather than Zephyr. Contains CMSIS headers, STM32 HAL and LL drivers|
|[zephyrproject-rtos/hal_stm32](https://github.com/zephyrproject-rtos/hal_stm32/)|The same packages but massaged into a Zephyr module. Includes: `zephyr/module.yml` which describes where to run cmake, `CMakeList.txt` which will recurse if `CONFIG_HAS_STM32CUBE` or `CONFIG_HAS_STM32LIB` is defined. stm32cube `CMakeList.txt` adds `zephyr_library`, adds SoC header files to include path such as [stm32cube/stm32f4xx/soc/stm32f4xx.h](https://github.com/zephyrproject-rtos/hal_stm32/blob/main/stm32cube/stm32f4xx/soc/stm32f4xx.h) which define things like the memory map, and adds driver code for HAL and LL which will use said memory map. **Drivers don't use devicetree info!**|
|[soc/st/stm32/stm32f4x/Kconfig](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/st/stm32/stm32f4x/Kconfig)|Zephyr SoC which selects `HAS_STM32CUBE` config|
|[soc/st/stm32/stm32f4x/soc.h](https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/st/stm32/stm32f4x/soc.h)|Zephyr SoC which includes `stm32f4xx.h` from Zephyr module, which includes `stm32f401xc.h` which has `[flash controller CSRs](https://github.com/zephyrproject-rtos/hal_stm32/blob/f1317150eac951fdd8259337a47cbbc4c2e6d335/stm32cube/stm32f4xx/soc/stm32f401xc.h#L245) and [memory map](https://github.com/zephyrproject-rtos/hal_stm32/blob/f1317150eac951fdd8259337a47cbbc4c2e6d335/stm32cube/stm32f4xx/soc/stm32f401xc.h#L699)|
|[drivers/flash/flash_stm32.c](https://github.com/zephyrproject-rtos/zephyr/blob/main/drivers/flash/flash_stm32.c)|STM32 flash driver which includes Vendor STM32 code via `soc.h` plus specific headers like `stm32_ll_bus.h` which were added to include path by module. Also defines `DT_DRV_COMPAT st_stm32_flash_controller` which links to binding/dts. `DEVICE_DT_INST_DEFINE` sets `device->data` to `flash_data`, which has pointer to flash controller CSR from STM32 library. Then the flash API implementation uses that for `write`, `read`, `erase`, etc.|

**Q) Are there examples that are lazier and only use Zephyr driver as thin wrapper for underlying driver? That would be easier to implement for AT32... And in theory it only need to be done for the drivers that are required anyway (just GPIO/PWM?)**

`i2c_ll_stm32_v1.c` and `spi_ll_stm32.c` both do more low level calls, but there's still a lot of driver code in Zephyr.

## GD32 case study

Very similar to STM32, except instead of accessing flash registers by sticking it in `device->data`, it is accessed directly from `FMC_CTL0` which is defined by GD HAL (depending on which specific SoC is used).

## Pin controller

Peripheral drivers like UART need to drive pins. As everything Zephyr, these are abstracted. Pins are defined as part of the pin controller in `board.dts` (generally included from something like `board-pinctrl.dtsi`). Peripherals in `board.dts` set `pinctrl-0` property to reference some pin set in `board-pinctrl.dtsi` like `uart_default`.

Pins are defined `board-pinctrl.dtsi` using SoC specific macros e.g from `dt-bindings/pinctrl/stm32f1-pinctrl.h`.

Github user chang196700 has already done this for some other AT SoC: [dt-bindings/pinctrl/at32f403avgt7-pinctrl.h](https://github.com/chang196700/zephyr_hal_artery/blob/main/include/dt-bindings/pinctrl/at32f403avgt7-pinctrl.h). STM32 repository has [genpinctrl.py](https://github.com/zephyrproject-rtos/hal_stm32/blob/main/scripts/genpinctrl/genpinctrl.py) and so does [gigadevice](https://github.com/zephyrproject-rtos/hal_gigadevice/blob/main/scripts/gd32pinctrl.py), so it seems possible to convert STM-like pins to a header file.
