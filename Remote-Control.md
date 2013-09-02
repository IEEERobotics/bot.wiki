### Controller App

#### Features

##### Required Features

* Allow for translational movement.
* Allow for rotational movement.
* Allow for dart firing.
* Easily connect to and control the robot.

##### Desirable Features

* Allow for subscriptions to log output by logging level.
* Allow multiple controller apps to connect to the robot at the same time. The robot should execute commands from any controller in order of time received. This would allow for seamless sharing of control between drivers, with the humans implementing the concurrency protocol. Multiple users would also be able to subscribe to log output, while one driver controls the robot.
* Support other status updates, in addition to log output. For example, provide translational speed/direction, rotational speed/direction, darts-remaining count, IR feedback, ultrasonic feedback and camera monitoring.
* Support iOS and Android.

#### GUI

##### Proposal 0
![Editable Google Drawing of remote control GUI proposal 0][1]

[Editable Google Drawing][2]

##### Proposal 1

![Editable Google Drawing of remote control GUI proposal 1][3]

[Editable Google Drawing][4]

[1]: https://lh5.googleusercontent.com/-OKZYkVGQZ-M/UiQ2IQ_no5I/AAAAAAAASC0/vOw7NtV-4Uo/w684-h412-no/Selection_263.png
[2]: https://docs.google.com/drawings/d/1CJTGgO5jYPcGadAgYhOvQI19CYD2ul7D5jtFmGA-99Y/edit?usp=sharing
[3]: https://lh3.googleusercontent.com/-F07sQcNR7EY/UiTfOFUNW9I/AAAAAAAASDM/WFCyNxiYNLM/w704-h371-no/Selection_264.png
[4]: https://docs.google.com/drawings/d/1wZHBY6sCA4GEulxXyf7Y3IxywueTnLU7LiOHSwNv5YE/edit?usp=sharing