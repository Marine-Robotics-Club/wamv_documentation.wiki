# Installation Guide

### Install ROS
Ensure the right version. This is taken from the ros noetic install page found [here](http://wiki.ros.org/noetic/Installation/Ubuntu)
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt install ros-noetic-desktop-full
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Install Basic Dependencies:
```
VERSION=noetic
sudo apt-get install libpcap-dev ros-${VERSION}-geographic-msgs ros-${VERSION}-costmap-2d ros-${VERSION}-move-base-msgs ros-${VERSION}-robot-localization ros-${VERSION}-pointcloud-to-laserscan ros-${VERSION}-spatio-temporal-voxel-layer ros-${VERSION}-xacro ros-${VERSION}-gazebo-ros ros-${VERSION}-roslint ros-${VERSION}-cv-bridge ros-${VERSION}-robot-state-publisher ros-${VERSION}-joint-state-publisher -y
```


### Install Gazebo
```
sudo apt update
sudo apt full-upgrade

sudo apt install -y build-essential cmake cppcheck curl git gnupg libeigen3-dev libgles2-mesa-dev lsb-release pkg-config protobuf-compiler qtbase5-dev python3-dbg python3-pip python3-venv ruby software-properties-common wget 

sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'

wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -

sudo apt update

DIST=noetic
GAZ=gazebo11
sudo apt install ${GAZ} lib${GAZ}-dev ros-${DIST}-gazebo-plugins ros-${DIST}-gazebo-ros ros-${DIST}-hector-gazebo-plugins ros-${DIST}-joy ros-${DIST}-joy-teleop ros-${DIST}-key-teleop ros-${DIST}-robot-localization ros-${DIST}-robot-state-publisher ros-${DIST}-joint-state-publisher ros-${DIST}-rviz ros-${DIST}-ros-base ros-${DIST}-teleop-tools ros-${DIST}-teleop-twist-keyboard ros-${DIST}-velodyne-simulator ros-${DIST}-xacro ros-${DIST}-rqt ros-${DIST}-rqt-common-plugins
```

### Install OpenCV (High Level)
```
mkdir opencv
git clone https://github.com/opencv/opencv_contrib.git
git clone https://github.com/opencv/opencv.git
cd opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE \-D CMAKE_INSTALL_PREFIX=/usr/local \-D INSTALL_C_EXAMPLES=OFF \-D INSTALL_PYTHON_EXAMPLES=OFF \-D WITH_TBB=ON \-D WITH_V4L=ON \-D WITH_QT=ON \-D WITH_OPENGL=ON \-D WITH_CUDA=ON \-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \-D BUILD_EXAMPLES=OFF ..
make
sudo make install
cd ~
```

### Install Codebase
```
cd ~
mkdir catkin_ws
cd catkin_ws
mkdir src
cd src
git clone https://github.com/Marine-Robotics-Club/wamv.git
cd wamv
git submodule init
git submodule update
cd ../..
catkin_make   #note this may not complete on the first time, just run again
```

### Update mti driver  
Download latest software suite from [here](https://www.xsens.com/software-downloads)  
Run the following commands
```
sudo apt install sharutils
sudo ./mtsdk_linux-x64_2021.4.sh 
sudo ldconfig /usr/local/xsens
sudo rm -r ~/catkin_ws/src/wamv/sensors/xsens_ros_mti_driver
cp -r /usr/local/xsens/xsens_ros_mti_driver ~/catkin_ws/src/wamv/sensors
pushd ~/catkin_ws/src/wamv/sensors/xsens_ros_mti_driver/lib/xspublic && make && popd
sudo echo SUBSYSTEM=="tty", ATTRS{idVendor}=="2639", ACTION=="add", GROUP="1000", MODE="0660" > /etc/udev/rules.d/99-custom.rules
```