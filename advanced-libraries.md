# Advanced Libraries

A list of advanced libraries/features and their uses in the Inchworm Iocaste project.


| Library/Feature | Use                                                                                                                                                                |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MQTT Library    | Protocol used for communication between the base station, and the computer vision and break controller boards                                                      |
| UART Library    | Serial protocol used for communication between the computer vision board and break controller board, and between the base station and PC hosting the web dashboard |
| GPIO Library    | Library used by break controller board to control obstacle detection LED                                                                                           |
| Message Queues  | Used by the break controller board to queue break requests                                                                                                         |
| PWM             | PWM library used to control break stepper motor                                                                                                                    |
| ADC Driver      | Used to read potentiometer connect to break pivot                                                                                                                  |
