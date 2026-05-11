# [Inchworm](https://www.colorhexa.com/b2ec5d)-[Iocaste](https://en.wikipedia.org/wiki/Iocaste_(moon)): Stopping a Train Before You Can Say "Oh no there is an obstacle ahead and I need to stop the train!"

Authours:
* Ethan Ney
* Jack Mills

See [[Roles|roles]] for more.


## PROJECT OVERVIEW
In short, our project is the following:

![](./pov-our-project.png)

For our project, we are developing a computer-vision based obstacle detection and automatic breaking
system for trains. A train can take up to 2 kilometres to stop [^1], meaning for a human driver to
safely stop a train, they must see an obstacle when they are more than 2 kilometres away. This
represents a safety risk, as it is harder for human conductors to notice obstacles that are farther
away, and limits the speed trains can travel and safely avoid collisions. To address this, our
project aims to develop a computer-vision based system to detect obstacles at longer distances, and
break automatically, increasing train safety.

At a high level, the system will utilise a You Only Look Once (YOLO) computer vision model, running
on a Jetson NX Board using a Arducam camera, which will detect and classify obstacles. Then a
Slamtec RPLIDAR C1 LiDAR will measure the distance to the obstacle, which is used to determine the
adequate break pressure to stop safely. The break pressure is fed to a break controller board, an
ESP-32 S3, which notifies the driver and automatically pulls the break lever, stopping the train.
Via the MQTT protocol, the system state is wirelessly sent to a base station which can be used to
monitor the system via its web dashboard. The dashboard displays the break pressure and a feed from
the Arducam camera used for object detection. If necessary, the dashboard can also remotely break
the train. For more details on the system design, see these pages.

* [[Deliverables and Key Performance Indicators]]
* [[System Overview]]
* [[Sensor Integration]]
* [[Wireless Network Communication]]
* [[Algorithms Schemes Used]]
* [[DIKW Pyramid Abstraction]]
* [[Project Management]]
* [[Advanced Libraries]]

[^1]: https://www.infrastructure.gov.au/sites/default/files/documents/rrcsc-community-resource-fact-sheet.pdf
