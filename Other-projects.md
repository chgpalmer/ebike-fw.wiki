# Other projects:
|repo|license|platform|frameworks|comments|F|#|
|---|---|---|---|---|---|---|
|[danielnilsson9/bbs-fw](https://github.com/danielnilsson9/bbs-fw)|GPL|BBSHD/BBS02/TSDZ2||||91|
|[esden/open-bldc](https://github.com/esden/open-bldc)|GPL|STM32|Make|||109|
|[emmebrusa/TSDZ2-Smart-EBike-1](https://github.com/emmebrusa/TSDZ2-Smart-EBike-1)|GPL|STM8|Make||y|119|
|[vedderb/bldc](https://github.com/vedderb/bldc)|GPL|STM32|bazel/Qt Creator project/ChibiOS|||367|
|[simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC)|MIT|Arduino/STM/ESP32|Arduino IDE|library||626|
|[EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC)|GPL|STM/GD32|Make||y|654|
|[neoxic/ESCape32](https://github.com/neoxic/ESCape32)|GPL|STM/AT/GD32|CMake|||731|
|[davidmolony/MESC_Firmware](https://github.com/davidmolony/MESC_Firmware)|GPL|STM32|STM IDE/freeRTOS||y|769|
|[am32-firmware/AM32](https://github.com/am32-firmware/AM32)|GPL|STM32/AT32|Keil IDE|||2247|
|[EBiCS/EBiCS_Firmware](https://github.com/EBiCS/EBiCS_Firmware)|GPL|STM32|STM IDE|||2605|

```
\# = main.c lines, indicates how monolithic/modularised the project is.
F = field weakening support
```

Note that none of these use Zephyr. Most of these don't have any specific OS and implement main loops in main, and some implement FreeRTOS/ChibiOS.

All of the STM based ones use the STM HAL/LL libraries.

simplefoc/Arduino-FOC