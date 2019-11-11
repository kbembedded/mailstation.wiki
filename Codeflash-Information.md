# Codeflash
The main Mailstation firmware is housed in the Codeflash. A 1 MiB CMOS flash device, part number `29F080A-90PFTN`. This part appears to have been manufactured by different vendors. Either as a commonly produced IP or sold from vendor to vendor. It is rated at 100,000 erase cycles per 64 KiB sector.

It is a 48 pin TSOP device (however only 40 of the pins are used). It can be dumped by most ROM programmers by mounting the chip offset.

An interesting note is that the "standard" `M29F080A` device has a device code of `0x20F1` whereas the part used on the Mailstation reads `0x04D5`. On the Mailstation DET1 devices, it has been observed that the bottom four pins (23, 24, 25, and 26) go to test pads on the PCB. These should be no connect and it is unknown why there are testpads used.

The datasheet for this part can be found [here (hosted on this wiki)](datasheets/29F080A-90PFTN_Codeflash.pdf).
