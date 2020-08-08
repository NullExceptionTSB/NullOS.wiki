# NklKernelPanic fucntion
## Description
Triggers a kernel panic and halts the system.
## Syntax
```c
void NklKernelPanic(dword arg1, 
                    dword arg2, 
                    dword arg3, 
                    dword arg4, 
                    kernelpanic reason
);
```
## Parameters
> arg1

The first attribute
***
> arg2

The second attribute
***
> arg3

The third attribute
***
> arg4

The fourth attribute
***
> reason

A valid [kernelpanic code](https://github.com/NullExceptionTSB/NullOS/wiki/kernelpanic-Codes)
## Return Value
N/A
## Notes
The register dump is supposed to approximate the register state before the function was called.