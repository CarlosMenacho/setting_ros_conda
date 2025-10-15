# Setting ROS2 Jazzy for conda env

1. Create a conda env with same python version as the main ros2 python. In case of ROS2 Jazzy, python's version is 3.12.
```sh
conda create -n ros2_env python=3.12
conda activate ros2_env
```
2. For IA frameworks dependencies, such as PyTorch, install CUDA. Then, install PyTorch according to documentation.
```sh 
conda install nvidia/label/cuda-12.9.1::cuda
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu129
```
3. Other dependencies may need to be installed.
```sh
pip install pyyaml numpy
```
4. Source ROS2.
```sh
source /opt/ros/jazzy/setup.bash
```
5. Test rclpy if working.
```python
import rclpy
```

If getting error, run the following commands:
```sh
cd $CONDA_PREFIX/lib
mv libstdc++.so.6 libstdc++.so.6.bak
ln -s /usr/lib/x86_64-linux-gnu/libstdc++.so.6 $CONDA_PREFIX/lib/libstdc++.so.6
```


Extra: 
Add this line to .bashrc
```sh
export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
```

