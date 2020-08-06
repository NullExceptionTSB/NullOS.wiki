This page covers the kernel's VGA functionality. Kernel VGA is currently a part of the main executable, but as with HAL, it will probably be split into it's own module/driver when a PE loader is implemented

Kernel VGA is responsible for providing video functionality to the kernel for debugging purpouses

# API DOCUMENTATION
## Functions
* [VgaPutCharacter](https://github.com/NullExceptionTSB/NullOS/wiki/VgaPutCharacter)
* [VgaSetCursorPos](https://github.com/NullExceptionTSB/NullOS/wiki/VgaSetCursorPos)
* [VgaClearScreen](https://github.com/NullExceptionTSB/NullOS/wiki/VgaClearScreen)
* [VgaPrintChar](https://github.com/NullExceptionTSB/NullOS/wiki/VgaPrintChar)
* [VgaPrintString](https://github.com/NullExceptionTSB/NullOS/wiki/VgaPrintString)
* [VgaSetGlobalAttributes](https://github.com/NullExceptionTSB/NullOS/wiki/VgaSetGlobalAttributes)
* [VgaPrintIntegerDec](https://github.com/NullExceptionTSB/NullOS/wiki/VgaPrintIntegerDec)
* [VgaPrintIntegerHex](https://github.com/NullExceptionTSB/NullOS/wiki/VgaPrintIntegerHex)