# Machine Learning Approach

The core of the detection pipeline utilizes the **YOLOv8** architecture (via the **Ultralytics** library) to achieve high-speed, real-time object identification. YOLOv8 is selected for its proven balance between mean Average Precision (mAP) and the low-latency performance required for reactive safety systems.

* **Training and Optimization:** The model is trained using the Ultralytics framework, allowing for streamlined export to high-performance formats. To maximize the hardware capabilities of the **NVIDIA Jetson**, the trained model is converted into a **TensorRT** engine. This optimization utilizes layer fusion and precision calibration (such as FP16) to significantly reduce inference latency.
* **GPU Acceleration:** To prevent CPU bottlenecks during high-speed processing, **CUDA C++** is implemented to offload the model inference to the Jetson’s integrated GPU. This ensures the system can process camera frames at a high frequency while keeping the CPU available for concurrent task management and sensor polling.

# Sensor Fusion Approach

The system employs a "Vision-Guided Spatial Query" logic to bridge the gap between 2D image detection and 3D environmental data. This fusion is critical for confirming hazards and calculating precise braking triggers.

* **Bounding Box Mapping:** Upon successful detection, the YOLOv8 model generates 2D bounding boxes. These boxes are post-processed to determine the object's horizontal center-point relative to the camera's Field of View (FOV). 
* **Quadrant Slicing:** The horizontal FOV is mapped to the **RPLiDAR C1’s** 360-degree scan data. Specifically, the environment is divided into **45-degree quadrants**. The system identifies which specific quadrant correlates to the center-point of the detected YOLO bounding box.
* **Distance Detection & Validation:** Once the relevant 45-degree quadrant is identified, the system polls the LiDAR data within that specific slice to find the **closest distance** reading. 
    * **Braking Logic:** This distance is used as the primary metric to determine when to engage the brakes based on the calculated time-to-collision.
    * **Validation:** The LiDAR acts as a physical "sanity check" for the ML model. By comparing the visual detection to a physical distance measurement, the system can validate that a real object exists in that space, effectively filtering out potential false positives or phantom detections.