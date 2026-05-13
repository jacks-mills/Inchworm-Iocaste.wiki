# Project Timeline

A timeline of the tasks required to finish the project.

```mermaid
%%{init: { 'theme': 'base', 'gantt': { 'titleFontSize': 20, 'barHeight': 30, 'fontSize': 12, 'labelFontSize': 12, 'leftPadding': 150 }, 'themeVariables': { 'ganttTaskTextDarkColor': '#FFFFFF', 'ganttTaskTextColor': '#FFFFFF', 'ganttTaskTextFontSize': '12px' } } }%%
gantt
    dateFormat  YYYY-MM-DD
    title Inchworm Iocaste Project Timeline
    axisFormat %m-%d
    
    section Implement Sensor Board
    Collect images and label                         :a1_1, 2026-05-13, 3d
    Train and test YOLO model                        :a1_2, after a1_1, 2d
    Test LiDAR distance sensing                      :a1_3, 2026-05-13, 2d
    Develop C++ CUDA/TensorRT Inference              :a1_4, after a1_2, 4d
    Implement ZeroMQ communications                  :a1_6, 2026-05-15, 5d
    Integrate Frame Trans. and Distance Meas.        :a1_5, after a1_4, 2d

    section Implement Brake Hardware
    3D print components                              :a2_1, 2026-05-13, 2d
    Assemble lever                                   :a2_2, after a2_1, 1d
    Wire in components                               :a2_3, after a2_2, 2d

    section Implement Brake Controller
    Implement Web Socket Client                      :a3_1, 2026-05-13, 4d
    Setup Potentiometer Reading (Threaded)           :a3_5, after a2_3, 2d
    Implement control of stepper motor position      :a3_3, after a2_3, 3d
    Implement Brake System State Machine             :a3_4, after a3_3, 3d
    Test Web socket comms with Base Station          :a3_2, after a3_1, 2d

    section Implement Base Station
    Implement Web Socket Host                        :a4_1, 2026-05-13, 4d
    Implement ZeroMQ communications                  :a4_2, 2026-05-15, 5d
    Write web dashboard application                  :a4_3, after a4_1, 5d
```

# Roles

List of team members and their roles.

## Ethan Ney
Ethan and Jack will share responsibility for collecting and labelling model training data and assembling and developing the brake lever system. Ethan will be responsible for procuring components, training the YOLO v8 model and C++ CUDA/TensorRT inference and incorporating LiDAR data for a basic sensor fusion to determine distance of object. 

## Jack Mills

Jack and Ethan will share responsibility for working on collecting and labelling model training
data, and assembling the 3D printed brake-lever. Jack will be responsible for establishing
communication between the Jetson, and the Base Station via the ZeroMQ protocol, and for designing
and implementing the web dashboard. He will also be responsible for calculating the braking
percentage for the Brake Controller, and for implementing the connection between the Brake
Controller and the brake actuators.


