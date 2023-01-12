This package has a few dummy examples that just require a ROS1 installation. The last 2 examples require that you have the Astrobee workspace installed, as this package depends on ff_msgs. In case you don't have the Astrobee workspace, just go to the package.xml and CMakeLists and comment out the ff_msgs dependency, and the target for the last 2 examples (marked Astrobee Examples). 

Before proceeding, download this package and build it in your workspace. I did this in my Astrobee ws:

```
cd ${HOME}/ros/astrobee/src
git clone git@github.com:traclabs/ros2_planning_system_examples
cd ..
catkin build
```