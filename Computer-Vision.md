# Computer Vision

**Computer vision** is an interdisciplinary scientific field that deals with how computers can gain high-level understanding from digital images or videos. Computer vision is a diverse field, and falls in the intersection of three fields-**neuroscience, digital signal processing, and machine learning.**

![Object Detection in action](https://miro.medium.com/max/1400/1*8gmgaAkFdI-9OHY5cA93xQ.png)
# History

Early experiments in computer vision started in the 1950s and it was first put to use commercially to distinguish between typed and handwritten text by the 1970s, today the applications for computer vision have grown exponentially. Computer Vision worked in limited capacities, due to bottlenecks in computation and inefficient algorithms. Recent breakthroughs in Machine Learning, have led to massive growth in this sector, and it is expected that, by 2022, the industry will be worth at least $50 billion.
Computer Vision has had a long history, and has evolved as a field over the years, as newer approaches to solve problems have been developed, which are more efficient computationally, and also generalize better in real-world cases. The entire field can be divided into a few main parts:

 1. Image Classification
 2. Object Detection and Tracking
 3. Image Segmentation
 4. Pose Estimation
 5. Image Captioning
 6. Video Motion Analysis
 7. Image Reconstruction

In order to have a deeper understanding, it is necessary to have an idea about the history and the evolution of this field. stAR lecture series by Ross Girshick at Microsoft Research showcases the state-of-the-art methods in the last 50 years. The link can be found [here.](https://www.youtube.com/watch?v=fbFYdzatOMg)

## Applications of Computer Vision

###  Self-Driving Cars
Computer vision enables self-driving cars to make sense of their surroundings. Cameras capture video from different angles around the car and feed it to computer vision software, which then processes the images in real-time to find the extremities of roads, read traffic signs, detect other cars, objects and pedestrians. The self-driving car can then steer its way on streets and highways, avoid hitting obstacles, and safely drive its passengers to their destination.

###  Face Recognition
Computer vision algorithms detect facial features in images and compare them with databases of face profiles. Consumer devices use facial recognition to authenticate the identities of their owners. Social media apps use facial recognition to detect and tag users. Law enforcement agencies also rely on facial recognition technology to identify criminals in video feeds.

### Healthcare
Computer vision has also been an important part of advances in health-tech. Computer vision algorithms can help automate tasks such as detecting cancerous moles in skin images or finding symptoms in x-ray and MRI scans.

#  OpenCV- An Open Library for Computer Vision

**OpenCV** is a library of functions, meant for scientific and industrial applications in computer vision. It is a highly effective tool, and can be used to solve many of the above mentioned tasks. In this module, we will be learning the basics of OpenCV, and looking at some of its applications.

## Installing OpenCV with Python

To install OpenCV as a python package, we can use pip. Simply type the following command on your terminal:

    pip install opencv-python

If you want to build it from source or install from pre-built binaries, follow the instructions [here.](https://docs.opencv.org/3.4/d2/de6/tutorial_py_setup_in_ubuntu.html)

## Structure of OpenCV

![Structure of OpenCV](https://www.researchgate.net/profile/Aleksandra_Krolak/publication/252458755/figure/fig1/AS:298195692343297@1448106801398/The-basic-structure-of-the-OpenCV-library.png)
We will be focusing on the two main modules, the **Core Module** and the **CV or Image Processing Module**.

### Core Module

Comprises of the core operations at pixel level, like reading and editing pixel values, mathematical operations on images, blending, etc.
The tutorial can be found [here.](https://docs.opencv.org/4.1.0/d7/d16/tutorial_py_table_of_contents_core.html)

### Image Processing Module
Comprises of more complex geometrical and morphological operations, like detecting edges, lines, contours, etc.
The tutorial can be found [here.](https://docs.opencv.org/4.1.0/d2/d96/tutorial_py_table_of_contents_imgproc.html)

### Other Resources:

* [Image processing with Python & Open-CV part-1](https://medium.com/datadriveninvestor/image-processing-using-python-open-cv-part-1-b5e83b5c2398)
* [Image processing with Python & Open-CV part-2](https://medium.com/datadriveninvestor/image-processing-using-python-open-cv-part-2-72f2b75918e7)
* [Face Detection with OpenCV](https://levelup.gitconnected.com/face-detection-with-python-using-opencv-5c27e521c19a)
* [Lane Detection with OpenCV](https://medium.com/@mrhwick/simple-lane-detection-with-opencv-bfeb6ae54ec0)
* [OpenCV tutorials](https://www.youtube.com/playlist?list=PLQVvvaa0QuDdttJXlLtAJxJetJcqmqlQq)


