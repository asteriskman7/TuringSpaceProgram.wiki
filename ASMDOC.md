# Assembly Language Documentation

The TSP CPU assembly language syntax consists of 4 types of information which is described in more detail below.

1. [[Instructions|ASMDOC#instructions]]
1. [[Directives|ASMDOC#directives]]
1. [[Macros|ASMDOC#macros]]
1. [[Comments|ASMDOC#comments]]

## Instructions

Instruction lines consist of 4 parts in the following order: `[label] <mnemonic> <arguments> [comment]`. Items in square brackets are optional.

### Labels

A line label must begin with a colon `:` and consist of one or more non-space characters. This label can be used elsewhere as an argument to an instruction that requires a constant. As an argument, it will be replaced with the address of the instruction where it was defined. All labels must be unique.

### Mnemonic

The instruction mnemonic is the short sequence of characters that identifies the type of instruction. See the [[opcodes table|CPUDOC#opcodes]] page for the list of mnemonics.

### Arguments

There are two types of arguments. Registers and constants. 

A register is specified by using any one of the defined register names from the [[register table|CPUDOC#registers]]. 

Constants come in 4 forms:

1. Decimal - Any base 10 integer.
2. Hexadecimal - A hexadecimal integer prefixed by 0x.
3. Ascii - 1 or 2 ascii characters or hexadecimal escapes (like \xAB) surrounded by quotes `"`. Some characters, such as quotes `"`, semi-colons `;`, spaces, and new-lines, must be specified using the hexadecimal escape method.
4. Label - A series of non-space characters preceded by a colon `:` that is defined as a instruction label somewhere in the code.

Constants can also be modified by a selection mask suffix. The selection mask selects a set of 4 or 8 bits of the given constant. The valid selection masks and their bit masks are as follows:

| Selection mask suffix | Bit mask |
| --------------------- | -------- |
| .l | 0000 0000 1111 1111 |
| .ll | 0000 0000 0000 1111 |
| .lh | 0000 0000 1111 0000 |
| .h | 1111 1111 0000 0000 |
| .hl | 0000 1111 0000 0000 |
| .hh | 1111 0000 0000 0000 |

If a constant is larger than the space available only the least significant bits will be used.

## Directives

Assembler directives do not translate into opcodes but are used by the assembler indirectly. Some directives generate data but others are used only by the assembler. Directive lines consist of 4 parts in the following order: `[label] <directive> <arguments> [comment]` Items in square brackets are optional.

Labels work in the same way as for instructions but are only useful if the directive generates data. 

Comments also work just as they do for instructions.

Directives and their arguments are defined in the following table:

| Directive | Arguments | Description |
| --------- | --------- | ----------- |
| .addr | Unsigned integer | Set the address of subsequent instructions or directives to the value provided. The value can be in decimal or hex (prefixed by 0x) and must be less than 0x10000 |
| .ascii | Length, String | Set ram to Length characters from String. String starts after the first space after Length and can not contain any escapes. If Length is not a multiple of 2, 1 0 valued byte will be appended to the data. If the length of String does not equal Length, 0 valued bytes will be added until it does. |
| .hex | Hex | Set ram to the value of the Hex data. If Hex data is not a multiple of 16 bits, 0s will be appended until it is. |
| .int | Unsigned integer | Set ram to the value of the decimal Integer. Integer must be less than 0x10000 |

## Macros

TBD - Text macros will be possible to simplify code. For example, a text macro could be created that would allow you to set the full 16 bits of a register with a single line of code.

## Comments

Everything on a line following a semicolon `;` is considered a comment and is ignored.