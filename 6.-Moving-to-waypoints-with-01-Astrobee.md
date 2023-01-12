
### Steps

1. Launch a single Astrobee, Bumble:
   ```
   roslaunch astrobee sim.launch ns:=bumble dds:=false robot:=sim_pub
   ```
2. Start Rviz, and run the task planning stuff plus run the action nodes:
   ```
   roslaunch ros2_planning_system_examples bumble_example.launch
   ```
3. Undock Bumble:
   ```
   rosrun executive teleop_tool -ns "bumble" -undock  
   ```
4. Set the problem, get the solution and execute the plan:
   ```
   roslaunch ros2_planning_system_examples control_bumble_example.launch
   ```
You should see Bumble moving across the 6 waypoints, one after another, according to the plan shown in the last terminal.

[[https://github.com/traclabs/ros2_planning_system_examples/blob/master/images/bumble_example_img_1.png]]