# BLDC/FOC projects:
|repo|license|platform|frameworks|build|F|#|
|---|---|---|---|---|---|---|
|[danielnilsson9/bbs-fw](https://github.com/danielnilsson9/bbs-fw)|GPL|BBSHD/BBS02/TSDZ2|custom HAL|Make||91|
|[esden/open-bldc](https://github.com/esden/open-bldc)|GPL|STM32|libopencm3|Make||109|
|[emmebrusa/TSDZ2-Smart-EBike-1](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)|GPL|STM8|stm8SPL|Make|y|119|
|[vedderb/bldc](https://github.com/vedderb/bldc)|GPL|STM32|custom HAL/ChibiOS|bazel||367|
|[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)|MIT|Arduino/STM/ESP32|Arduino IDE|||626|
|[EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC)|GPL|STM/GD32|STM HAL|Make|y|654|
|[neoxic/ESCape32](https://github.com/neoxic/ESCape32)|GPL|STM/AT/GD32|libopencm3|CMake||731|
|[davidmolony/MESC_Firmware](https://github.com/davidmolony/MESC_Firmware)|GPL|STM32|STM HAL/freeRTOS|STM32CubeMX|y|769|
|[am32-firmware/AM32](https://github.com/am32-firmware/AM32)|GPL|STM32/AT32|custom HAL|Keil IDE||2247|
|[EBiCS/EBiCS_Firmware](https://github.com/EBiCS/EBiCS_Firmware)|GPL|STM32|STM HAL|Make||2605|

```
\# = main.c lines, indicates how monolithic/modularised the project is.
F = field weakening support
```

## Thoughts
* All projects implement similar things (FOC, field weakening etc.)
* Some projects are inherently non-portable as they use Vendor specific HAL
* Other projects have custom generic HALs.
* No obvious testing infrastructure
* Application code and board/hardware closely coupled

Given the basic logic in these projects is simple but porting is difficult, it's unsurprising there is so much fragmentation as it's simpler to write separate and new firmware than to integrate into an existing project.

The solution seems to be to write something vendor and board agnostic with automated testing, e.g this is a perfect candidate for using Zephyr.

# Artery

|repo|comment|
|---|---|
|[ArteryTek](https://github.com/ArteryTek)|ArteryTek github|
|[ArteryTek/AT32F413_Firmware_Library](https://github.com/ArteryTek/AT32F413_Firmware_Library)|Artery AT32F413 firmware library|
|[feilongfl/hal_artery](https://github.com/feilongfl/hal_artery/)|Zephyr module for Artery HAL (at32f43x)|
|[chang196700/zephyr_hal_artery](https://github.com/chang196700/zephyr_hal_artery)|Zephyr module for Artery HAL (at32f403a_407)|
|[WeActStudio/ArduinoCore-AT32F4](https://github.com/WeActStudio/ArduinoCore-AT32F4)|Arduino "core" for Artery|
