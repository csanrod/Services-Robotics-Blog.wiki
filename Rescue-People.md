# Introduction

<p align="center">
<img src="https://github.com/csanrod/Services-Robotics-Blog/blob/main/res/p2_intro.png" alt="Rescue people intro" width="600"/>
</p>

The objective of this project is to seek people that is in the sea (simulating and accident).

To do it, we will use a recognition drone that takes off a boat, look for victims with computer vision techniques and transmits their coordinates to finally return again and land on the boat.

# Coordinates and positions
At the beginning, we had some previous information that we need to process. The problem gives us two GPS locations (boat and survivors) that we need to convert on UTM system in order to end the processing by transforming them into gazebo poses.

The first transformation is done via (aa)[]