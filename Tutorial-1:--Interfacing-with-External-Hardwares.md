Pre-requisite:
* Familiarity with programming Arduino and basic mechatronics.
* Basic knowledge about build systems, specifically CMake. Here is a tutorial for CMake: [CMake Examples](http://derekmolloy.ie/hello-world-introductions-to-cmake/). The official documentation of CMake is not a good start for beginnners. You'll get familiar with it through practice.
* C++/C programming
* Access to Arduino and Inertial Measurement Units (IMU).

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

## Turtlebot Teleoperation with IMU ##
In this tutorial, you will develop a teleoperation controller that uses measurements from an Inertial Measurement Unit (IMU) as input:

1. Write an Arduino program that reads measurements from an IMU sensor and write them to serial. Different IMUs have different specifications, usually they have at lest 6-axis (3-axis accelerometer + 3-axis gyroscope). The most popular ones are 9-axis (3-axis acc, 3-axis gyro, and 3-axis magnetometer). Here is an example of 9-axis IMU: [MPU-9250](https://www.sparkfun.com/products/13762). Arduino examples are also provided in the link. Make sure that the output format is "acc_x, acc_y, acc_z, gyro_x, gyro_y, gyro_z, mag_x, mag_y, mag_z" (or just the first 6).

2. Modify your serial_manager node to process the serial data, and publish the data as "Float32MultiArray". Tip: use c++ string stream to help convert the data in to float numbers.

3. Complete the script "imu_teleop.py":
    * Complete the initialization. Some parameters are already initialized for you. Feel free to change/add more parameters.
    * Define callback functions related to the subscribers.
    * Complete function `euler_from_imu()` that computes roll, pitch, yaw angles from IMU data. Some tutorials on this: [Simple Calculation](https://theccontinuum.com/2012/09/24/arduino-imu-pitch-roll-from-accelerometer/), [Complementary Filter](https://stanford.edu/class/ee267/lectures/lecture10.pdf), [More Details](http://www.camelsoftware.com/2016/02/20/imu-maths/).
    * Complete function `calculate_control()` that calculates the desired velocities. A guideline is provided, the general idea is to set linear and angular velocities proportional to pitch and roll angles (with some deadband).

4. Complete the launch file "test_teleop.launch".

5. Test your teleop controller. Launch Turtlebot Gazebo simulation or launch Turtlebot bringup with the physical robot. Then launch your "test_teleop.launch"file. Play around with the parameters to obtain your favorite controller.

6. (Optional) Think about other ways that you can use the IMU data to control the robot, e.g., use gestures. Implement your own teleoperation controller!

## Using Data Acquisition Devices (Optional) ##
Arduino itself can be used as a data acquisition device: it can read various sensor signals and send the signals to computers via serial communication. However, there may be cases where you need to use other data acquisition devices like NI DAQs. These DAQs usually results in better performance, like higher frequency (>1000Hz), higher resolution (16~32 bit, while Arduino's analog read is only 10 bit), true analog outputs (Arduino's analog write is actually PWM, not real analog signal).

In this tutorial, you will develop code that interacts with a DAQ device.
To be continued...