
### Steps

1. Launch a single Astrobee, Bumble:
   ```
   roslaunch astrobee sim.launch ns:=bumble dds:=false robot:=sim_pub
   ```
2. Start Rviz to visualize the robots:
   ```
   roslaunch ros2_planning_system_examples bumble_viz.launch
   ```
3. Undock Bumble:
   ```
   rosrun executive teleop_tool -ns "bumble" -undock  
   ```