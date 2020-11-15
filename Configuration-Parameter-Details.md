# Configuration Parameter Details

### [MakeImage]

```
[MakeImage]
LogImageLocation = /log/source
LogfileRetentionInDays = 2
WaitBeforeTakingPicture=5
ImageQuality = 5
ImageSize = VGA
```


| Parameter               | Meaning                                                      | Options/Examples                 |
| ----------------------- | ------------------------------------------------------------ | -------------------------------- |
| LogImageLocation        | location for storing a copy of the image                     |                                  |
| WaitBeforeTakingPicture | waiting time between switch on the flash-light and taking the image in seconds |                                  |
| ImageQuality            | Input image jpg-compression quality 0 (best) to 100 (lowest) |                                  |
| ImageSize               | Input Image Size from Camera                                 | VGA, XGA, SVGA, ... (see OV2640) |
| LogfileRetentionInDays  | Number of days, for which the log files should be stored     | 0 = keep forever                 |



### [Alignment]

```
[Alignment]
InitialMirror = True
InitialRotate = 180
/config/ref0.jpg 98, 257
/config/ref1.jpg 449, 116
SearchFieldX = 20
SearchFieldY = 20
```

| Parameter                | Meaning                                                      | Options/Examples                      |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------- |
| InitialMirror            | Option for initially mirroring the image on the original x-axis | (optional parameter)                  |
| InitialRotate            | Initial rotation of image before alignment in degree (1...359) | (optional parameter)                  |
| /config/refx.jpg 98, 257 | Link to reference image and corresponding target coordinates | file link is relative to sd-card root |
| SearchFieldX/Y           | Search field size in X/Y for finding the reference images [pixel] |                                       |
| LogfileRetentionInDays   | Number of days, for which the log files should be stored     | 0 = keep forever                      |

Other than in the docker version, here only 2 alignment pictures are used. Therefore only a rotation and shifting can be compensated. As the alignment is one of the most computing time using part, the search field needs to be limited. The calculation time goes quadratic with the search field size.

### [Digits]

```
[Digits]
Model=/config/digits.tfl
ModelInputSize 20, 32
LogImageLocation = /log/digit
LogfileRetentionInDays = 2
digit1, 291, 97, 37, 67
digit2, 344, 97, 37, 67
digit3, 394, 97, 37, 67
```


| Parameter              | Meaning                                                      | Options/Examples                           |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------ |
| Model                  | Link to the CNN-tflite file used for AI-image recognition    |                                            |
| ModelInputSize         | Image input size for the CNN-Network [pixel]                 | needed to resize the ROI to the input size |
| LogImageLocation       | storage location for the recognized images, including the CNN-results in the file name/location |                                            |
| digitx                 | ROI for the corresponding digit in the aligned image         |                                            |
| LogfileRetentionInDays | Number of days, for which the log files should be stored     | 0 = keep forever                           |


### [Analog]

```
[Analog]
Model=/config/analog.tfl
ModelInputSize 32, 32
LogImageLocation = /log/analog
LogfileRetentionInDays = 2
analog1, 433, 207, 99, 99
analog2, 378, 313, 99, 99
analog3, 280, 356, 99, 99
analog4, 149, 313, 99, 99
```

Same as for [digit], here only for the analog pointers

### [PostProcessing]

```
[PostProcessing]
PreValueUse = True
PreValueAgeStartup = 30
AllowNegativeRates = False
MaxRateValue = 0.1
ErrorMessage = True
DecimalShift = 1
```

Here the post processing and consistency check for the readout can be adjusted

| Parameter          | Meaning                                                      | Options/Examples                                             |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| PreValueUse        | Use the previous value for consistency check and substitution for NaN (True / False) |                                                              |
| PreValueAgeStartup | Max age of PreValue after a reboot (downtime)                |                                                              |
| AllowNegativeRates | Allow decrease of the readout value                          |                                                              |
| MaxRateValue       | Maximum chance rate from one to the next readout             |                                                              |
| ErrorMessage       | Show error messages                                          |                                                              |
| DecimalShift       | Shifting of the decimal separator from the default position between digital and analog. | DecimalShift = 2: 123.456 --> 12345.6<br />DecimalShift = -1: 123.456 --> 12.3456<br/> |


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
| Intervall | Readout interval in minutes                     | Values smaller than 2 minutes do not make sense, as this is the time for one detection |

### [Debug]

```
[Debug]
Logfile = true
LogfileRetentionInDays = 2
```

This paragraph is used to switch on an extended logging. It is optional and by default only a minimum logging is enabled.
**Attention:** in case of extended logging the size of the log file (`/log.txt`, `/alignment.txt`) might increase rapidly, therefore manually deletion from time to time is recommended



| Parameter              | Meaning                                                  | Options/Examples               |
| ---------------------- | -------------------------------------------------------- | ------------------------------ |
| Logfile                | Turn on (true) or off (false) the extended logging       | parameter and section optional |
| LogfileRetentionInDays | Number of days, for which the log files should be stored | 0 = keep forever               |




### [Ende]

No function, just to mark, that the config is done!