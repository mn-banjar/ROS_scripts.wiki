owi is a ROS kinetic package that only shows how to configure any ROS package to use C++ 

[owi packge](https://github.com/mn-banjar/ROS_scripts/tree/main/owi)

# configuration steps:

- create src folder inside the package directory and add all cpp files

- find all ROS libraries to manually build it by updating CMakeLists.txt and package.xml

this package uses `#include "ros/ros.h"` and `#include "std_msgs/String.h"` in cpp file, where `roscpp` and `std_msgs` are included in make package files 

- pass the ros node name in CMakeLists.txt file

`add_executable(talker src/talker.cpp)`

`add_dependencies(talker ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})`

`target_link_libraries(talker ${catkin_LIBRARIES})`

- any updating in cpp files requires to compile the package by running `catkin_make` or `catkin build`
