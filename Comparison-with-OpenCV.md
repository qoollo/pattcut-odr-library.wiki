This library solves the same problem as an OpenCV object detection module.

Here are the reasons why PattCut library might be preferable:

1. It is a part of PattCut service (http://pattcut.com/)
2. It is faster than OpenCV object detection
3. It can detect and classify multiple patterns in one pass
4. It can be used for recognition tasks as well
5. It solves one particular task in the best way. So you don't need to link with a large and heavy OpenCV library


### Time comparison
Test was performed on image with single face and with size 2282x1283 pixels.
Classifier: 'haarcascade_frontalface_default.xml'.
CPU: Core i5-5287U (2.9GHz), 2 core + 2 HT.


|              | OpenCV multi-thread | OpenCV single-thread | PattCut    |
|--------------|---------------------|----------------------|------------|
|Same params   | 359ms | 761ms | 187ms |
|Same accuracy | 359ms | 761ms | 364ms |


### Throughput comparison
Test was performed on image with single face and with size 571x321 pixels.
Classifier: 'haarcascade_frontalface_default.xml'.
CPU: Core i5-5287U (2.9GHz), 2 core + 2 HT.

|              | OpenCV  | PattCut    |
|--------------|---------|------------|
|Same params   | 32.92 images/second/core | 100.715 images/second/core |
|Same accuracy | 32.92 images/second/core | 53.436 images/second/core  |
