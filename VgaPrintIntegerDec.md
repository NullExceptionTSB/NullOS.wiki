# VgaPrintIntegerDec fucntion
## Description
Prints an integer in decimal format at current cursor position
## Syntax
```c
void VgaPrintIntegerDec(int integer, 
                        boolean isSigned
);
```
## Parameters
> integer

The integer to print
***
> isSigned

Specifies if you want to treat the integer as an unsigned or signed integer
## Return Value
N/A
## Notes
If an integer is printed off screen, it will write to invalid memory, possibly corrupting kernel code.