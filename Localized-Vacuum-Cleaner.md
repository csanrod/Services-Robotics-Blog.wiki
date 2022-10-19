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