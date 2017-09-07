# Welcome to the driver_bq2425x wiki!
  

This wiki is dedicated to a project driver_bq2425x -  implementation of driver BQ2425x.

## Modules which were used in test project:

1. Fuel Tank MKII Battery BoosterPack Plug-In Module, (include BQ24250)
2. EFM32 Wonder Gecko Starter Kit

## Links to a software:
1. [Simplicity Studio](https://www.silabs.com/products/development-tools/software/simplicity-studio)

## Fuel Tank MKII Battery BoosterPack Plug-In Module
1. [Product page - Fuel Tank BoosterPack](http://www.ti.com/tool/boostxl-batpakmkii)
1. [User guide](http://www.ti.com/lit/ug/slau618/slau618.pdf)
2. [Quick Start Guide](http://www.ti.com/lit/ml/slau619/slau619.pdf)
3. [BQ2425x's Datasheet ](http://www.ti.com/lit/ds/symlink/bq24253.pdf)

### BQ24250 pinout in Fuel Tank BoosterPack Module

* J1.9. I2C SCL
* J1.10. I2C SDA
* J4.39. INT
* J4.38. Charge
* J4.36. EN2
* J4.35. EN1
* J4.34. CE

## EFM32 Wonder Gecko Starter Kit
1. [Product page EFM32WG-STK3800](https://www.silabs.com/products/development-tools/mcu/32-bit/efm32-wonder-gecko-starter-kit)
2. [EFM32 Wonder Gecko Starter Kit User Guide](https://www.silabs.com/documents/public/user-guides/efm32wg-stk3800-ug.pdf)
3. [Wonder Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32WG-RM.pdf)

### Characteristics of EFM32 Wonder Gecko Starter Kit

* Microcontroller - EFM32WG990F256
* Voltage - 3.3 В

## Pins of test project
Format: [Function] <-> [Pin EFM32]

* I2C1_SDA <-> PC4
* I2C1_SCL <-> PC5
* GND <-> GND
