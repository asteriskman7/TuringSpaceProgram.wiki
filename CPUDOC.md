# CPU Description

The TSP CPU is a simple 16 bit processor. In some scenarios the capabilities of the TSP CPU may be reduced from what is described below. Any such deviation from the description below will be defined in the scenario description.

## Registers

There are 8 general purpose registers, R0-R7. Each register is 16 bits.

## Memory

A total of 2^16 words of memory can be addressed. Memory words are 16 bits.

## ALU

TBD

## I/O

Interfacing with external devices is controlled with the I/O instructions. These instructions take an address and data.

## Interrupts

Asynchronous interrupts are available. When an interrupt occurs (some state) with be saved to (somewhere) and the program counter will be set to (some address).


## Full Opcode Table

| name  | arguments | encoding | description |
| ----  | --------- | -------- | ----------- |
| load  | ?         | 0x?      | Load 1 word into register from reg, ram, const, io |
| store | ?         | ?        | Store 1 word from register into reg, ram, io |
| alu   | ?         |          | perform supported arithmetic operation, place result in R0, set flags |
| jump  | ?         |          | perform conditional or unconditional jump, possibly storing or loading state for function calls |