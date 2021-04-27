# ROS Package

The standard build method for this code is as a ROS package, although it is also possible to build using cmake directly.

To build the ROS package, [create a catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). Navigate to the workspace directory using a terminal. From here, execute the following commands:
```sh
cd src
git clone git@github.com:pvangoor/eqf_vio.git
cd ..
catkin_make -DCMakeBuildType=RelWithDebInfo
source devel/setup.bash
```

It should now be possible to start the EqF VIO ROS node by using
`roslaunch eqf_vio_ros eqf_vio_ros.launch`

# CMake

Building with CMake directly is also possible.
Navigate to where you want to clone the repository and execute the following commands:
```sh
git clone git@github.com:pvangoor/eqf_vio.git
cd eqf_vio
mkdir build
cd build
cmake .. -DCMakeBuildType=RelWithDebInfo -DBUILD_WITH_ROS=OFF
cmake --build .
```
The executables will now appear in the build directory as `eqf_vio` and `eqf_vio_gift`.