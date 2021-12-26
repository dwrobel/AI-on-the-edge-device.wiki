# ROI Configuration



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

**Thirtly:** Choose the right size of the ROI:

* By purpose there is a border of 20% of the image size around the number itself. This border is shown in the ROI setup image by the inner thinner rectangle. This rectangle should perfect around the number in the case the number is not already starting to rotate to the next position:

[[/images/ROI_drawing.jpg]]

|              | Example 1                         | Example 2                         |
| ------------ | --------------------------------- | --------------------------------- |
| **Okay**     | [[/images/bw_okay.jpg]]           | [[/images/wb_okay.jpg]]           |
| **Not** Okay | [[/images/bw_not_okay_small.jpg]] | [[/images/wb_not_okay_small.jpg]] |
| **Not** Okay | [[/images/bw_not_okay_big.jpg]]   | [[/images/wb_not_okay_big.jpg]]   |


