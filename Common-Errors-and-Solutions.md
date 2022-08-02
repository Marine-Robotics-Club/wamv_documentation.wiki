This is an ongoing list of common errors and solutions we have seen when deploying our system
* Running `catkin_make` on first go around may fail  
  * Re-running the `catkin_make` command should allow it to compile as the previously  broken dependency should have compiled
* The physical system stops compiling due to changes made in the future error
  * This is due to no RTC on the system, when it boots up, there is no guarantee on what time it thinks it is at
  * Running `sudo find ~/catkin_ws -exec touch -am '{}' \;` will open and edit all files resetting the edited time on them