### Steps

1. Launch a single Astrobee, Honey:
   ```
   roslaunch astrobee sim.launch ns:=honey dds:=false robot:=sim_pub
   ```
2. (After waiting for 10-20 seconds) Launch second Astrobee, Bumble:
   ```
   roslaunch astrobee spawn.launch ns:=bumble dds:=false robot:=sim_pub pose:="11 -7 4.5 0 0 0 1"
   ```
3. Start Rviz, and run the task planning nodees plus the actions that can be invoked:
   ```
   roslaunch ros2_planning_system_examples bumble_honey_example.launch
   ```
3. Undock Honey (Bumble should be drifting so there is no need to undock it):
   ```
   rosrun executive teleop_tool -ns "honey" -undock  
   ```
4. Set the problem, get the solution and execute the plan:
   ```
   roslaunch ros2_planning_system_examples control_bumble_honey_example.launch 
   ```
You should see both Astrobees moving in parallel, going through 3 waypoints each, according to the plan printed in the last terminal.

[[https://github.com/traclabs/ros2_planning_system_examples/blob/master/images/bumble_honey_example_img_1.png]]