## Systematic Approach to Learning Robot Programming with ROS by Wyatt Newman

Try to be familiar with baxter and object grapper. CUHK students should have free access to oreilly learning resource.

***

[Chapter 14 Arm Control with Baxter Simulator](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch14.xhtml#chapter14)

### 14.1 RUNNING BAXTER SIMULATOR
```
roslaunch baxter_gazebo baxter_world.launch
rosrun baxter_tools enable_robot.py -e
rosrun baxter_tools tuck_arms.py -t
rosrun baxter_tools tuck_arms.py -u
rosrun baxter_examples joint_velocity_wobbler.py
```
### 14.2 BAXTER JOINTS AND TOPICS
```
rostopic info /robot/joint_states
rosmsg show sensor_msgs/JointState
rostopic hz /robot/joint_states
rostopic echo /robot/joint_states
rosrun tf tf_echo torso right_hand
```

### 14.3 BAXTER’S GRIPPERS
[Usage of gripper in C++](https://github.com/rojas70/learning_ros_noetic/blob/main/Part_5/baxter/simple_baxter_gripper_interface/src/baxter_gripper_lib_test_main.cpp)

[Usage of Gripper Service](https://github.com/rojas70/learning_ros_noetic/tree/main/Part_5/generic_gripper_services)

### 14.4 HEAD PAN CONTROL
not working. no response?
```
rosrun baxter_head_pan baxter_head_pan
```
***

[Chapter 15 An Object-Grabber Package](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch15.xhtml#chapter15)

### 15.5 EXAMPLE OBJECT-GRABBER ACTION CLIENT

* Spawn the table and block
```
roslaunch exmpl_models add_table_and_block.launch
```

* Reset state
```
rosrun example_gazebo_set_state reset_block_state
```

### With camera
[Chapter 16 PerceptionBased Manipulation](https://learning.oreilly.com/library/view/a-systematic-approach/9781498777872/xhtml/ch16.xhtml#chapter16)