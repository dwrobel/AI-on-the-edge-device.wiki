# Installation

The installation depends on different steps:

Hardware
The hardware used is a ESP32-CAM module with an OV2640 camera module attached, a SD-Card slot and 4 MB of additional PSIRAM. It can be easly found on the typcial internet stores, searching for ESP32-CAM for less than 5 EUR.

For the first firmware flashing a USB -> UART board is needed. Later version can be flashed with OTA over the WLAN.

Firmware flashing

The flashing of the firmware can be done  with the "Flash Download Tool" from espressif, that can found [here](https://www.espressif.com/en/support/download/other-tools) 

The firmware for the ESP32 consists of 3 parts:
* bootloader.bin
* partitiontable.bin
* firmware.bin

They need to be downloaded an flashed on a freshly erased ESP32-CAM with the following configuration:


Alternatively it can be directly flashed from the development environment - here PlatformIO. But this is rather for expierenced users, as the whole development chain needs to be installed for compilation.

Configuration