# Network Communication

Breakdown of the wireless communication required for the project.

## Protocol
To communicate between the base station and the brake controller a MQTT connection will be established with the base station as the host and the brake controller as the client. MQTT has been chosen for it's reliability requiring acknowledgement from both sides of the connection. The data will be transmitted via JSON packets. The connection between the sensor board and the brake controller will follow a similar setup with the exception being that the connection will be wired communicating over USB/UART serial. This ensures a robust connection with optimal speed for data transfer between the sensor board and brake controller. The following topics will be established with the transmitting device and JSON packet structure listed: 
* Brake Requests - Base Station

* System State - Brake Controller

For communications between the sensor board and the base station, communications will be over ZeroMQ for its flexibility and high-frame-rate. The following messages will be sent over this connection:
* Output of Image Detection - Jetson Sensor Board

* Control Signals - Base Station

## Topology
There are three end points for wireless communication:
* The Base Station
* The Sensor Board
* The Brake Controller Board

The topology of these nodes is as follows
```mermaid
sequenceDiagram
    participant S as Sensor Board
    participant B as Base Station
    participant C as Brake Controller

    S->>B: obstacle frame
    B->>C: brake request
    C->>B: brake state
```
