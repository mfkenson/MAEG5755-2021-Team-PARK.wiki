### Getting Started
https://ros-planning.github.io/moveit_tutorials/doc/hand_eye_calibration/hand_eye_calibration_tutorial.html

* This repository contains a set of moveit collections [link](https://github.com/mfkenson/MAEG5755-2021-Team-PARK/tree/main/park_moveit) including hand_eye_calibration plugin.
* Therefore after a successful catkin_make and sourcing the workspace, the panel is available in rviz.


### Use it with Baxter

First we have to launch the baxter as we did before. Then in rviz add the hand_eye_calibration panel and set the corresponding topics.

......
......
......


Install them otherwise rviz would keep complaining solver failed to return....[Ref](https://github.com/ros-planning/moveit_calibration/pull/21#issuecomment-843245022)
Install them from apt
```
sudo apt install ros-noetic-handeye ros-noetic-baldor
```
or use the one in this repo.