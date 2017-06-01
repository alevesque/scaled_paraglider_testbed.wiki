Welcome to the Scaled Paraglider Testbed wiki!

To do:

* tune PID constants
* add maneuvers (setpoint arrays)
- separate thread for wingover where it goes to a certain angle then if vel is close to zero the weight shifts to the other side, repeat until vel > other amount (cuz dont want it swinging wildly forever)

Dependencies for compiling:
libconfig8-dev