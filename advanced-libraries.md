# Advanced Libraries

A list of advanced libraries/features and their uses in the Inchworm Iocaste project.


| Library/Feature | Use                                                                                                                                                                |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MQTT Library    | Protocol used for communication between the base station and brake controller                                                     |
| UART Library    | Serial protocol used for communication between the Jetson sensor board and brake controller board |
| GPIO Library    | Library used by break controller board to control obstacle detection LED                                                                                           |
| Stepper Library | To control the stepper motor adjusting the position of the brake lever                                                                                                                    |
| ADC Driver      | Used to read the position of the brake lever through the connected potentiometer                                                                                                                |
| Message Queues  | Used to share data between lever position reading, stepper motor controller, MQTT communication, UART communication and FSM threads                                                                                                         |
| Threads | For concurrent action of lever position reading, stepper motor controller, MQTT communication, UART communication and FSM
