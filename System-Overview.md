![System Block Diagram](https://github.com/jacks-mills/Inchworm-Iocaste/blob/f757db54c782e7b69c9fa8272969cf2d73d329c4/CSSE4011_Flow_Diagram.png)

Top-level flowchart of software implementation (Jetson Sensor Board, ESP32 Brake Controller, PC Base Station)

## System Summary: Automated Braking Architecture

---

### **1. Jetson Sensor Board**
The "brains" of the operation, responsible for high-level perception and safety logic.

1.  **Initialize**: Power on and setup of sensors and communication protocols.
2.  **Read in camera frame**: Captures the live visual feed.
3.  **Run inference on camera frame**: Processes the image using AI models to identify objects.
4.  **Send camera frame**: Forwards the raw video feed (without bounding boxes) to the PC Base Station.
5.  **Person detected? (Decision)**: 
    * If **No**, loops back to step 2.
    * If **Yes**, proceeds to confirm distance.
6.  **Read in LiDAR scan**: Gathers precise depth data from the environment.
7.  **Get closest distance**: Checks the specific detection quadrant for the nearest obstacle.
8.  **Determine time to brake**: Calculates the required braking force or timing logic.
9.  **Send Braking Request**: Issues a command to the ESP32 Brake Controller.
10. **Read Brake State**: Receives a status update from the Brake Controller.
11. **Emergency State? (Decision)**: 
    * If **No**, returns to the camera loop.
    * If **Yes**, enters an **Idle** state.

---

### **2. ESP32 Brake Controller**
The "muscle" of the system, managing the mechanical execution of the brakes.

1.  **Boot**: Initial startup and hardware check.
2.  **Set State to IDLE**: Resets the controller status.
3.  **Clear LED / Disengage Stepper**: Ensures the physical brake is released.
4.  **Read in Brake Requests**: Polls for incoming signals from the Jetson or PC.
5.  **Brake? (Decision)**: 
    * If **No**, loops back to the Idle state.
    * If **Yes**, checks the state for logic branching.
6.  **Check State (Decision)**: 
    * If **Idle**, transitions the state to **Emergency/Braked**.
    * If **Emergency/Braked**, maintains current flow.
7.  **Read in potentiometer position**: Determines the current physical angle/position of the brake.
8.  **In Position? (Decision Loop)**:
    * If **No**, sets the Stepper Motor position and re-reads the potentiometer until the target is hit.
    * If **Yes**, proceeds to confirm status.
9.  **Send Braking State**: Reports the physical status back to the network.
10. **Check State (Decision)**: 
    * If **Braked/Idle**, returns to listening for new requests.
    * If **Emergency**, moves to the final **Break** (termination) state.

---

### **3. PC Base Station**
The monitoring hub and manual override interface.

1.  **Initialize**: Launches the GUI and monitoring software.
2.  **Read in camera frame**: Receives the visual data from the Jetson.
3.  **Display camera frame**: Renders the live feed for the operator.
4.  **Read in brake state**: Polls the status of the ESP32.
5.  **Display brake state**: Updates the UI with the current braking status.
6.  **Read in Stepper Request**: Captures automated or manual stepper motor instructions.
7.  **Display stepper request**: Updates the UI for operator awareness.
8.  **Read in Potentiometer Position**: Monitors the actual mechanical feedback.
9.  **Display potentiometer position**: Updates the UI.
10. **Loop**: Continues the cycle by returning to the camera frame step.

**Manual Interrupts**
* **Brake Button Pushed**: Immediately sends a **Braking Request** to the Brake Controller.
* **Emergency Button Pushed**: Immediately sends an **Emergency Braking Request** to the Brake Controller.