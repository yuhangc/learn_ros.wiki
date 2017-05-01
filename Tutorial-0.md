# Tutorial 0 #

Pre-requisite: 
* The official ROS tutorials [http://wiki.ros.org/ROS/Tutorials](http://wiki.ros.org/ROS/Tutorials) beginner level.
* Turtlebot tutorials: [http://learn.turtlebot.com/](http://learn.turtlebot.com/) 1-10 and 1-7 of the simulation part.
* Familiarity with Python (we'll be using 2.7 most of the time) and numpy.

## Setting Up Your Environment ##
1. Assuming that a catkin worksapce is already created following the ROS official tutorials, and the environmental variables are set correctly. Go to the 'src' folder and clone and download the tutorials: `git clone https://github.com/yuhangc/learn_ros.git`. Then go back to catkin workspace root folder and run `catkin_make`.

2. It is recommended to use and IDE for developing your code. I personally like [CLion](https://www.jetbrains.com/clion/) from JetBrains. If you are a student, you can get it for free. CLion is a cross-platform IDE for C and C++, and it also supports Python now. We'll be using both C++ and Python throughout the tutorials, so this is the perfect IDE. Information of other IDE's can be found [here](http://wiki.ros.org/IDEs).

Download and install CLion. When asked whether to create a desktop entity, select yes. Next we need to do some additional setup to let CLion know about the ROS environment. Find the Desktop file (usually named "jetbrains-clion.desktop") located at `~/.local/share/applications`, and open it with a text editor. Find the line:

`Exec="/home/your_user_name/apps/clion-some_version/bin/clion.sh" %f`

and change it to:

`Exec=bash -i -c "/home/your_user_name/apps/clion-some_version/bin/clion.sh" %f`

This will load the ROS environment variables as defined in your .bashrc file.

3. Launch CLion and select "open project". Navigate to Tutorial0 folder and select the CMake file. Then select "Open as project". 

## Turtlebot Controller ##
