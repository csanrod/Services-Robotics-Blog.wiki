# Introduction

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_intro.png" alt="Rescue people intro" width="600"/>
</p>

The objective of this project is to seek people that is in the sea (simulating and accident).

To do it, we will use a recognition drone that takes off a boat, look for victims with computer vision techniques and transmits their coordinates to finally return again and land on the boat.

# Coordinates and positions
At the beginning, we had some previous information that we need to process. The problem gives us two GPS locations (boat and survivors) that we need to convert on UTM system in order to end the processing by transforming them into gazebo poses.

The first transformations are done by hand using [this website](http://rcn.montana.edu/Resources/Converter.aspx), and the second ones, are solved correlating UTM meter difference and gazebo reference system, which results are:
- Boat → 40º16’48.2” N, 3º49’03.5” W → 430492 E, 4459162 N 
- Survivors → 40º16’47.23” N, 3º49’01.78” W → 430532 E, 4459132 N

Where the difference is 40 m and -30 m respectively. In gazebo equals to (x, y) = (40, -30), and I decide to approximate it to (32, -32) to show a better and shorter demonstration in the video.

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_coords.png" alt="Coords transformation" width="400"/>
</p>
<p align="center">
Fig 1. Coordinate transformation.
</p>

It is noteworthy that in a real scenario, we don't know exactly where to go, and we have to count other relevant variables like the battery, which will determine the time we can spend seeking survivors.