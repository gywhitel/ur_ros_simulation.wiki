# ROS, Gazebo, RViz ?

I am not sure whether you are confused of ROS, Gazebo, RViz. But I was when I began with ROS. 

## [ROS](http://wiki.ros.org/ROS/Introduction) (Robot Operating System) 

This is an introduction to ROS for ROS-wiki

> ROS is an open-source, meta-operating system for your robot. It provides the services you would expect from an operating system, including hardware abstraction, low-level device control, implementation of commonly-used functionality, message-passing between processes, and package management. It also provides tools and libraries for obtaining, building, writing, and running code across multiple computers.

ROS is like an OS, but not a real OS -- it has to run on Unix platform (I use Ubuntu). ROS provides many functionalities as OS does, such as communication between processes, package management etc. For example, ROS has `roscd` just as Linux has `cd`.

ROS programs that carry out certain tasks are called nodes.

## [RViz](http://wiki.ros.org/rviz)

RViz is a 3D visualization environment.It enables you to look at the world through robots' eyes. It displays what is going on in your robot programs.

## [Gazebo](http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b1)

The following is introduction to Gazebo from Gazebo's tutorial.

> Gazebo is a 3D dynamic simulator with the ability to accurately and efficiently simulate populations of robots in complex indoor and outdoor environments. While similar to game engines, Gazebo offers physics simulation at a much higher degree of fidelity, a suite of sensors, and interfaces for both users and programs.

Gazebo is a simulation environment. You can carry out experiments in Gazebo if you do not have a real robot. 

When we conduct simulations in Gazebo, RViz is usually adopted to see robots' surroundings from robots' perspective. 