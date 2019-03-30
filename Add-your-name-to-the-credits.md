To make sure that you know your way around the project structure, are able to launch the simulation with the latest updates by other team members, and are able to add your own updates, please add your name to the credits inside the simulation. For experienced coders this task should not take more than 10 minutes. 

If you have problems setting up your development environment, getting the simulation to run, finding the correct changes to make in the code, pushing your changes to other team members, or anything else, please don't hesitate to ask your team members, we are happy to help.

***
To test our rover location, movement and planning algorithms, we have created a 3D environment and robot model in the simulation software Gazebo. We are using RViz (a visualization tool in ROS) to collect data like camera streams or motor positions from Gazebo (and later the real-world rover), and to plan which actions the rover should undertake. We communicate between the programs using ROS topics (you can show all the current information streams while the simulation is going by running `rostopic echo`+ one of the rostopics listed in the tab-autocompletion)

On our rover and on our personal development computers, we are working inside a big Catkin Workspace. In there we put 
the rover subsystems, which correspond to the GitHub repositories, in seperate folders inside the src directory, e.g. `workspace/src/rover_sim`. These folders act as ROS packages, so we can use the ROS command `roslaunch` to start the simulation or other subsystems. This wiki contains helpful links and more information if you want to understand further how all these programs work together.

##





