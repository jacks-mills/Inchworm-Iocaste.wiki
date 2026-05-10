# Wireless Network Communication

Breakdown of the wireless communication required for the project.

## Protocol
The protocol used for wireless communication will be TCP/IP via the socket api. Message have the
following format. 

```
    +--------+-----------+-----------+--------------------+
    | type   | reserved  |   size    |        data        |
    | 1 byte | 3 bytes   |  4 bytes  |     size bytes     |
    +--------+-----------+-----------+--------------------+
    0        1           4           8                    N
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

<!--
```mermaid
graph LR
    A[Brake Controller] -->|brake state| R[Base Station]
    B[Sensor Board] -->|obstacle frame| R
    R -->|brake request| A
```
-->
