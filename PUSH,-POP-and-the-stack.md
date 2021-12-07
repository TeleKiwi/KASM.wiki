KASM has a stack, like many other programming languages. The stack is one type of data structure, with the other being the heap. The heap is not planned for KASM, however.

The stack has a set size limit of 256. Trying to add any more data to a full stack will result in a error. Similarly, trying to remove data from the stack while it's empty will also result in an error.

The two commands for stack manipulation are;

`PUSH [inp] -> stack += inp;`

`POP -> stack -= stack[0];`

or, in clearer terms;

PUSH adds the provided operand to the top of the stack.

POP removes the top element from the stack and **discards it.**