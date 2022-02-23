# ROI Configuration

General remark:

* You are using a neural network approach, which is trained to fit as much numbers as possible. The accuracy will never be 100%. So if you see once in a while one misreading, this cannot be avoided fully.

Most critical for a correct detection of the numbers is

1. Correct setting of the regions of interest (ROIs) for detection the image
2. Number type is part of the training set

For the second one the need of the developer is needed. How to create new input see below.

_____

#### 1. Correct Setup of ROI

**Firstly:** ensure a sharp image of the camera. **Be sure to adjust the focus the best you can do!**



**Secondly:** ensure a **exact horizontal alignment** of the number via the alignment / reference setup:

| Okay                           | Not Okay                           |
| ------------------------------ | ---------------------------------- |
| [[/images/alignment_okay.jpg]] | [[/images/alignment_not_okay.jpg]] |

**Thirdly:** Choose the right size of the ROI:

* By purpose there is a border of 20% of the image size around the number itself. This border is shown in the ROI setup image by the inner thinner rectangle. This rectangle should perfect around the number in the case the number is not already starting to rotate to the next position:

[[/images/ROI_drawing.jpg]]

|              | Example 1                         | Example 2                         |
| ------------ | --------------------------------- | --------------------------------- |
| **Okay**     | [[/images/bw_okay.jpg]]           | [[/images/wb_okay.jpg]]           |
| **Not** Okay | [[/images/bw_not_okay_small.jpg]] | [[/images/wb_not_okay_small.jpg]] |
| **Not** Okay | [[/images/bw_not_okay_big.jpg]]   | [[/images/wb_not_okay_big.jpg]]   |



If even with a perfect alignment you don't get satisfying results, most probably your numbers are not part of the training data yet.  To get it into see next paragraph.

___

#### 1. Get images into the next training round

The neural network is trained on base of a set of images, that have been collected over time. If you digits are included or at least very similar to included images, the chance is very high that the neural network is working fine for you as well.

Please first test the available neural network file, before asking for update for an update.

The neural network configuration is stored in the TensorFlow Lite format as `filename.tfl` or `filename.tflite` in the `/config` directory. It can be updated by uploading the new file and activating it in the `/config/config.ini` configuration.

In order to incorporate new digits a training set of images is required. The training images needs to be collected in the final setup with the help of the log settings. Enable the logging of the images in the `config.ini`. 
Now wait, until you have an image of each digit of every type on the SD card. Ideally take out the SD card and search for two to three image of each digit (**not more! :-)**). The format can be jpg, bmp or png.

To gather the images please use the internal log mechanism. It can be activated in the configuration:

[[/images/enable_log_image.jpg]]

The expected reading of the image needs to be stored in the first digit of the filename. Wrongly named images need to be corrected with the right number.

| Name            | Image                       |
| --------------- | --------------------------- |
| 0_arbitrary.jpg | [[/images/0_arbitrary.jpg]] |
| 3_arbitrary.jpg | [[/images/3_arbitrary.jpg]] |

This training data can be zipped and send as an issue in the repository.



Please consider the following before uploading. Otherwise the images will be rejected:

* not more than 2-3 images per different type. I'm not going to sort several 10000 image myself (yes, they have been sent to me!!!)
* ensure, that the size of the ROIs are set correctly. This will be handled more strictly from now on, as the increasing type of numbers needs a better quality of training data.
