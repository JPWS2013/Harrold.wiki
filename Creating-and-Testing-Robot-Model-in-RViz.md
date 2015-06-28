To test model in RViz

**To check the URDF file:**
`check_urdf [URDF_FILE_NAME.urdf]`

**To parse URDF file (adapted from http://wiki.ros.org/urdf/Tutorials/Parse%20a%20urdf%20file):**

_Be sure to have urdf package installed already; If not installed, install using 
`sudo apt-get install liburdfdom-tools`_

1. Create a package with dependency on urdf parser:
    `$ cd ~/catkin_ws/src  
    $ catkin_create_pkg testbot_description urdf  
    $ cd testbot_description`

2. In the package, create a urdf folder as well as an src folder
`$ mkdir src
 $ mkdir urdf`

3. Copy your robot urdf file into the urdf folder or create one inside it

4. In the src folder, create a file called **parser.cpp**
`cd src
 subl parserp.cpp`

5. Add the parser code found at the link

6. Add to/edit the CMakeLists.txt file in the package to show the following:  
`add_executable(parser src/parser.cpp)`  
`target_link_libraries(parser ${catkin_LIBRARIES})`

7. Now back out to the top level catkin workspace and build:  
`catkin_make`  
`./devel/lib/robot_description/parser /src/robot_description/urdf/my_robot.urdf (for example)`  
`#general form: .<path>/parser <path>my_robot.urdf`

**To view the model in rviz**

1. Back up to the top level of the harrold_description package

2. In parallel with the urdf folder, create a launch folder:
`mkdir launch`

3. In the launch folder, create a file called display.launch:  
`cd launch`  
`subl display.launch`  

3. Go to https://github.com/ros/urdf_tutorial/blob/master/launch/display.launch and copy the entire contents of the file into the display.launch file. 

4. Then make the following adjustments:  

_Change the textfile argument_
`<param name="robot_description" textfile="/home/parallels/Harrold/catkin_ws/src/sim/harrold_description/urdf/harrold.urdf" />`

_Change the args argument_
`<node name="rviz" pkg="rviz" type="rviz" args="/home/parallels/Harrold/catkin_ws/src/sim/harrold_description/harrold.rviz" required="true" />`

5. Type the following command:
`roslaunch harrold_description display.launch model:="`rospack find harrold_description`/urdf/harrold.urd"`
