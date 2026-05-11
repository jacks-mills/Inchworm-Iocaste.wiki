# Project Timeline

A timeline of the tasks required to finish the project.

```mermaid
gantt
        dateFormat  YYYY-MM-DD
        title Inchworm Iocaste Project Timeline
        axisFormat %Y-%m-%d
        section Implement Sensor Board
        Collect images and label                               : a1_1, 2026-05-13, 3d
        Train and test YOLO model                              : a1_2, 2026-05-13, 1d
        Test LiDAR distance sensing                            : a1_3, 2026-05-13, 1d
        Develop C++ CUDA/TensorRT Inference                    : a1_4, 2026-05-13, 4d
        Integrate Frame Transformation and Distance Measurement: a1_5, after e1_2, 2d
        Implement ZeroMQ communications                        : a1_6, 2026-05-13, 7d
        section Implement Brake
        3D print components                                    : a2_1, 2026-05-18, 2d
        Assemble lever                                         : a2_2, after e2_1, 1d
        Wire in components                                     : a2_3, after e2_2, 2d
        section Implement Brake Controller
        Implement MQTT Client                                  : a3_1, 2026-05-13, 7d
        Test MQTT communications with Base Station             : a3_2, 2026-05-13, 7d
        Implement control of stepper motor position            : a3_3, after j1_1, 4d
        Implement Brake System State Machine                   : a3_4, after j1_3, 2d
        Setup Potentiometer Reading (Threaded)                 : a3_5, 2026-05-13, 7d
        section Implement Base Station
        Implement MQTT Host                                    : a4_1, 2026-05-13, 7d
        Implement ZeroMQ communications                        : a4_2, 2026-05-13, 7d
        Write GUI application                                  : a4_3, after e1_6, 2d
```

# Roles

List of team members and their roles.

## Ethan Ney
* Procuring components
* Image collection and labelling
* Training of YOLO model for image detection
* Implementation of CUDA/TensorRT inference
* Incorporating LiDAR data and sensor fusion
* 3D printing and assembling brake lever
* Implementing MQTT connection between Brake Controller and Base Station
* Implementing potentiometer reading, stepper motor control and LED indicator


## Jack Mills
* Image collection and labelling
* Establishing ZeroMQ connection between Jetson Sensor Board and Base Station
* Designing and implementing GUI application on Base Station 
* Assembling brake lever
* Calculating desired break percentage (for now 0% or 100%)
* Implementing potentiometer reading, stepper motor control and LED indicator