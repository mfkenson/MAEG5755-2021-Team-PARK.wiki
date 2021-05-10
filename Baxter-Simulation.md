Note that orignal world path:

`learning_ros_external_pkgs_noetic/baxter_simulator/baxter_gazebo/worlds/baxter.world`
`learning_ros_external_pkgs_noetic/baxter_simulator/baxter_gazebo/launch/baxter_world.launch`

[![IMAGE ALT TEXT](http://img.youtube.com/vi/Z1mV0vKIK90/0.jpg)](http://www.youtube.com/watch?v=Z1mV0vKIK90 "Minimal Pick and Place Example")

### Camera topic
```
/d435/color/image_raw
/d435/depth/image_raw
```
### saving an image from the depth topic
```
mkdir -p ~/Desktop/depth_images
cd ~/Desktop/depth_images
rosrun image_view image_saver image:=/d435/depth/image_raw _encoding:=16UC1 _filename_format:="image%04i.png"
```