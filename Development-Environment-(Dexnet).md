
### Python3.6

Under Ubuntu 20.04 Python3.6 is not available by default. [Source](https://askubuntu.com/questions/1231543/problem-with-creating-python-3-6-virtual-environment-on-ubuntu-20-04)

Install python3.6
```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.6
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


### Follow the deep_grasp_demo [README](https://github.com/PickNikRobotics/deep_grasp_demo/).

No need the full repo. Just take out the dexnet part.
```
wget https://raw.githubusercontent.com/PickNikRobotics/deep_grasp_demo/master/dexnet_install.sh
wget https://raw.githubusercontent.com/PickNikRobotics/deep_grasp_demo/master/dexnet_requirements.txt
chmod +x dexnet_install.sh
```