# CPU Description

The TSP CPU is a simple 16 bit processor. All instructions are single word instructions. Bits are numbered with the LSB as 0 on the right and the MSB as 15 on the left. Memory is only addressable on word boundaries and there are no multi-word opcodes. Therefore, the CPU does not have an inherent endianness.

In some scenarios the capabilities of the TSP CPU may be reduced from what is described below. Any such deviation from the description below will be defined in the scenario description. 

1. [[Registers|CPUDOC#registers]]
1. [[Memory|CPUDOC#memory]]
1. [[ALU|CPUDOC#alu]]
1. [[IO|CPUDOC#io]]
1. [[Interrupts|CPUDOC#interrupts]]
1. [[Opcodes|CPUDOC#opcodes]]

## Registers

All registers are 16 bits.

There are 8 general purpose registers, R0-R7.

There are 7 special registers.

| reg index     | reg name | mnemonic |
| ------------- | -------- | -------- |
| 0             | R0       | R0 |
| 1             | R1       | R1 |
| ...           | ...      | ... |
| 7             | R7       | R7  |
| 8             | program counter | PC |
| 9             | stack pointer | SP |
| 10            | ALU flags | AF |
| 11            | interrupt mask register | IM |
| 12            | segment register | SEG |
| 13            | jump destination | JD |
| 14            | UNDEFINED | N/A |
| 15            | ZERO | ZERO |

| ALU Flag index   | Description |
| :--------------: | ----------- |
| 0 | equals 0 |
| 1 | negative. i.e. msb is 1 |
| 2 | carry |
| 3-15 | UNDEFINED |

## Memory

A total of 2^16 words of memory can be addressed. Memory words are 16 bits and can only be addressed on word boundaries, not byte boundaries.

The memory range from 0x0000 to 0x7FFF is for general use by the cpu and is 32K words. The memory from 0x8000 to 0xFFFF is mapped to attached hardware devices. Device memory is mapped to addresses 0b1NNN&nbsp;N000&nbsp;0000&nbsp;0000 to 0b1NNN&nbsp;N111&nbsp;1111&nbsp;1111 where NNNN is the 4 bit binary device number. Therefore, each device has 2K words mapped into the CPU memory space.

| Address range   | Use |
| :---------------: | :---: |
| 0x0000 - 0x7FFF | CPU |
| 0x8000 - 0x87FF | Device 0 |
| 0x8800 - 0x8FFF | Device 1 |
| 0x9000 - 0x97FF | Device 2 |
| ... | ... |
| 0xF000 - 0xF7FF | Device 14 |
| 0xF800 - 0xFFFF | Device 15 |
## ALU

The ALU can perform the following functions:
* Add
* Subtract
* And
* Or
* Complement
* Shift right
* Shift left

ALU operations may set or clear 1 or more bits in the ALU flags register.

## IO

Interfacing with external devices is controlled with the IO instructions. These instructions require a device number and data. The interpretation of the data is left to the device. Since devices have 4K words of data mapped into the memory address space, the IO instructions are not for general communication with IO devices but for commands and configuration.

## Interrupts

Asynchronous interrupts are available. When an enabled interrupt occurs (some state) will be saved to the stack and the program counter will be set to 0x000N for software interrupts (where N is the software interrupt type) and 0x001N for device interrupts (where N is the device number generating the interrupt). Interrupts are enabled or disabled by use of the interrupt mask register (IM). If interrupt mask register bit N is a 1 then an interrupt from device N will be serviced, otherwise it will be ignored. Interrupts are serviced in priority from smallest number to largest number.

| Software interrupt index | Interrupt description |
| ------------------------ | --------------------- |
| 0 | reset |
| 1 - 15 | UNDEFINED |

## Opcodes

| mnemonic | name  | arguments | encoding | description |
| -------- | ----- | --------- | -------- | ----------- |
| **load/store** |       |           | 0x0???   | Load 1 word into register from register, ram, const or into ram from register |
| ld       | load reg | RA, RB    | 0b0000 0000 AAAA BBBB | Load contents of RB into RA |
| ldl      | lost const low  | CONST | 0b0000 0010 CCCC CCCC | Load constant value into the 8 least significant bits of R0 |
| ldh      | load const high | CONST | 0b0000 0011 CCCC CCCC | Load constant value into the 8 most significant bits of R0 |
| ldr      | load ram | RA, RB    | 0b0000 0100 AAAA BBBB | Load contents from RAM[RB] into RA |  
| str      | store ram       | RA, RB | 0b0000 0101 AAAA BBBB | Store contents from RB into RAM[RA] |
| ldrc     | load ram const | CONST   | 0b0000 0110 CCCC CCCC | Load ram from RAM[SEG + C] into R0 |
| strc     | store ram const | CONST  | 0b0000 0111 CCCC CCCC | Store R0 into RAM[SEG + C] |
| pop      | pop             | RA           | 0b0000 1100 AAAA 0000 | Load the contents of RAM[SP] into RA and increment SP by 1 |
| push     | push            | RA           | 0b0000 1101 AAAA 0000 | Decrement SP by 1 and store the contents of RA into RAM[SP] |
| **IO**       |      |          | 0x1???     | Read or write to IO devices |
| ior      | IO read         | RA, CONST | 0b0001 0000 AAAA CCCC | Load IO device C value into RA | 
| iow      | IO write        | CONST, RA | 0b0001 0001 CCCC AAAA | Write the contents of RA to IO device C |
| **alu**      |     |  | 0x2???    | perform supported arithmetic operation, place result in R0, set flags |
| add      | add             | RA, RB | 0b0010 0000 AAAA BBBB | Add RA and RB with result in R0 |
| addc     | add const       | RA, CONST | 0b0010 0001 AAAA CCCC | Add RA and const CCCC with result in R0 |
| sub      | sub             | RA, RB | 0b0010 0010 AAAA BBBB | Subtract RB from RA with result into R0 |
| subc     | sub const       | RA, CONST | 0b0010 0011 AAAA CCCC | Subtract const CCCC from RA with result in R0 |
| and      | and             | RA, RB    | 0b0010 0100 AAAA BBBB | RA AND RB => R0 |
| or       | or              | RA, RB    | 0b0010 0101 AAAA BBBB | RA OR RB => R0 |
| xor      | xor             | RA, RB    | 0b0010 0110 AAAA BBBB | RA XOR RB => R0 |
| not      | not             | RA        | 0b0010 0111 AAAA 0000 | NOT RA => R0 |
| sftr     | shift right     | RA, RB    | 0b0010 1000 AAAA BBBB | Shift RA right by RB bits, shifting in 0s on the left |
| sftrs    | shift right sign-ext | RA, RB | 0b0010 1001 AAAA BBBB | Shift RA right by RB bits, with sign extension |
| sftl     | shift left      | RA, RB    | 0b0010 1010 AAAA BBBB | Shift RA left by RB bits, shifting in 0s on the right |     
| **jump**     |     |  | 0x3???    | perform conditional or unconditional jump, possibly storing or loading state for function calls |
| jmp       | jump unconditional | N/A | 0b0011 0000 0000 0000 | Unconditionally jump to JD |
| jmp0      | jump flags zero | CONST | 0b0011 0000 FFFF FFFF | if the 8 LSB of AF AND the constant F is zero jump to JD |
| jmp1      | jump flags one  | CONST | 0b0011 0001 FFFF FFFF | if the 8 LSB of AF AND the constant F is not-zero jump to JD|
| jmpf       | jump forward    | CONST | 0b0011 0010 CCCC CCCC | Unconditionally jump forward C words |
| jmpb       | jump backwards  | CONST | 0b0011 0011 CCCC CCCC | Unconditionally jump backwards C words |
| call0     | call proc zero  | CONST | 0b0011 0100 FFFF FFFF | if the 8 LSB of AF AND the constant F is zero push PC+1 onto stack and jump to JD |
| call1     | call proc one | CONST | 0b0011 0101 FFFF FFFF | if the 8 LSB of AF AND the constant F is not-zero push PC+1 onto stack and jump to JD |
| ret0       | ret from proc zero  | CONST | 0b0011 0110 FFFF FFFF | if the 8 LSB of AF AND the constant F is zero pop the top of the stack into PC |
| ret1       | ret from proc one | CONST   | 0b0011 0111 FFFF FFFF | if the 8 LSB of AF AND the constant if is not-zero pop the top of the stack into PC |
| int        | Interrupt | CONST | 0b0011 1000 CCCC 0000 | Trigger software interrupt |