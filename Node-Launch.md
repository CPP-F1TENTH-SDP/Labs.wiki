**_NOTE: Some code blocks contain multiple lines with appropriate spacing. This allows you to copy and paste in PowerShell/Terminal and run multiple commands at once. To paste, RIGHT click in PowerShell/Terminal._**
   
## iGPU/NVIDIA Node Launch
**_Note: Docker container self-destructs after closing simulation, you need to drag & drop the `<node>` folder into `src` every time._**
1. Download `<node>`.zip and unzip the folder.
2. Open a PowerShell/Terminal and follow [iGPU/NVIDIA Launch](https://github.com/CPP-F1TENTH-SDP/Labs/wiki/F1TENTH-Gym-ROS-%E2%80%90-Install-Guide#igpunvidia-launch), 🛑**STOP** after running:
   ```
   source /opt/ros/foxy/setup.bash
   source install/local_setup.bash

   ```
3. Run:
   ```
   tmux
   ```
4. After `tmux`, hit `CTRL + B, then C`. You now have 2 bash instances.

   _Note: Do not use CTRL for the key after 'then'. For more tmux commands visit: https://tmuxcheatsheet.com/_
5. Hit `CTRL + B, then P` (bash 0). Launch the simulation using:
   ```
   ros2 launch f1tenth_gym_ros gym_bridge_launch.py
   ```
6. In Docker Desktop, go to the active container and click on the vertical ellipsis, then "View Files". Under "Files", find the folder `sim_ws`.
7. In `sim_ws`, there is a folder named `src`. Drag & drop the unzipped <node> folder into the `src` folder.
    
   **Be sure that you are dragging the _folder_ into `src` and not the contents of the folder.**
8. Hit `CTRL + B, then N` (bash 1) & run:
   ```
   colcon build
   source /opt/ros/foxy/setup.bash
   source install/local_setup.bash

   ```
9. Then, run `<node>` using:
    ```
    ros2 run <node> <node>
    ```

## noVNC Node Launch
1. Download `<node>`.zip and unzip the folder.
2. Launch the simulation by following [noVNC Launch](https://github.com/CPP-F1TENTH-SDP/Labs/wiki/F1TENTH-Gym-ROS-%E2%80%90-Install-Guide#novnc-launch).
3. In Docker Desktop, go to sim 1 container and click on the vertical ellipsis, then "View Files". Under "Files", find the folder `sim_ws`.
4. In `sim_ws`, there is a folder named `src`. Drag & drop the unzipped <node> folder into the `src` folder.

   **Be sure that you are dragging the _folder_ into `src` and not the contents of the folder.**
5. Open another PowerShell/Terminal and run:
   ```
   colcon build
   source /opt/ros/foxy/setup.bash
   source install/local_setup.bash

   ```
6. Then, run `<node>` using:
   ```
   ros2 run <node> <node>
   ```

## Keyboard Control
1. Have the simulation launched and running.
2. Open another window/tab of PowerShell/Terminal and run:
   ```
   source /opt/ros/foxy/setup.bash
   source install/local_setup.bash
   ros2 run teleop_twist_keyboard teleop_twist_keyboard

   ```
2. To use the keyboard, make sure that the window/tab from step 2 is focused.
   2 ways to do this is:
   1. Split screen the PowerShell/Terminal and simulation
      
      OR
   
   2. Maximize the simulation and move the terminal to a corner.

## Changing the Map
_**Note: Do this before launching the simulation.**_

Download the `.png` and `.yaml` files from the F1TENTH GitHub and move it to a memorable location.
1. In Docker Desktop, go to active container and click on the vertical ellipsis, then "View Files". Under "Files", find the folder `sim_ws`.
2. In `sim_ws`, go to `src/f1tenth_gym_ros/config`. Right click `sim.yaml` and select "Edit file".

   Locate the maps directory within the config file:
   ```
   # map parameters
   map_path: '/sim_ws/src/f1tenth_gym_ros/maps/Spielberg_map'
   map_img_ext: '.png'
   ```
   Edit the "map_path" line to change the map you want to use.
   
   E.g: To change the Spielberg_map back to levine, edit the last part of "map_path".
   ```
   map_path: '/sim_ws/src/f1tenth_gym_ros/maps/levine'
   ```
3. Go to `sim_ws/src/f1tenth_gym_ros/maps` and drag & drop the two map files you downloaded earlier into the `maps` folder.
4. Run the following commands to rebuild and launch the simulation with the new map:
   ```
   colcon build
   source /opt/ros/foxy/setup.bash
   source install/local_setup.bash
   ros2 launch f1tenth_gym_ros gym_bridge_launch.py
   
   ```

## Lab 2 - safety_node

Download the latest `safety_node.zip` from [Releases](https://github.com/CPP-F1TENTH-SDP/Labs/releases).

_Note: The correct download has a cube icon and lists the size of the file._

Run using:
```
ros2 run safety_node safety_node
```

## Lab 3 - wall_follow
Download the latest `wall_follow.zip` from [Releases](https://github.com/CPP-F1TENTH-SDP/Labs/releases).

_Note: The correct download has a cube icon and lists the size of the file._

Run using:
```
ros2 run wall_follow wall_follow
```

## Lab 4 - gap_follow
⚠️**INCOMPLETE**⚠️

Download the latest `gap_follow.zip` from [Releases](https://github.com/CPP-F1TENTH-SDP/Labs/releases).

_Note: The correct download has a cube icon and lists the size of the file._

Run using:
```
ros2 run gap_follow reactive_node
```
## (NEW - 5/8/2024) Lab 6 - SLAM and Pure Pursuit 

⚠️**VERY INCOMPLETE**⚠️

Download the latest 'SLAM_package.zip' from [Releases](https://github.com/CPP-F1TENTH-SDP/Labs/releases).

_Note: The correct download has a cube icon and lists the size of the file._

Run using:
```
 ros2 run SLAM_package log_waypoint

```