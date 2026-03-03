# Camera_calibration

### 你可以使用提供的启动文件来启动具有默认或自定义参数的摄像机节点：
```bash
source install/setup.bash
ros2 launch hik_camera_ros2_driver hik_camera_launch.py
```
### 启动相机标定节点
```bash
ros2 run camera_calibration cameracalibrator --size 7x10 --square 0.015 image:=/camera/image camera:=/camera
```
### 也许需要
```bash
sudo chmod 777 /dev/tty0
```
