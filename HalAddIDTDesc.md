# HalAddIDTDesc Function
## Description
This function adds an IDT descriptor structure to the system IDT

## Syntax
```c
status HalAddIDTDesc(dword index, 
                     idt_descriptor descriptor
);
```

## Parameters
> index

Specifies at which index in the IDT the descriptor is placed (Also the interrupt number it handles, eg. index 0 would handle "int 0")
***
> descriptor

A valid `idt_descriptor` struct generated from calling [HalGenerateIDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalGenerateIDTDesc)

## Return Value

This function returns a SOARE Status code.
A zero return value means the function was successful while a nonzero return value indicates the function failed