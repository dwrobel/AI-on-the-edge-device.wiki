## WLan

The access to the Wlan is configured in the "wlan.ini" directly on the root directory of the sd-card. Just insert the corresponding SSID and password before the startup of the ESP32.

After power on the connection status is indicated by 3x blinking of the red onboard LED.

WLan-Status indication:
* fast blinkik (< 1 second): connection still pending
* slow blinking (1 second on/off): WLan connection established

It is normal, that at first one or two times a pending connection is indicated

## Configuration for Image recognition

Details on the image recognition flow can be found in the other project here: https://github.com/jomjol/water-meter-system-complete/blob/master/images/Alignment_procedure_draft.pdf

As here the ini-file parsing needed to be simplified, a slightly different syntax compared to the docker version was necessary. A detailed explantion will be given in a further version. For the beginning a very brief overview will be given below.
**Attention**: the exact spelling, including captial letters is important for a error free usage.
The image processing is done in the order of the different process steps, which are the following:

### [MakeImage]
```
[MakeImage]
LogImageLocation = /log/source
WaitBeforeTakingPicture=5
ImageQuality = 5
ImageSize = VGA
```


| Parameter        | Meaning           | Options/Examples        |
| ------------- | ------------- | ------------- |
| LogImageLocation | location for storing a copy of the image |  |
| WaitBeforeTakingPicture| waiting time between switch on the flash-light and taking the image in seconds |   |
| ImageQuality | Input image jpg-compression quality 0 (best) to 100 (lowest) |   |
| ImageSize | Input Image Size from Camera | VGA, XGA, SVGA, ... (see OV2640)   |



### [Alignment]
```
[Alignment]
InitalRotate=180
/config/ref0.jpg 98, 257
/config/ref1.jpg 449, 116
SearchFieldX = 20
SearchFieldY = 20
```

| Parameter        | Meaning           | Options/Examples        |
| ------------- | ------------- | ------------- |
| InitalRotate| Initial rotation of image before alignment in degree (1...359) |  |
| /config/refx.jpg 98, 257| Link to reference image and corresponding target coordinates | file link is relative to sd-card root  |
| SearchFieldX/Y | Search field size in X/Y for finding the reference images [pixel] |   |

Other than in the docker version, here only 2 alignment pictures are used. Therefore only a rotation and shifting can be compensated. As the alignment is one of the most computing time using part, the search field needs to be limited. The calculation time goes quadratic with the search field size.





