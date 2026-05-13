![System Block Diagram](https://github.com/jacks-mills/Inchworm-Iocaste/blob/f757db54c782e7b69c9fa8272969cf2d73d329c4/CSSE4011_Flow_Diagram.png)

Top-level flowchart of software implementation (Jetson Sensor Board, ESP32 Brake Controller, PC Base Station)

System Summary: Automated Braking Architecture
1. Jetson Sensor Board
The "brains" of the operation, responsible for high-level perception and safety logic.

Initialize: Power on and setup of sensors and communication protocols.

Read in camera frame: Captures the live visual feed.

Run inference on camera frame: Processes the image using AI models to identify objects.

Send camera frame: Forwards the raw video feed (without bounding boxes) to the PC Base Station.

Person detected? (Decision):

If No, loops back to step 2.

If Yes, proceeds to confirm distance.

Read in LiDAR scan: Gathers precise depth data from the environment.

Get closest distance: Checks the specific detection quadrant for the nearest obstacle.

Determine time to brake: Calculates the required braking force or timing logic.

Send Braking Request: Issues a command to the ESP32 Brake Controller.

Read Brake State: Receives a status update from the Brake Controller.

Emergency State? (Decision):

If No, returns to the camera loop.

If Yes, enters an Idle state.

2. ESP32 Brake Controller
The "muscle" of the system, managing the mechanical execution of the brakes.

Boot: Initial startup and hardware check.

Set State to IDLE: Resets the controller status.

Clear LED / Disengage Stepper: Ensures the physical brake is released.

Read in Brake Requests: Polls for incoming signals from the Jetson or PC.

Brake? (Decision):

If No, loops back to the Idle state.

If Yes, checks the state for logic branching.

Check State (Decision):

If Idle, transitions the state to Emergency/Braked.

If Emergency/Braked, maintains current flow.

Read in potentiometer position: Determines the current physical angle/position of the brake.

In Position? (Decision Loop):

If No, sets the Stepper Motor position and re-reads the potentiometer until the target is hit.

If Yes, proceeds to confirm status.

Send Braking State: Reports the physical status back to the network.

Check State (Decision):

If Braked/Idle, returns to listening for new requests.

If Emergency, moves to the final Break (termination) state.

3. PC Base Station
The monitoring hub and manual override interface.

Initialize: Launches the GUI and monitoring software.

Read in camera frame: Receives the visual data from the Jetson.

Display camera frame: Renders the live feed for the operator.

Read in brake state: Polls the status of the ESP32.

Display brake state: Updates the UI with the current braking status.

Read in Stepper Request: Captures automated or manual stepper motor instructions.

Display stepper request: Updates the UI for operator awareness.

Read in Potentiometer Position: Monitors the actual mechanical feedback.

Display potentiometer position: Updates the UI.

Loop: Continues the cycle by returning to the camera frame step.

Manual Interrupts

Brake Button Pushed: Immediately sends a Braking Request to the Brake Controller.

Emergency Button Pushed: Immediately sends an Emergency Braking Request to the Brake Controller.