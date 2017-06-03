Pre-requisites:
* Tutorial0 and Tutorial1.
* Some experience with developing Graphical User Interfaces using Qt Creator. Go through this [example](http://doc.qt.io/qt-5/gettingstartedqt.html) could be helpful.

## Simple Qt Application to Interact with ROS ##
In this tutorial, we will create a simple interface to control a simulated turtle (with ROS turtlesim package).
1. Create a Qt window (GUI) with Qt Creator:
    * There are three components of a Qt window: the source file ("window.cpp"), the header file ("window.h") and the UI file ("window.ui"). These files are already created for you. You can also create a Qt window class using "File->New File or Project...", then select "Qt" in the "Files and Classes" category and choose "Qt Designer Form Class". Then choose "Main Window" as the template (most of the time you'd want to use this).

2. Update "CMakeLists.txt" file:
    * Since we're using Qt libraries, we'll need to tell cmake how to find it:
        ```cmake
        find_package(Qt5Widgets REQUIRED)
        include_directories(${Qt5Widgets_INCLUDES})
        ```
    * Then we need to set the sources, headers, and UI forms to compile.
    * When working with Qt GUI, there's one more step to do before telling cmake to compile the executable. We need to create "moc files" using Qt: 
        ```cmake
        qt5_wrap_cpp(MOC_SOURCES ${CONTROL_PANEL_HEADERS})
        qt5_wrap_ui(FORMS_HEADERS ${CONTROL_PANEL_FORMS})
        ```
        and include the build directories in order to find the moc files:
        ```cmake
        include_directories(${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_CURRENT_BINARY_DIR})
        ```
    * Finally add executable and link libraries. Note that to link Qt libraries, we need the additional command `qt5_use_modules`:
        ```cmake
        add_executable(control_panel
            ${CONTROL_PANEL_SOURCES} ${CONTROL_PANEL_HEADERS}
            ${MOC_SOURCES} ${FORMS_HEADERS}
        )
        target_link_libraries(control_panel ${catkin_LIBRARIES})
        qt5_use_modules(control_panel Widgets)
        ```

3. Design your GUI. Feel free to make anything you like. The required functionalities are:
    * In the "Displays" group box, add in widgets to display the position and velocities.
    * In the "Controls" group box, add in widgets to set desired linear and angular velocities.
    * In the "Controls" group box, add in two buttons to start and stop turtle movement.

4. Complete the source files for the GUI ("control_panel.cpp" and "control_panel.h"):
    * Include necessary Qt and ROS components (already included):
        ```c++
        #include <QMainWindow>
        #include <QTimer>

        #include "ros/ros.h"
        #include "geometry_msgs/Twist.h"
        #include "turtlesim/Pose.h"
        ```
    * Complete the `Init()` function. You should initialize the subscribers, publishers and parameters you may use. An important step in the initialization is to connect a timer to the main update function. This will enable the thread to call the update function with a frequency set by the timer (equivalent to `rate.sleep()` in normal ROS nodes). The code for this is already provided for you:
        ```c++
        connect(&update_timer_, SIGNAL(timeout()), this, SLOT(main_update()));
        update_timer_.start(50);
        ```
    * Complete the `main_update()` function. The only requirement is to keep publishing the commanded velocity after clicking the start moving button and before clicking the stop moving button.
    * Complete any callback function you defined for the subscriber.
    * Complete any slot functions for the GUI (button click, etc)

5. The source file "control_panel_node.cpp" is already completed, take a look.

6. Test your work with the launch file "test_gui.launch"!