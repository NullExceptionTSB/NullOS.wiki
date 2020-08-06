# VgaPutCharacter fucntion
## Description
Puts a character at specified coordinates on the screen
## Syntax
```c
void VgaPutCharacter(char character, 
                     char character_attributes, 
                     dword x, 
                     dword y
);
```
## Parameters
> character

The character to be put on screen
***
> character_attributes

The character attribute byte to be used. If 0 is used, the default attribute byte is used
***
> x

The X coordinate on screen
***
> y

The Y coordinate on screen
***
## Return Value
N/A
## Notes
Currently there is no boundary checking in place, meaning that this function can be used to write to invalid memory.