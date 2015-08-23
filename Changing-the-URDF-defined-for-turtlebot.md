We need to change the following things:

1. Change reference file for turtlebot stacks:

Go to /opt/ros/indigo/share/turtlebot_description/urdf and edit "turtlebot_library.urdf.xacro"

Look for the line that says "<xacro:include filename="`$(find turtlebot_description)/urdf/stacks/circles.urdf.xacro"/>`" and replace it with "`<xacro:include filename="$(find harrold_add_urdfs)/src/urdf/stacks/circles.urdf.xacro"/>`"

That should redirect the description to the git-ed version with changes to make it be what harrold looks like.
2. Kinect position needs to be changed in the file: turtlebot/turtlebot_description/urdf/turtlebot_properties.urdf.xacro

Need to change px and pz. Orientation should be fine. TODO: Need to figure out where py is located to change

2. 