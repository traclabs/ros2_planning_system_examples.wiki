### Steps:

1. Start the PlanSys2 nodes for task planning, using the Astrobee inspection domain.

   ```
   roslaunch ros2_planning_system_examples fake_bumble_example.launch
   ```

2. Run a helper controller node, which loads a PDDL problem file (**astrobee_inspection_problem_bumble.pddl**), which defines a single robot    (Bumble) in the environment.

   ```
   roslaunch ros2_planning_system_examples control_bumble_example.launch 
   ```

   Your terminal should show you the progress of the task, like so: ![](https://github.com/traclabs/ros2_planning_system_examples/blob/master/images/fake_bumble_example_img_1.png)

   

