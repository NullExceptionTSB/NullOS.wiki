# HalSetPitMask Function
## Description
This function sets the IMR for the 8259a PIC
## Syntax
```
void HalSetPitMask(byte masterMask, 
                   byte slaveMask
);
```
## Parameters
> masterMask

Mask used for the master 8259a PIC
***
> slaveMask

Mask used for the slave 8259a PIC
## Return Value
N/A
## Notes
The function name is misspelled, it should be "HalSetPicMask"