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

|link|descr|
|---|---|
|[zephyrproject.org/latest/hardware/pinctrl](https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html)|Description of pin controller|
|[dts/st/f4/stm32f401c(b-c)ux-pinctrl.dtsi](https://github.com/zephyrproject-rtos/hal_stm32/blob/f1317150eac951fdd8259337a47cbbc4c2e6d335/dts/st/f4/stm32f401c(b-c)ux-pinctrl.dtsi)|pin controller dtsi file|
