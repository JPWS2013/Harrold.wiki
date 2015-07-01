**For the Record**
The IPs are listed in /etc/hosts on both machines

Make sure ROS_IP and ROS_HOSTNAME are run on both machines uisng their ip addresses for this to work. Failing to do this will result in being able to see the ROS topics being published but being unable to echo them.

E.g.:  
`ROS_IP=[ip address]`  
`ROS_HOSTNAME= [same ip address]`