# Neural Networks

This section is describing the different types of neural networks, that are used with the AI-on-the-edge approach and gives an introduction on how and where to use them. 

There are **two types of input**:

* digits with rolling number (top town)

* analog pointers (clockwise rotating pointer) 

There are two types of neural networks:

* *classification networks* with discrete output neurons for each result class:
  * 11 classes for digits (0, 1, ... 8, 9 + "Not-A-Number")
  * 100 classes for digits or analog pointers (0.1, 0.2, 0.3, ... , 9.7, 9.8, 9.9)
* *continuous output networks* with a continuous output in the interval [0, 10[

The firmware can detect by the output structure, which kind of network to choose.



### Naming convention

|                                                       | Classification<br />11 classes<br />0, 1, ... 9 + "N" | Classification<br />100 classes<br />0.0, 0.1, ... 9.9 | Continuous<br />Intervall<br />[0, 10[ |
| ----------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------ | -------------------------------------- |
| **Digits** <br />[[/images/0_arbitrary.jpg]]          | **dig-class11**_XXX.tflite                            | **dig-class100**_XXX.tflite                            | **dig-cont**_XXX.tflite                |
| **Analog Pointers**  <br />[[/images/examp-ana7.jpg]] |                                                       | **ana-class100**_XXX.tflite                            | **ana-cont**_XXX.tflite                |

XXX contains the versioning and a parameter for different sizes with the following naming:

XXX = versioning_sY

* versioning = version or in newer networks the training data

* Y = Neural network size (typically s1, s2, ..., s4). Whereas s1 is the maximum sized neural network and s4 is the smallest.

Optional the naming ends with an "_q" to signal, that the tflite file has been quantized (size reduction with minimum accuracy loss).

Example: `dig-class11_1410_s2_q.tflite`

* Classification network for digits with 11 classes (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, N)
* Version 1410 = 14.1.0
* s2 = Size 2 (Medium)
* q = Quantized Version







_______________________________________________________

# !!! WORK IN PROGRESS !!!





## 1. Analog Pointer

This is to transfer the direction of a pointer into a continuous number between 0 and 1, whereas 0 (=1) is the upwards position (12 o'clock), 0.25 corresponds to the 3 o'clock positions and so on. This network is a envolop for all different types of pointers. Currently there are no dedicated network trainings for specific types of pointers.

#### Type Naming

* ana...  

#### Input

* 32 x 32 RGB images

#### Output

* 2 neurons with output in range [-1, 1] - representing a sinus / cosinus encoding of the angle
* needs to be converted to angle with arctan-hyperbolicus function

#### Types of counters trained:

|                            |                            |                            |                            |
| -------------------------- | -------------------------- | -------------------------- | -------------------------- |
| [[/images/examp-ana1.jpg]] | [[/images/examp-ana2.jpg]] | [[/images/examp-ana3.jpg]] | [[/images/examp-ana4.jpg]] |
| [[/images/examp-ana5.jpg]] | [[/images/examp-ana6.jpg]] | [[/images/examp-ana7.jpg]] |                            |

#### Training data needs

* Quadratic images, minimum size: 32x32 pixel
* Typically 100 - 200 images with a resultion of 1/100 of the full rotation (every 0.01 value or 3.6°)

* Naming: x.y_ARBITRARY.jpg, where x.y = value 0.0 ... 9.9



## 2. Digits

The digit type is a classical classification network, with 11 classes representing the numbers 0, 1, ... 9 and the special class "N". It is trained for the rolling ring of gas and electric meters. As there is sometime a status between two images, the special class "N" is  is representing Not-A-Number for the case, that the image cannot be uniquele classified to one number e.g. because it is between two digits.

#### Type Naming

* dig...  

#### Input

* 20 x 32 RGB images

#### Output

* 11 neurons for image classification (last layer normalized to 1)
  * Neuron 0 to 9 represent the corresponding numbers "0" to "9"
  * Neron 10 represent the "Not-A-Number" class, telling, that the image is not uniquely classified


#### Types of counters trained:

|                            |                            |                            |                            |
| -------------------------- | -------------------------- | -------------------------- | -------------------------- |
| [[/images/examp-dig1.jpg]] | [[/images/examp-dig2.jpg]] | [[/images/examp-dig3.jpg]] | [[/images/examp-dig4.jpg]] |
| [[/images/examp-dig5.jpg]] | [[/images/examp-dig6.jpg]] | [[/images/examp-dig7.jpg]] | [[/images/examp-dig8.jpg]] |
| [[/images/examp-dig9.jpg]] | [[/images/examp-dig10.jpg]] | [[/images/examp-dig11.jpg]] | [[/images/examp-dig12.jpg]] |
| [[/images/examp-dig13.jpg]] |  |  |  |


#### Training data needs

* RGB images, with minimum size: 20x32 pixel
* Typically 10 - 20 images (1-2 for each digit and an arbitrary number for the "N" class

* Naming: x_ARBITRARY.jpg, where x = value 0 ... 9 + N



## 3. Hybrid Digits

This type of network tries to overcome the problem, that there are intermediate values, when a rolling digit is between two numbers. Previous this was the "N" class. In this network type, there are only 10 output neurons, representing the numbers 0 to 9. Out of the individual values an intermediate value of between two numbers can be calculated, representing e.g. 0.5.

#### Type Naming

* dhy...  

#### Input

* 20 x 32 RGB images

#### Output

* 10 neurons for image classification (last layer normalized to 1)
  * Neuron 0 to 9 represent the corresponding numbers "0" to "9"


#### Types of counters trained:

|      |      |      |      |
| ---- | ---- | ---- | ---- |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |
|      |      |      |      |


#### Training data needs

* tbd
