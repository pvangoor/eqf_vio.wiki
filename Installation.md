# Important

The feature tracking library GIFT and the EqF VIO code are both set up to take advantage of the `-march=native` flag when compiled in anything other than debug mode. However, due the alignment of data in eigen, code compiled with `-march=native` may not be compatible with code that is not compiled using the same flags. Therefore, if you wish to run EqF VIO with GIFT in Debug, they should both be compiled in debug mode. Likewise, if you wish to run EqF VIO with GIFT in Release or RelWithDebInfo (recommended), they should both be compiled in the same mode as well.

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