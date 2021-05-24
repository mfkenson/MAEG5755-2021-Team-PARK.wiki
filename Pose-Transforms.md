### Apply Rotation by euler angle
```
import rospy
from geometry_msgs.msg import PoseStamped

import math
import moveit_msgs
import moveit_commander
from moveit_python.geometry import rotate_pose_msg_by_euler_angles
import sys

def fill_goal_message_array(frame_id, position, orientation):
    goal = PoseStamped()
    goal.header.frame_id = frame_id
    goal.header.stamp = rospy.Time.now()
    goal.pose.position.x = position[0]
    goal.pose.position.y = position[1]
    goal.pose.position.z = position[2]
    goal.pose.orientation.x = orientation[0]
    goal.pose.orientation.y = orientation[1]
    goal.pose.orientation.z = orientation[2]
    goal.pose.orientation.w = orientation[3]
    return goal


def main():
  rospy.init_node('demo_pose_rotation', anonymous=True)
  pose_rot_pub = rospy.Publisher('showing_rotated_result', PoseStamped, queue_size=500)
  
  pose_message = fill_goal_message_array('torso',
                                     [0.48307427074961184,0.8086338562618496,-0.02549503816935153],
                                     [0.7158271720941147, -0.32364487130735764, 0.5981541588606658, -0.15829421722184273])

  pose_message.pose = rotate_pose_msg_by_euler_angles(pose_message.pose, 0, -math.pi/2, 0)
  pose_rot_pub.publish(pose_world_frame)
  rospy.wait(10)
  sys.exit(1)
```

### transformPose from one frame to another

```
world_frame = 'torso'
camera_frame = 'd435_color_optical_frame'
listener = tf.TransformListener()
pose_message = fill_goal_message_array(camera_frame,
                                     [0.48307427074961184,0.8086338562618496,-0.02549503816935153],
                                     [0.7158271720941147, -0.32364487130735764, 0.5981541588606658, -0.15829421722184273])

listener.waitForTransform(world_frame, camera_frame, rospy.Time.now(), rospy.Duration(10.0))
pose_world_frame = listener.transformPose(world_frame, pose_message)
print(pose_world_frame)
```