# Hardware Compatibility

There are different versions especially of the ESP32-CAM module and the camera available. Here is a list of tested versions and results:



#### ESP32 core itself

| Chip Version              | Image | Status   |
| ------------------------- | ----- | -------- |
| ESP32-D0WDQ6 (revision 1) |       | **okay** |



#### PSRAM

| Labeling on PSRAM module                       | Image | Status                    |
| ---------------------------------------------- | ----- | ------------------------- |
| IPUS<br/>IPS640LS0<br/>1815XBGN                |       | **okay**                  |
| AP MEMORY<br/>6404L-3SOR<br/>1040H<br/>110089G |       | **okay**                  |
| ESP PSRAM16M 302020<br/>                       |       | **NOT OK**<br />2MB only! |



#### OV2640 - Camera

| Labeling on Flex-Connector | Image | Status       |
| -------------------------- | ----- | ------------ |
| TY-OV2<br/>640-V2.0        |       | **okay**     |
| DCX-OV2<br/>640-V2         |       | **okay**     |
| DC-26<br/>40-V3            |       | **NOT OKAY** |

