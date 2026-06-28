#ROS2 System Mnitoring Dashboard

A real time system monitoring dashboard built with ROS2 humble

##What it monitors
-CPU usage
-RAM usage
-Motherboard temperature

##Topics published
-cpu_usage
-ram_usage
-mb_temperature

##How to run
-terminal 1
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=2
source ~/ros2_ws/install/setup.bash
ros2 run system_monitor cpu_talker

-terminal 2
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=2
source ~/ros2_ws/install/setup.bash
ros2 run system_monitor ram_talker

-terminal 3
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=2
source ~/ros2_ws/install/setup.bash
ros2 run system_monitor temp_talker

-terminal 4
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=2
source ~/ros2_ws/install/setup.bash
ros2 run system_monitor mon_listener
