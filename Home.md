# Introduction

Most manipulator applications in ROS are controled with [MoveIt](http://docs.ros.org/en/melodic/api/moveit_tutorials/html/doc/getting_started/getting_started.html), a powerful third party pack that is capable of motion control, motion planning, obstacle avoidance etc. MoveIt is powerful yet so highly abstracted that those manipulator algorithms are invisible to users. 

I, personally, want to implement those algorithms myself, such as kinematics and planning, as practice of robotics. So I made this repo, in which the control interface to the manipulator is a $1\times6$ joint variables. The `ur5_description` contains the urdf of UR5 robot, and `ur_learning` includes gazebo files that create a simulation environment for our simulation.

The wiki pages record how I made the two ROS packages.  The tutorial will be quite basic, for those who are confused about ROS and Gazebo simulation (I am one of them). The pages will illustrate how to make ROS packages and the roles that different files play in ROS packages.

# Contents

1. [ROS, Gazebo overview](https://github.com/gywhitel/ur_ros_simulation/wiki/ROS-Gazebo-Overview) Some beginners might be confused of ROS, Gazebo, and RViz (at least I was). This page will tell you the difference of the three things and their roles, and provides an overview on what we are going to do (I always think that knowing what to do matters) . After this page you will know what do you need to move your robot in Gazebo (not using MoveIt).
2. [Robot Model Description](./Robot-Model-Description.md)
3. [What do you need to move your robot in Gazebo ?]()