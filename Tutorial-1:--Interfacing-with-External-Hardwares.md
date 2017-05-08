Pre-requisite:
* Familiarity with programming Arduino and basic mechatronics.
* Basic knowledge about build systems, specifically CMake. Here is a tutorial for CMake: [CMake Examples](http://derekmolloy.ie/hello-world-introductions-to-cmake/). The official documentation of CMake is not a good start for beginnners. You'll get familiar with it through practice.
* C++/C programming

## Serial Communication with Arduino ##
In this tutorial, we will make a ROS node (serial_manager) that receives serial data from an Arduino controller.

1. Make a simple Arduino program that prints some message to Serial at 10Hz. Make sure that the baud rate is set to 115200.

2. Update the CMake file (CMakeLists.txt):
    * Specify locations of header files. You can see that catkin include directories (`${catkin_INCLUDE_DIRS}`) and your project include directories (`include/tutorial1`) are already set. However, to use the provided Arduino serial library, you need to add in the directory that contains its header files (`external`).
    * Set the sources and headers for the serial manage node. Add `src/serial_manager.cpp` to the `set(SERIAL_MANAGER_SOURCES your_code.cpp)` command. Also add the header file to the set headers command.
    * Note that for the Arduino serial library, we are only provided with the code. So in order to use it for our project, we need to build it first. So let's build a c++ library. Use command: `add_library(target_name headers sources)`. Use `arduino_serial` as the target name, replace `headers` and `sources` with the files in `external` folder.
    * Finally let's specify the executable to build with command `add_executable(serial_manager ${SERIAL_MANAGER_SOURCES} ${SERIAL_MANAGER_HEADERS})`. Since the executable depends on the Arduino library and ROS libraries, we need to link the libraries to the executable: `target_link_libraries(serial_manager arduino_serial ${catkin_LIBRARIES})`.

3. Now you can open the tutorial in CLion (or other IDEs) by loading the CMakeList.txt file. Complete the source code "serial_manager.cpp":
    * Initialize any publishers, subscribers and parameters that you wish to use.
    * Complete the `update()` function to publish the message received from serial communication.

4. Build and test your code. Connect the Arduino board to the computer with a USB cable, make sure your Arduino is outputting something through serial. Start roscore in a terminal, then in a new terminal, run `rosrun tutorial1 serial_manager`. Use rostopic to check whether your serial_manager node is publisher the message received from Arduino.

5. (Optional) There are other options to communicate with external hardware through serial communication. Check out [ROS Serial](http://wiki.ros.org/rosserial) and [ROS Arduino Tutorials](http://wiki.ros.org/rosserial_arduino/Tutorials). Follow the tutorials to see if you can get it to work with ROS serial interface!

