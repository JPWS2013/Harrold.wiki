Because the raspberry pi has an ARM processor, the Robot_State_Publisher needs to be edited in order to work properly with the turtlebot code:

1. Create a new catkin workspace called robot_model complete with src folder. "cd" into the src folder and git clone the source code for robot_model from here: https://github.com/ros/robot_model

2. Again, because of the ARM processor, pieces of this code will still not build properly. Run the "rm -rf" command and remove the "collada_urdf" and "collada_parser" directories. Once done, cd out to the "robot_model" catkin workspace and catkin_make the folder

3. Add the "source ~/robot_model/devel/setup.bash" line to the bashrc and source it again

4. This should fix the problem of missing transforms for turtlebot.