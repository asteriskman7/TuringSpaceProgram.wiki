# CPU Description

The TSP CPU is a simple 16 bit processor. In some scenarios the capabilities of the TSP CPU may be reduced from what is described below. Any such deviation from the description below will be defined in the scenario description. 

## Registers

All registers are 16 bits.
There are 8 general purpose registers, R0-R7.
1 program counter register PC.
1 stack pointer register SP.
1 ALU flag register AF.
1 interrupt mask register IM.

## Memory

A total of 2^16 words of memory can be addressed. Memory words are 16 bits and can only be addressed on word boundaries, not byte boundaries.

The memory range from 0x0000 to 0x7FFF is for general use by the cpu and is 32K words. The memory from 0x8000 to 0xFFFF is mapped to attached hardware devices. Device memory is mapped to addresses 0b1NNN&nbsp;0000&nbsp;0000&nbsp;0000 to 0b1NNN&nbsp;1111&nbsp;1111&nbsp;1111 where NNN is the 3 bit binary device number. Therefore, each device has 4K words mapped into the CPU memory space.

| Address range   | Use |
| :---------------: | :---: |
| 0x0000 - 0x7FFF | CPU |
| 0x8000 - 0x8FFF | Device 0 |
| 0x9000 - 0x9FFF | Device 1 |
| 0xA000 - 0xAFFF | Device 2 |
| ... | ... |
| 0xE000 - 0xEFFF | Device 6 |
| 0xF000 - 0xFFFF | Device 7 |
## ALU

The ALU can perform the following functions:
* Add
* Subtract
* And
* Or
* Complement
* Shift right
* Shift left

## I/O

Interfacing with external devices is controlled with the I/O instructions. These instructions require a device number and data. The interpretation of the data is left to the device.

## Interrupts

Asynchronous interrupts are available. When an enabled interrupt occurs (some state) will be saved to the stack and the program counter will be set to 0x001N, where N is the device number. Interrupts are enabled or disabled by use of the interrupt mask register (IM). If interrupt mask register bit N is a 1 then an interrupt from device N will be serviced, otherwise it will be ignored. Interrupts are serviced in priority from smallest device number to largest device number.


## Full Opcode Table

| name  | arguments | encoding | description |
| ----  | --------- | -------- | ----------- |
| load  | ?         | 0x?      | Load 1 word into register from reg, ram, const, io |
| store | ?         | ?        | Store 1 word from register into reg, ram, io |
| alu   | ?         |          | perform supported arithmetic operation, place result in R0, set flags |
| jump  | ?         |          | perform conditional or unconditional jump, possibly storing or loading state for function calls |