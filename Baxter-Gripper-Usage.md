### Python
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