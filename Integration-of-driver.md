Driver includes 2 files:

* ***driver_bq2425x.h***

* ***driver_bq2425x.c***

## 1. Physical connection

Connect BQ2425x with microcontroller using next pins:

* ***SCL***
* ***SDA***
* ***GND***

## 2. Implementation of function for driver

For the driver it is necessary to implement a number of functions for its operation with the following signatures (function names can be changed):

* `void BQ2425x_WriteReg(uint8_t addr, uint8_t reg_offset, uint8_t data)` - function for writing data in register.

* `uint8_t BQ2425x_ReadReg(uint8_t addr, uint8_t reg_offset)` - function for reading the values ​​of registers.

## 3. Initialization of driver

Before you start using the driver, you need to initialize it with the structure `bq2425x_t`

```C
/* Create sctructure var for BQ2425x */
bq2425x_t bq2425x;

...

/* Assign functions */
bq2425x.WriteReg = BQ2425x_WriteReg;
bq2425x.ReadReg = BQ2425x_ReadReg; 
```

Typically, the `bq2425x` variable must be in the global scope for convenience with the driver.

## 4. BQ2425x - implementation of reading the values ​​of registers

Reading the values ​​of all seven registers BQ2425x occurs using the function `BQ2425x_GetAllStates(&bq2425x);`, where:
* `&bq2425x` - address of an initialized variable of type `bq2425x_t`