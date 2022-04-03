# ezviz.net

This project consists of a number of modules

* [A base .NET library that interacts with the the ezviz API](./library)
* [An MQTT service that publishes status updates and alarms to MQTT and allows arming of cameras](./mqtt)
  * [A Linux systemd service binary](./systemd)
  * [A Windows service binary](./windows)
* [A CLI for interacting with the ezviz API](./cli)
