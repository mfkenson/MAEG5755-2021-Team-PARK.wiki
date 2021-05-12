### baxter_interface

Open/Close gripper
```
#!/usr/bin/env python
import rospy
import baxter_interface
import time
rospy.init_node('park_gripper_test', anonymous=True)
leftgripper = baxter_interface.Gripper('left')
leftgripper.open()
time.sleep(5)
leftgripper.close()
time.sleep(5)
leftgripper.open()
```

enable robot
```
import baxter_interface
from baxter_interface import CHECK_VERSION
rs = baxter_interface.RobotEnable(CHECK_VERSION)
rs.enable()
rs.disable()
rs.reset()
rs.stop()
rs.state()

```

### Moveit commander
Get gripper pose
```
import rospy
import moveit_commander

joint_state_topic = ['joint_states:=/robot/joint_states']
moveit_commander.roscpp_initialize(joint_state_topic)
rospy.init_node('get_baxter_pose', anonymous=True)

robot = moveit_commander.RobotCommander()
group = moveit_commander.MoveGroupCommander("both_arms")

left_current_pose = group.get_current_pose(end_effector_link='left_gripper')
right_current_pose = group.get_current_pose(end_effector_link='right_gripper')
print('left_current_pose', left_current_pose)
print('right_current_pose', right_current_pose)
```

### transformPose
```
world_frame = '/world'
camera_frame = '/camera_frame'
listener = tf.TransformListener()
listener.waitForTransform(world_frame, camera_frame, rospy.Time.now(), rospy.Duration(10.0))
...somewhere get the pose relative to camera frame...e.g. dexnet......
pose_world_frame = listener.transformPose('world', pose_camera_frame)
```
