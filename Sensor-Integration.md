# Sensor Implementation & Integration

#### **What sensors are used?**
The system relies on a combination of visual, spatial, and mechanical sensors distributed across the computing modules:
* **Arducam:** Acts as the primary visual sensor attached to the Jetson Sensor Board.
* **RPLiDAR C1:** Serves as the spatial depth sensor, also connected to the Jetson.
* **Potentiometer:** Functions as a mechanical feedback sensor wired to the ESP32 Brake Controller.

#### **What type of data is required?**
To execute the automated braking logic successfully, the system continuously ingests three distinct data streams:
* **Camera Frames:** Live video feed captured by the Arducam for AI object detection.
* **LiDAR Scans:** Point-cloud depth data from the RPLiDAR to measure the physical distance of obstacles.
* **Voltages:** Analog electrical readings from the potentiometer used to calculate the physical angle and position of the brake mechanism.

#### **How are the sensors integrated?**
The sensors are tightly coupled through a multi-stage verification process that bridges AI perception with mechanical execution:

1.  **Vision-to-Depth Integration (Jetson Board):** The system uses targeted sensor fusion rather than raw data processing. First, the **Arducam** captures a frame, and the Jetson runs it through a **YOLO model** to detect potential hazards (like a person). If a person is detected, the system generates bounding boxes. It then integrates the **RPLiDAR C1** data by polling only the specific LiDAR scans that correspond to that bounding box's detection quadrant. This allows the system to confirm *what* the object is (Camera) and exactly *how far away* it is (LiDAR).

2.  **Logic-to-Mechanical Integration (ESP32 Board):** Once the Jetson determines a braking action is required, the ESP32 takes over mechanical control. To ensure the stepper motor actually engages the physical brakes, the ESP32 measures **voltages** from the potentiometer. Because the potentiometer is mechanically linked to the brake setup, its voltage output corresponds directly to the brake's physical position. The ESP32 continuously reads these voltages in a feedback loop ("In Position?" check) to confirm that the mechanical braking actions commanded by the system are being successfully executed.