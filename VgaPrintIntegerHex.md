# VgaPrintIntegerHex fucntion
## Description
Prints an integer in hexadecimal format at current cursor position
## Syntax
```c
void VgaPrintIntegerHex(int integer);
```
## Parameters
> integer

The integer to print
## Return Value
N/A
## Notes
If an integer is printed off screen, it will write to invalid memory, possibly corrupting kernel code. \
All integers are printed with 8 digits and prefixed with "0x"