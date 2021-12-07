RAM is an assorted array of changable values. It is 64 entries long.
There are also 4 registers, which are like RAM except that you can use them in bitwise operations and math operations directly.

The following instructions deal with RAM and/or registers;

`LDA [val, adr] -> RAM[adr] = val`

`MW [reg1, reg2] -> reg2 = reg1 && reg1 = ""`

`LW [adr, reg] -> reg = RAM[adr]`

`SW [adr, reg, flushReg] -> LDA [adr, reg] && flushReg != 0 ? NOP : reg = ""`

or, in more readable terms,

LDA loads the inputted value into RAM at the inputted address.

MW moves the value at the first register and into the second register, and flushes the first register.

LW loads an address in RAM into the inputted register.

SW stores the content of a register into an address in RAM, and optionally flushes the register.