### Steps:

1. Start the PlanSys2 nodes for task planning, using the Astrobee inspection domain. This also starts the actions for Bumble and Honey.

   ```
   roslaunch ros2_planning_system_examples fake_bumble_honey_example.launch
   ```

2. Run a helper controller node, which loads a PDDL problem file (**astrobee_inspection_problem_bumble_honey.pddl**), which defines two robots (Bumble and Honey) in the environment.

   ```
   roslaunch ros2_planning_system_examples control_bumble_honey_example.launch 
   ```

   Your terminal should show you the progress of the task, like so: ![](https://github.com/traclabs/ros2_planning_system_examples/blob/master/images/fake_bumble_honey_example_img_1.png)

   **Note how the plan has both robots moving in parallel** (second terminal). If you take a look at the first terminal you'll also notice that the robots are executing their tasks simultaneously. 

