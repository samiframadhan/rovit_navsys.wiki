Welcome to the rovit_navsys wiki!
Here I'll guide you to install the robot_covid package in your machine.
First of all, we need to know the basics of the whole system of robot_covid. This system consists of three main programs: Localization of the robot, Hardware interfaces, and Goal scheduling. All of the programs are running on top of the Robot Operating System workspace.
To create a ROS workspace, we need to install ROS on our system. ROS installation is already documented well in [ROS Noetic Install](http://wiki.ros.org/noetic/Installation/Ubuntu).
After installing ROS, create a new workspace on your desired directory. For example, I create directory robot_covid at home directory so I need to type in linux terminal like this

mkdir ~/robot_covid

then create src directory

mkdir src

After that, create the required files using this

cd ~/robot_covid
catkin_make

If you can't create using that command, make sure you have already sources the ROS directory by sourcing the devel file. For example

source /opt/ros/noetic/shared/devel/setup.sh

Eventually, you'll need to run those command using root privilege. To do that, just add sudo to the beginning of the command. But be careful using that because it can brick the linux kernel.

After create a workspace, copy this package to the src directory of your created ROS workspace by executing this

git clone samiframadhan/rovit_navsys

then compile the package by change directory to the parent workspace directory and execute this

catkin_make