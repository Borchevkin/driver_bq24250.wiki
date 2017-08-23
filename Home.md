# Welcome to the driver_bq2425x wiki!
  

Данная вики посвящена проекту driver_bq2425x, реализующему драйвер BQ2425x.

## Модули, используемые в тестовом проекте:

1. Fuel Tank MKII Battery BoosterPack Plug-In Module, включающий в себя BQ24250
2. EFM32 Wonder Gecko Starter Kit

## Ссылки для скачивания софта:
1. [Simplicity Studio](https://www.silabs.com/products/development-tools/software/simplicity-studio)

## Fuel Tank MKII Battery BoosterPack Plug-In Module
1. [Страница продукта Fuel Tank BoosterPack](http://www.ti.com/tool/boostxl-batpakmkii)
1. [Юзер гайд на модуль](http://www.ti.com/lit/ug/slau618/slau618.pdf)
2. [Quick Start Guide](http://www.ti.com/lit/ml/slau619/slau619.pdf)
3. [Даташит на BQ2425x](http://www.ti.com/lit/ds/symlink/bq24253.pdf)

### Распиновка BQ24250 в модуле Fuel Tank BoosterPack

* J1.9. I2C SCL
* J1.10. I2C SDA
* J4.39. INT
* J4.38. Charge
* J4.36. EN2
* J4.35. EN1
* J4.34. CE

## EFM32 Wonder Gecko Starter Kit
1. [Страница продукта EFM32WG-STK3800](https://www.silabs.com/products/development-tools/mcu/32-bit/efm32-wonder-gecko-starter-kit)
2. [EFM32 Wonder Gecko Starter Kit User Guide](https://www.silabs.com/documents/public/user-guides/efm32wg-stk3800-ug.pdf)
3. [Wonder Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32WG-RM.pdf)

### Характеристики EFM32 Wonder Gecko Starter Kit

* Микроконтроллер - EFM32WG990F256
* Питание - 3.3 В

## Соответствие пинов тестового проекта
Формат записи: [Функция] <-> [Пин EFM32]

* I2C1_SDA <-> PC4
* I2C1_SCL <-> PC5
* GND <-> GND
