### Setup
To get the simulation you will need the [rover_sim](https://github.com/WARRExploration/rover_sim) and [this](https://github.com/WARRExploration/Rover_II) repository and their dependencies. (joy, teleop_twist_joy, [~~roboticsgroup_gazebo_plugins~~](https://github.com/roboticsgroup/roboticsgroup_gazebo_plugins), urdf_tutorial).

To launch the simulation use the command
```
roslaunch rover_sim simulation_joy.launch
```
### Control
#### GUI
There should be a GUI where you can change the speed (linear, angular)

#### Gamepad
Keep `A` pressed and use the left joystick to drive around. Activate Powermode by holding `B` instead of `À`

### Troubleshooting
#### roboticsgroup_gazebo_plugins
**not needed anymore**
I had problems to build this plugin because I had a protobuf version which was not compatible with gazebo I suppose.
I solved the issue by downgrading my current version of `libprotobuf-dev` to the version 3.0.0
I did that by executing the command 
```
sudo aptitude remove libprotobuf-dev
``` 
and then **you will have to reject all the possible solutions (with n) until you reach the solution where it says it will downgrade.** I made the error and removed protobuf and all the packages which depended on it and after that i was not able to boot into a desktop environment because ubuntu-desktop depends on it. You will need aptitude for that.

#### joy
To use the joystick there has to be a device `/dev/input/js0`. If for some reason your joystick device is located somewhere else or it has another name you could change the device in the launch-file.