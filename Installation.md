The following instruction guide you through the process of installing
packages in the gazebo-pkgs repository.

### Dependencies

* [gazebo_ros][gazebo_ros]
* [eigen_conversions][eigen_conversions]
* [roslint][roslint] (only while the packages are still in beta)
* My repository [general-message-pkgs][general-message-pkgs]
* My repository [convenience-pkgs][convenience-pkgs]
* This repository [gazebo-pkgs][gazebo-pkgs]

**Optionally (for the tutorials)**

You will also need my repository [jaco-arm-pkgs][jaco-arm-pkgs].
Please follow instructions on [the jaco-arm-pkgs wiki][jaco-arm-pkgs-install] for
instruction on how to install it.   
You will only need this as runtime dependency for the tutorials, the packages
are not required for compilation.

### Installation

On Ubuntu/debian, you may install the ROS packages using the package manager

```
sudo apt-get install \
    ros-<distro>-gazebo-ros \
    ros-<distro>-eigen-conversions \
    ros-<distro>-roslint
```

Add the required git repositories to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/general-message-pkgs.git
git clone https://github.com/JenniferBuehler/convenience-pkgs.git
git clone https://github.com/JenniferBuehler/gazebo-pkgs.git
```

*Hint*: Alternatively to cloning the repositry directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:    
``ln -s <path to {gazebo|general-message}-pkgs>`` 

To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```

[general-message-pkgs]: https://github.com/JenniferBuehler/general-message-pkgs
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[jaco-arm-pkgs-install]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Installation 
[ros_control]: http://wiki.ros.org/ros_control
[gazebo_ros_control]: http://wiki.ros.org/gazebo_ros_control
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_moveit_tutorial]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Testing-Jaco-with-MoveIt
[kinova_ros]: https://github.com/Kinovarobotics/kinova-ros
[common_sensors]: https://github.com/JenniferBuehler/common-sensors
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[eigen_conversions]: http://wiki.ros.org/eigen_conversions
[roslint]: http://wiki.ros.org/roslint

