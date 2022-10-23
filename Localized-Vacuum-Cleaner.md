# Maps
## Modeling grid map
First of all, we need to extract the PNG image of the map, in order to localize and track the vacuum cleaner. To do it, we have to create a navigation matrix where we will analyze **visited/unvisited** cells and **posible/imposible** cells to go in.

So, the first step is to think a design for the navigation matrix. A good approach is to make the robot fit inside the cell (to avoid collisions while navigating), resulting in a 17x17 grid map. 

After that, we have to make a correlation between the navigation matrix and the real pose of the robot.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/grid_fill.png" alt="grid modeling" width="600"/>
</p>
<p align="center">
Fig 1. Grid modeling
</p>

## Coordinate correspondence
The next step consist in making a relation between the gazebo robot coordinates and the grid map ones. 

To do it, I use linear regression techniques to predict (x_grid, y_grid). We need to adjust two lines to correlate x_gazebo with x_grid and y_gazebo with y_grid.

This is done manually, moving the robot to known positions and extracting the data to make the regressions. Then I obtain the equations using matlab tools like **fitlm()**. The more points used, the better precision we obtain.

# Movement
## Turning and orientating the robot
Another thing to do, is to establish the correct orientation in depend what situation, so a program this function that solves 2 tasks:
1. Orient the robot wherever we want.
2. Maintain the orientation while moving.

```Python3
def turning_control(robot_yaw, orientation, w=0.45, tolerance=0.06):
```

The parameters mean the following:
- **robot_yaw** is the current angle of the robot.
- **orientation** parameter, tells the robot where it have to face.
- **w** is to set a turning velocity, it must be positive.
- **tolerance** is to avoid oscillation once the robot is more or less orientated.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/turnNexample.png" alt="Turn N example" width="600"/>
</p>
<p align="center">
Fig 2. Turn N example
</p>

## BSA - Backtracking Spiral Algorithm
This is the algorithm we will use to cover and clean all the house. To do it, we establish some rules:
- Robot goes forward if it's oriented and there is no obstacle in front.
- If obstacle in front, the robot check right pose and if it's also obstaculized, check left pose.
- Finally, if all poses are obstaculized, moves to the nearest free position in the grid map and starts again.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/BSA_spiral.gif" alt="Spiral behavior" width="200"/>
</p>
<p align="center">
Fig 3. Spiral behavior
</p>
