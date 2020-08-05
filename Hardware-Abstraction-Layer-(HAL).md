This page covers the HAL and its API. The HAL is currently a part of the kernel executable, however it will have its own module once I finish the PE loader.

The HAL is responsible for abstracting x86 features, like the GDT/IDT or keyboard controler. It also abstracts a lot of Assembly instructions that are not avalible in C, such as PMIO or modifying control registers.


# API DOCUMENTATION
## Functions
### Main HAL functions
* [HalInit](https://github.com/NullExceptionTSB/NullOS/wiki/HalInit)
* [HalGenerateGDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalGenerateGDTDesc)
* [HalGenerateIDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalGenerateIDTDesc)
* [HalAddGDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalAddGDTDesc)
* [HalAddIDTDesc](https://github.com/NullExceptionTSB/NullOS/wiki/HalAddIDTDesc)
* [HalInstallInterruptHandler](https://github.com/NullExceptionTSB/NullOS/wiki/HalInstallInterruptHandler)
* [HalSetPitMask](https://github.com/NullExceptionTSB/NullOS/wiki/HalSetPitMask)
### HAL Assembly Abstraction functions
* [HalaSendInterrupt](https://github.com/NullExceptionTSB/NullOS/wiki/HalaSendInterrupt)
* [HalaHalt](https://github.com/NullExceptionTSB/NullOS/wiki/HalaHalt)
* [HalaClearIntFlag](https://github.com/NullExceptionTSB/NullOS/wiki/HalaClearIntFlag)
* [HalaSetIntFlag](https://github.com/NullExceptionTSB/NullOS/wiki/HalaSetIntFlag)
* [HalaLoadGDT](https://github.com/NullExceptionTSB/NullOS/wiki/HalaLoadGDT)
* [HalaLoadIDT](https://github.com/NullExceptionTSB/NullOS/wiki/HalaLoadIDT)
* [HalaOutputPortByte](https://github.com/NullExceptionTSB/NullOS/wiki/HalaOutputPortByte)
* [HalaOutputPortWord](https://github.com/NullExceptionTSB/NullOS/wiki/HalaOutputPortWord)
* [HalaOutputPortDword](https://github.com/NullExceptionTSB/NullOS/wiki/HalaOutputPortDword)
* [HalaInputPortByte](https://github.com/NullExceptionTSB/NullOS/wiki/HalaInputPortByte)
* [HalaInputPortWord](https://github.com/NullExceptionTSB/NullOS/wiki/HalaInputPortWord)
* [HalaInputPortDword](https://github.com/NullExceptionTSB/NullOS/wiki/HalaInputPortDword)



