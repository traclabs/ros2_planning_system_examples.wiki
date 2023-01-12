### Description:

This example uses a PDDL domain that describes a world in which a robot (r2d2) is able to assemble a car by means of using a number of actions, such as Move, OpenGripper, Transport and Recharge. The **goal of this example is to assemble 3 cars**.

### Steps:

1. Launch all the nodes for task planning and the simulated actions:
   ```
   roslaunch ros2_planning_system_examples simple_bt_example.launch
   ```

2. Launch a helper **controller node**, which loads a problem using the ProblemClient, and then requests a plan (with its subsequent execution, if successful):

   ```
   rosrun ros2_planning_system_examples simple_bt_example_controller_node
   ```

3. You should see in the second terminal the generated plan in text. In the first terminal you should see how the simulated actions take place: ![](https://github.com/traclabs/ros2_planning_system_examples/blob/master/images/simple_bt_example_img_1.png)

 Once the task is fully performed, you'll see **"Plan successfully finished"** in the second terminal.

You can try modifying the **simple_bt_example_controller_node** to change the task. For instance, you can make the goal to be to assemble only a single car, rather than 3.

