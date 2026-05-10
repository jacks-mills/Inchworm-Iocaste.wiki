# Project Timeline

A timeline of the tasks required to finish the project.

```mermaid
gantt
        dateFormat  YYYY-MM-DD
        title Inchworm Iocaste Project Timeline
        axisFormat %Y-%m-%d
        section Implement Sensor Board (Ethan)
        Train and test YOLO model                              : e1_1, 2026-05-13, 7d
        Test LiDAR distance sensing                            : e1_2, 2026-05-13, 7d
        Mount sensors to board                                 : e1_3, 2026-05-18, 3d
        Integrate obstacle detection and distance measurement  : e1_4, after e1_2, 2d
        Implement brake requests                               : e1_5, after e1_2, 2d
        Implement state communication                          : e1_6, after e1_2, 2d
        section Implement Brake (Ethan)
        3D print components                                    : e2_1, 2026-05-18, 2d
        Assemble components                                    : e2_2, after e2_1, 1d
        Integrate stepper motor                                : e2_3, after e2_2, 2d
        Integrate potentiometer                                : e2_4, after e2_2, 2d
        Integrate LED                                          : e2_5, after e2_2, 2d
        Wire with Brake Controller board                       : e2_6, after e2_3, 2d
        section Implement Brake Controller (Jack)
        Write brake request receive handler                    : j1_1, 2026-05-13, 7d
        Write brake feedback transmit handler                  : j1_2, 2026-05-13, 7d
        Write brake controller functionality                   : j1_3, after j1_1, 4d
        Write state information transmit handler               : j1_4, after j1_3, 2d
        section Implement Base Station (Jack)
        Write brake controller state request handler           : j2_1, 2026-05-13, 7d
        Write brake controller brake request handler           : j2_2, 2026-05-13, 7d
        Write sensor board state request handler               : j2_3, after e1_6, 2d
        Write dashboard transmit handler                       : j2_4, after j2_1, 2d
        Write dashboard receive handler                        : j2_5, after j2_1, 2d
        section Implement Dashboard (Jack)
        Write serial receive handler                           : j3_1, 2026-05-16, 4d
        Write serial transmit handler                          : j3_2, 2026-05-16, 4d
        Write Flask application                                : j3_3, after j3_2, 4d
        Write HTML/CSS                                         : j3_4, after j3_2, 4d
```
