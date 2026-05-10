# Roles

List of team members and their roles.

## Ethan Ney

* implementation of CV model
* LiDAR
* calculating desired break percentage (for now 0% or 100%)
* sending request to break controller
* streaming detected obstacle frames to base station
* building/3D printing break


## Jack Mills

Jack is responsible for the three subsystems: the dashboard, the base station, and the break
controller. He is responsible for implementing the web dashboard, ensuring it is able to display the
current state of the system and send break requests to the break controller. He is responsible for
the implementation of the base station, ensuring it can receive system state information from the
computer vision and break controller boards, and sending break requests to the break controller when
delivered from the dashboard. He is also responsible for the break controller, ensuring it can
receive and act on break requests, with the right priority, and properly control and receive
feedback from the break.
