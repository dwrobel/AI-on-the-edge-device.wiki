## WLan

The access to the Wlan is configured in the "wlan.ini" directly on the root directory of the sd-card. Just insert the corresponding SSID and password before the startup of the ESP32.

After power on the connection status is indicated by 3x blinking of the red onboard LED.

WLan-Status indication:
* fast blinkik (< 1 second): connection still pending
* slow blinking (1 second on/off): WLan connection established

It is normal, that at first one or two times a pending connection is indicated

## Configuration for Image recognition

Details on the image recognition flow can be found in the other project here: https://github.com/jomjol/water-meter-system-complete/blob/master/images/Alignment_procedure_draft.pdf

The ```config.ini``` here has the same functionality and options, but a slightly different syntax due to a own written ini-parser is used.
**Attention**: the exact spelling, including capital letters is important.

The principle is very simple and can most easily be described as a flow of processing steps. Each step has a dedicated parameter description in the ``config.ini``, which is indicated by brackets ```[name_of_step]```. The steps are processed in the order written in the config file. That means, that you first have to describe the image taking, then the aligning and cutting and only after that you can start to config a neural network. The last step is the post processing.



##  Processing steps - Overview

In the following you get a short overview over the availalbe steps. This order is also the suggested order for the processing flow. Single steps can be left out, if not needed (e.g. omit the analog part, if only digits are present)

#### 1. ``[MakeImage]``

* This steps parametrizes the taking of the image by the ESP32-CAM. Size, quality and storage for logging and debugging can be set.

#### 2. ``[Alignment]``
* Image preprocessing, including image alignment with reference images

#### 3. ``[Digits]``

* Neural network evaluation of a image for digits. The neural network is defined by a tflite formated file and the output is a number betwenn 0 .. 9 or NaN (if image is not unique enough)



[Analog]

[PostProcessing]

[AutoTimer]

[Ende]

in the order, that is written in the 



As here the ini-file parsing needed to be simplified, a slightly different syntax compared to the docker version was necessary. A detailed explanation will be given in a further version. For the beginning a very brief overview will be given below.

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

### [Digits]
```
[Digits]
Model=/config/digits.tfl
ModelInputSize 20, 32
LogImageLocation = /log/digit
digit1, 291, 97, 37, 67
digit2, 344, 97, 37, 67
digit3, 394, 97, 37, 67
```


| Parameter        | Meaning           | Options/Examples        |
| ------------- | ------------- | ------------- |
| Model | Link to the CNN-tflite file used for AI-image recognition |  |
| ModelInputSize  | Image input size for the CNN-Network [pixel] | needed to resize the ROI to the input size  |
| LogImageLocation | storage location for the recognized images, including the CNN-results in the file name/location |   |
| digitx| ROI for the corresponding digit in the aligned image |   |


### [Analog]
[Analog]
Model=/config/analog.tfl
ModelInputSize 32, 32
LogImageLocation = /log/analog
analog1, 433, 207, 99, 99
analog2, 378, 313, 99, 99
analog3, 280, 356, 99, 99
analog4, 149, 313, 99, 99

Same as for [digit], here only for the analog pointers

### [PostProcessing]
```
[PostProcessing]
PreValueUse = True
PreValueAgeStartup = 30
AllowNegativeRates = False
MaxRateValue = 0.1
ErrorMessage = True
```

Here the post processing and consistency check for the readout can be adjusted

| Parameter        | Meaning           | Options/Examples        |
| ------------- | ------------- | ------------- |
| PreValueUse | Use the previous value for consistency check and substitution for NaN (True / False) |  |
| PreValueAgeStartup | Max age of PreValue after a reboot (downtime) |  |
| AllowNegativeRates | Allow decrease of the readout value |  |
| MaxRateValue | Maximum chance rate from one to the next readout |  |
| ErrorMessage | Show errormessages  |  |


### [AutoTimer]
```
[AutoTimer]
AutoStart= true
Intervall = 4.85
```
This paragraph is used to automatically trigger the periodic automated readout.



| Parameter | Meaning                                         | Options/Examples                                             |
| --------- | ----------------------------------------------- | ------------------------------------------------------------ |
| AutoStart | Automatically trigger the readout after startup |                                                              |
| Intervall | Readout intervall in minutes                    | Values smaller than 2 minutes do not make sense, as this is the time for one detection |



### [Ende]

No function, just to mark, that the config is done!