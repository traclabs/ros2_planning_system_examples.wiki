
### Steps

1. Launch a single Astrobee, Honey:
   ```
   roslaunch astrobee sim.launch ns:=honey dds:=false robot:=sim_pub
   ```
2. (After waiting for 10-20 seconds) Launch second Astrobee, Bumble:
   ```
   roslaunch astrobee spawn.launch ns:=bumble dds:=false robot:=sim_pub pose:="11 -7 4.5 0 0 0 1"
   ```
3. Start Rviz to visualize the robots:
   ```
   roslaunch ros2_planning_system_examples bumble_honey_viz.launch
   ```
3. Undock Honey (Bumble should be drifting so there is no need to undock it):
   ```
   rosrun executive teleop_tool -ns "honey" -undock  
   ```