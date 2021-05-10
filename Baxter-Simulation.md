Note that orignal world path:

`learning_ros_external_pkgs_noetic/baxter_simulator/baxter_gazebo/worlds/baxter.world`
`learning_ros_external_pkgs_noetic/baxter_simulator/baxter_gazebo/launch/baxter_world.launch`

[![IMAGE ALT TEXT](http://img.youtube.com/vi/Z1mV0vKIK90/0.jpg)](http://www.youtube.com/watch?v=Z1mV0vKIK90 "Minimal Pick and Place Example")

### PARK Gazebo
Terminal 1
```
sw && roslaunch gazebo_ros empty_world.launch
```
Terminal 2
```
sw && roslaunch park_gazebo baxter_on_pedestal_w_realsense.launch
```
Terminal 3
```
baxter_home && sw && rviz -d src/team-park/park_simulation/park_gazebo/park.rviz
```

prepose...?
```
rosrun baxter_tools enable_robot.py -e
roslaunch baxter_launch_files baxter_object_grabber_nodes.launch
```
prepare the table and toy blocks
```
roslaunch exmpl_models add_table_and_block.launch
roslaunch exmpl_models add_table.launch #optional
roslaunch park_gazebo add_toy_blocks.launch  #optional
```


### moveit
```
roslaunch baxter_moveit_tutorial moveit_init.launch
```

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