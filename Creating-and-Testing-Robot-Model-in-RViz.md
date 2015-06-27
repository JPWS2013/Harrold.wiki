To test model in RViz

**To check the URDF file:**
`check_urdf [URDF_FILE_NAME.urdf]`

**To parse URDF file (adapted from http://wiki.ros.org/urdf/Tutorials/Parse%20a%20urdf%20file):**

_Be sure to have urdf package installed already; If not installed, install using 
`sudo apt-get install liburdfdom-tools`_

1. Create a package with dependency on urdf parser:
    ` $ cd ~/catkin_ws/src  
      $ catkin_create_pkg testbot_description urdf  
      $ cd testbot_description`

2. In the package, create a urdf folder as well as an src folder
`$ mkdir src
 $ mkdir urdf`

3. Copy your robot urdf file into the urdf folder or create one inside it

4. In the src folder, create a file called **parser.cpp**
`cd src
 subl parserp.cpp`

5. Paste the following code:
`#include <urdf/model.h>
#include "ros/ros.h"

int main(int argc, char** argv){
  ros::init(argc, argv, "my_parser");
  if (argc != 2){
    ROS_ERROR("Need a urdf file as argument");
    return -1;
  }
  std::string urdf_file = argv[1];

  urdf::Model model;
  if (!model.initFile(urdf_file)){
    ROS_ERROR("Failed to parse urdf file");
    return -1;
  }
  ROS_INFO("Successfully parsed urdf file");
  return 0;
}`

6. Add to/edit the CMakeLists.txt file in the package to show the following:
`add_executable(parser src/parser.cpp)
 target_link_libraries(parser ${catkin_LIBRARIES})`

7. Now back out to the top level catkin workspace and build:
`catkin_make
 ./devel/lib/robot_description/parser /src/robot_description/urdf/my_robot.urdf (for example)
#general form: .<path>/parser <path>my_robot.urdf`