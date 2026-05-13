# Advanced Libraries

A list of advanced libraries/features and their uses in the Inchworm Iocaste project.

| Library/Feature    | Use                                                                                                                            |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Web Socket Library | API used for communication between the base station and brake controller                                                       |
| UART Library       | Serial protocol used for communication between the Jetson sensor board and brake controller board                              |
| GPIO Library       | Library used by brake controller board to control obstacle detection LED                                                       |
| Stepper Library    | Library used to control the stepper motor and adjust the position of the brake lever                                           |
| ADC Driver         | Used to read the position of the brake lever through the connected potentiometer                                               |
| Message Queues     | Used to store brake requests received by the brake controller, via UART or web socket messages                                 |
| Threads            | Used by the brake controller to simultaneously monitor and control the brake position, and to listen and handle brake requests |

