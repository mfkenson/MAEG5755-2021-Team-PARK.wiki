### Quick Start deep_grasp_demo

[![deep_grasp_demo](http://img.youtube.com/vi/-0mMtBCtRg0/0.jpg)](http://www.youtube.com/watch?v=-0mMtBCtRg0 "deep_grasp_demo Example")

launch gazebo , moveit planning node and rviz
```
roslaunch deep_grasp_task gazebo_pick_place.launch
```
execute task
```
roslaunch moveit_task_constructor_dexnet dexnet_demo.launch load_images:=false
```


***

## Installation

### Python3.6

Under Ubuntu 20.04 Python3.6 is not available by default. [Source](https://askubuntu.com/questions/1231543/problem-with-creating-python-3-6-virtual-environment-on-ubuntu-20-04)

Install python3.6
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.6-dev
```

Install pip for pyton3.6
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python3.6 get-pip.py
```

Usage of that pip
```
python3.6 -m pip install numpy
```

### Specifiying PYTHONPATH in python code (optional,for troubleshooting)
```
import sys
sys.path.insert(0, '/home/developr/.local/lib/python3.6/site-packages/')
sys.path.insert(0, '/usr/local/lib/python3.6/dist-packages/')
sys.path.insert(0, '/usr/lib/python3/dist-packages')
```

### Follow the ~~deep_grasp_demo~~
~~No need the full repo. Just take out the dexnet part.~~
Please use my updated installation script (git commit specified).
Assuming python3.6 installed.
```
cd $HOME/Documents
wget https://raw.githubusercontent.com/mfkenson/MAEG5755-2021-Team-PARK/main/dependencies/install_dexnet_py36.sh
wget https://raw.githubusercontent.com/mfkenson/MAEG5755-2021-Team-PARK/main/dependencies/dexnet_requirements.txt
chmod +x install_dexnet_py36.sh
./install_dexnet_py36.sh cpu
./dexnet_deps/gqcnn/scripts/downloads/models/download_models.sh
```

Verify the installation by simply import in python3.6 shell
```
from perception import BinaryImage, CameraIntrinsics, ColorImage, DepthImage, RgbdImage
from visualization import Visualizer2D as vis

from gqcnn.grasping import (RobustGraspingPolicy,
                            CrossEntropyRobustGraspingPolicy, RgbdImageState,
                            FullyConvolutionalGraspingPolicyParallelJaw,
                            FullyConvolutionalGraspingPolicySuction)
from gqcnn.utils import GripperMode
```
Warning is fine while Error isn’t

### Tensorflow 1 and CUDA, cuDNN (optional)
```
python3.6 -m pip install tensorflow-gpu==1.15
```

Let miniconda fetch the shared lib (so files) for us.
* https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
bash Miniconda3-latest-Linux-x86_64.sh
conda config --set auto_activate_base false
conda install cudatoolkit=10
conda install cudnn=7
```

Update your LD PATH
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/miniconda3/lib/
```

Test your tensorflow gpu by
```
import tensorflow as tf
with tf.device('/gpu:0'):
    a = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[2, 3], name='a')
    b = tf.constant([1.0, 2.0, 3.0, 4.0, 5.0, 6.0], shape=[3, 2], name='b')
    c = tf.matmul(a, b)

with tf.Session() as sess:
    print (sess.run(c))
```