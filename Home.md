# [Inchworm](https://www.colorhexa.com/b2ec5d)-[Iocaste](https://en.wikipedia.org/wiki/Iocaste_(moon)): Stopping a Train Before You Can Say "Oh no there is an obstacle ahead and I need to stop the train!"

Authours:
* Ethan Ney
* Jack Mills


## PROJECT OVERVIEW
In short, our project is the following:

![](./pov-our-project.png)

For our project, we are developing a computer-vision based obstacle detection and automatic braking
system for trains. A train can take up to 2 kilometres to stop [^1], meaning for a human driver to
safely stop a train, they must see an obstacle when they are more than 2 kilometres away. This
represents a safety risk, as it is harder for human conductors to notice obstacles that are farther
away, and limits the speed trains can travel and safely avoid collisions. To address this, our
project aims to develop a computer-vision based system to detect obstacles at longer distances, and
brake automatically, increasing train safety.

At a high level, the system will utilise a You Only Look Once (YOLO) computer vision model, running
on a Jetson NX Board using a Arducam camera, which will detect and classify obstacles. Then a
Slamtec RPLiDAR C1 LiDAR will measure the distance to the obstacle, which is used to determine the
adequate brake pressure to stop safely. The brake pressure is fed to a brake controller board, an
ESP-32 S3, which notifies the driver and automatically pulls the brake lever, stopping the train.
Via the websockets API, the system state is wirelessly sent to a base station from the brake
controller which can be used to monitor the system via its web dashboard. Additionally, the Jetson
NX board will use the ZeroMQ protocol to stream its camera feed to the web dashboard. If necessary,
the dashboard can also remotely brake the train. For more details on the system design, see these
pages.

* [[Deliverables and Key Performance Indicators]]
* [[System Overview]]
* [[Sensor Integration]]
* [[Wireless Network Communication]]
* [[Algorithms Schemes Used]]
* [[DIKW Pyramid Abstraction]]
* [[Project Management]]
* [[Advanced Libraries]]

[^1]: https://www.infrastructure.gov.au/sites/default/files/documents/rrcsc-community-resource-fact-sheet.pdf
