# HalAddGDTDesc Function
## Description
This function adds a GDT descriptor structure to the system GDT

## Syntax
```c
status HalAddGDTDesc(dword index, 
                     gdt_descriptor descriptor
);
```

## Parameters
> index

Specifies at which index in the GDT the descriptor is placed
***
> descriptor

A valid `gdt_descriptor` struct generated from calling [HalGenerateGDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalGenerateGDTDesc)

## Return Value

This function returns a SOARE Status code.
A zero return value means the function was successful while a nonzero return value indicates the function failed