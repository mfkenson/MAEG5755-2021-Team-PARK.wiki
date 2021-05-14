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


***
### Export the depth image from topic as numpy serialized format

commands
```
cd $HOME/5755_ws
rosrun park_demo export_image.py
```

output
```
developr@gx550:~/5755_ws$ rosrun park_demo export_image.py 
[INFO] [1620962505.467703, 0.000000]: wait for topic:
[INFO] [1620962505.468802, 0.000000]: /d435/depth/image_raw
[INFO] [1620962505.505859, 588.558000]: passthrough saved file:
[INFO] [1620962505.506674, 588.559000]: _d435_depth_image_raw.npy
```
### Camera intrinics
file `park_dexnet/config/camera_d435_gazebo.intr`


### Obtain the grasp pose from depth image using dexnet

commands
```
cd $HOME/5755_ws
python3.6 src/team-park/park_demo/park_demo/scripts/obtain_grasp_pose_dexnet.py
```

output
```
..............
..............
..............
CrossEntropyRobustGraspingPolicy INFO     Sampling seed set
CrossEntropyRobustGraspingPolicy INFO     Sampled 129 grasps
CrossEntropyRobustGraspingPolicy INFO     Computing the seed set took 1.299 sec
CrossEntropyRobustGraspingPolicy INFO     CEM iter 0
GQCnnQualityFunction INFO     Image transformation took 0.154 sec
GQCnnQualityFunction INFO     Inference took 0.287 sec
CrossEntropyRobustGraspingPolicy INFO     Prediction took 0.442 sec
CrossEntropyRobustGraspingPolicy INFO     Elite set computation took 0.007 sec
CrossEntropyRobustGraspingPolicy INFO     GMM fitting with 14 components took 0.011 sec
CrossEntropyRobustGraspingPolicy INFO     GMM sampling took 0.002 sec
CrossEntropyRobustGraspingPolicy INFO     Resample loop took 0.006 sec
CrossEntropyRobustGraspingPolicy INFO     Resampling took 0.024 sec
CrossEntropyRobustGraspingPolicy INFO     CEM iter 1
GQCnnQualityFunction INFO     Image transformation took 0.092 sec
GQCnnQualityFunction INFO     Inference took 0.080 sec
CrossEntropyRobustGraspingPolicy INFO     Prediction took 0.172 sec
CrossEntropyRobustGraspingPolicy INFO     Elite set computation took 0.004 sec
CrossEntropyRobustGraspingPolicy INFO     GMM fitting with 7 components took 0.006 sec
CrossEntropyRobustGraspingPolicy INFO     GMM sampling took 0.001 sec
CrossEntropyRobustGraspingPolicy INFO     Resample loop took 0.005 sec
CrossEntropyRobustGraspingPolicy INFO     Resampling took 0.016 sec
CrossEntropyRobustGraspingPolicy INFO     CEM iter 2
GQCnnQualityFunction INFO     Image transformation took 0.097 sec
GQCnnQualityFunction INFO     Inference took 0.085 sec
CrossEntropyRobustGraspingPolicy INFO     Prediction took 0.182 sec
CrossEntropyRobustGraspingPolicy INFO     Elite set computation took 0.004 sec
CrossEntropyRobustGraspingPolicy INFO     GMM fitting with 7 components took 0.010 sec
CrossEntropyRobustGraspingPolicy INFO     GMM sampling took 0.001 sec
CrossEntropyRobustGraspingPolicy INFO     Resample loop took 0.007 sec
CrossEntropyRobustGraspingPolicy INFO     Resampling took 0.021 sec
GQCnnQualityFunction INFO     Image transformation took 0.099 sec
GQCnnQualityFunction INFO     Inference took 0.080 sec
CrossEntropyRobustGraspingPolicy INFO     Final prediction took 0.179 sec
GQCNNTF    INFO     Closing TF Session...
Best candidate
position [-0.084012  0.238034  0.696093]
quaternion [ 0.70458   0.059726 -0.70458   0.059726]
q value 0.9078407287597656
```