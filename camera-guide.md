### Choose the camera driver 

Our camera implementation uses both the [Processing Video Library](https://www.processing.org/reference/libraries/video/) and the video libraries from [JavaCV](https://github.com/bytedeco/javacv). It means that virtually any kind of webcam is supported, on Windows, Linux and OSX. 

* OpenCV : Most cameras, prefer this. 
* Processing : Most cameras, if OpenCV fails. 
* OpenKinect : Kinect Xbox 360 support (color and depth). 
* FlyCapture  : Point grey cameras. 

### Choose the camera ID 

* OpenCV : number of the camera (0, 1, 2...) 
* Processing : name of the camera (*/dev/video0* (or video1, or video2...) on linux, name from the [capture example](https://processing.org/reference/libraries/video/Capture.html) such as *Integrated Webcam*.
* OpenKinect : number of the camera (0, 1, 2...) 
* FlyCapture  : number of the camera (0, 1, 2...) 
