# Network Communication

Breakdown of the wireless communication required for the project.

## Protocol

For communication between the Base Station and the Brake Controller, the web socket libray was
chosen. Web Sockets prioritises low-latency and message flexibility and control. Serialised JSON
will be used as the contents of messages, and will have the following structure.

```
# Brake state message
{
    "message type": "brake state",
    "data": <brake percentage>
}

# Brake request message
{
    "message type": "break request",
    "data": <brake percentage>
}

```

The connection between the sensor board and the brake controller will follow a similar setup with
the exception being that the connection will be wired communicating over USB/UART serial. This
ensures a robust connection with optimal speed for data transfer between the sensor board and brake
controller. Communication between the sensor board and brake controller will use the brake state and
brake request messages.

For communications between the sensor board and the base station, communications will be over ZeroMQ
for its flexibility and high-frame-rate. The sensor board will stream its camera visuals and
distance-to-object to the base station to be displayed via the web dashboard, this is the message
format that will be used.

```
# CV image message
{
    "message type": "image and distance",
    "data" : {
        "image": [<byte array>],
        "distance": <distance int>
    }
}

```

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
