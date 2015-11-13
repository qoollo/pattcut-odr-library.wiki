Library has a two separate API for **C** and for **C++**. 
You can find full example here: https://github.com/qoollo/pattcut-odr-library/blob/master/src/RecognitionLibTest/src/main.cpp


Supported classifier types:

1. PattCut classifier format. Sample classifier can be found here: https://github.com/qoollo/pattcut-odr-library/tree/master/classifiers
2. OpenCV Haar cascade classifier. You can found samples here: https://github.com/Itseez/opencv/tree/master/data/haarcascades


Supported Image formats:

1. JPEG
2. PNG
3. BMP

## C API
To use **C API** you should include 'pattcut/PattCutC.h' header.

Example:
```C
char* error_message;

PattCut_RecognitionController ctrl = pattcut_init_controller();
pattcut_load_classifier_from_file(ctrl, "classifier.xml", &error_message);
pattcut_free_error_message(&error_message);

PattCut_RecognitionResult* res = pattcut_perform_recognition_on_image_file(ctrl, "image.jpg", nullptr, 0, -1, -1, -1, -1, &error_message);
if (res != nullptr && res->best_classifier_id > 0)
    printf("Recognized\n");

pattcut_free_error_message(&error_message);
pattcut_free_recognition_results(&res);
pattcut_destroy_controller(&ctrl);
```


## CPP API
To use **C++ API** you should include 'pattcut/PattCutCPP.h' header.

Example:
```C++
auto classifier_id = controller.load_classifier_from_file("classifier.xml");
auto res = controller.perform_recognition("image.jpg");
if (res.best_classifier_id() > 0)
    std::cout << "recognized!" << std::endl;
```