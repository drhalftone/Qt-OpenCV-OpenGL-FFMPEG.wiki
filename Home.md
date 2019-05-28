Welcome to the Qt-OpenCV-OpenGL wiki! This is a Qt application that displays live video from your webcam, and applies various video processing routines, namely OpenCV filters. However, unlike OpenCV which is CUDA centric, this project makes use of OpenGL shaders to replace as much of the CPU-based OpenCV filters. Users should see this project as a teaching tool for building their own filters.

Here is an example of display raw video:

Images/ScreenShot01.jpg

Here is an example of Harris feature detection:



Here is an example of Sobel edge detection:


Here is an example of facial feature tracking:


Here is an example of randomly swapping pixels around (please note this takes a long time to launch):

