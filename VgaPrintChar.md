# VgaPrintChar fucntion
## Description
Prints character at current cursor position
## Syntax
```c
void VgaPrintChar(char character, 
                  char character_attributes
);
```
## Parameters
> character

Character to print
***
> character_attributes

Character attribute byte to use
## Return Value
N/A
## Notes
If a character is printed off screen, it will write to invalid memory, possibly corrupting kernel code.
Line Feed and Carrige Return characters are not printed but interpreted for their specific function.