# Installation

The installation depends on different steps:

## Hardware
The hardware is a ESP32-CAM module with:

* OV2640 camera module

*  SD-Card slot 

* 4 MB of additional PSIRAM. 

It can be easly found on the typcial internet stores, searching for ESP32-CAM for less than 10 EUR.

For first time flashing the firmware a USB -> UART connector is needed. Upgrades than can be flashed with OTA-Updates.

## Firmware flashing

The flashing of the firmware can be done  with the "Flash Download Tool" from espressif, that can found [here](https://www.espressif.com/en/support/download/other-tools) 

The firmware for the ESP32 consists of 3 parts and can be found [here](https://github.com/jomjol/AI-on-the-edge-device/tree/master/firmware).
* bootloader.bin
* partitions.bin
* firmware.bin

Download and extract the Flash tool, after starting choose "Developer Mode", then "ESP32-DownloadTool" and you are in the setup of the flashing tool. Connect the ESP32-CAM with the USB-UART connection and identify the COM-Port. 

**Attention**: if you reflashing the code again, it is strongly recommended to erase the flash memory before flashing the firmware. Especially if you used OTA in between, which might cause remaining information on the flash, to still boot from an old image in the OTA-area, which is not erased by a normal flash.

But your ESP32 in bootloader mode and push start, then it will identify the board and you can configure the bin-configuration according to the following table:

| Filename       | Offset  |
|----------------|--------:|
| bootloader.bin | 0x1000  |
| partitions.bin | 0x8000  |
| firmware.bin   | 0x10000 |

<img src="https://raw.githubusercontent.com/jomjol/ai-on-the-edge-device/master/images/Flash_Settings.png" width="400"> 

Alternatively it can be directly flashed from the development environment - here PlatformIO. But this is rather for experienced users, as the whole development chain needs to be installed for compilation.

## SD-Card
The Program expects a SD-Card installed with certain directory and file structure in order to work properly. For the first setup make a copy of the SD-Card [subdirectory](https://github.com/jomjol/AI-on-the-edge-device/tree/master/sd-card) to the root of the sd-card.