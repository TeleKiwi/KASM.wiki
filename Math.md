If there's one thing real CPUs are good at, it's math. KASM currently has 3 opcodes that deal with mathmatical operations;

`ADD [reg, val] -> reg += val`

`ADC [reg, val, carry] -> reg += val, reg += carry`

`SUB [reg, val] -> reg -= val`

or more simplified;

ADD adds the input to the selected register.

ADC adds the input to the selected register, then adds the carry input.

SUB subtracts the input from the selected register.

You can do more complicated things, like multiplication and division, by combining these 3 opcodes, along with others.