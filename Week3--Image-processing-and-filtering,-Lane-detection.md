We will be using OpenCV image processing libraries for lane detection in this tutorial.

### 1. Install OpenCV in ROS

The following packages are required to be installed to complete this tutorial. Install them according to your  ROS version. The example below is for ROS Kinetic.

`sudo apt-get install ros-kinetic-cv-bridge`
 
`sudo apt-get install ros-kinetic-image-view`

### 2. Create a  ROS Package
We are going to create a ROS python package for this tutorial. Inside the `YOUR_CATKIN_WS/src` create the following package with associated dependencies.

`catkin_create_pkg my_cv_tutorial sensor_msgs cv_bridge rospy std_msgs`

* all ROS packages depend on `rospy`
    *  we'll use `cv_bridge` to convert between ROS's standard Image message and OpenCV's Image object
    * `cv_bridge` also automatically brings in dependencies on the relevant OpenCV modules

Create a python module for this package:
    ```bash
    cd detect_pump
    mkdir nodes
    ```
    

