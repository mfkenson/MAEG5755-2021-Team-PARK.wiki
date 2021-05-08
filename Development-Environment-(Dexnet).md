
### Python3.6

Under Ubuntu 20.04 Python3.6 is not available by default. [Source](https://askubuntu.com/questions/1231543/problem-with-creating-python-3-6-virtual-environment-on-ubuntu-20-04)

Install python3.6
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.6
sudo apt-get install python3.6-dev
```

Install pip for pyton3.6
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3.6 get-pip.py
```

Usage of that pip
```
python3.6 -m pip install numpy
```

### Specifiying PYTHONPATH in python code
```
import sys
sys.path.insert(0, '/home/developr/.local/lib/python3.6/site-packages/')
sys.path.insert(0, '/usr/local/lib/python3.6/dist-packages/')
sys.path.insert(0, '/usr/lib/python3/dist-packages')

```

### Follow the deep_grasp_demo [README](https://github.com/PickNikRobotics/deep_grasp_demo/).

No need the full repo. Just take out the dexnet part.
```
wget https://raw.githubusercontent.com/PickNikRobotics/deep_grasp_demo/master/dexnet_install.sh
wget https://raw.githubusercontent.com/PickNikRobotics/deep_grasp_demo/master/dexnet_requirements.txt
chmod +x dexnet_install.sh
```

### Tensorflow 1 and CUDA, cuDNN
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