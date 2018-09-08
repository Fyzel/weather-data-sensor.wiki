The tested MQTT configuration is shown below.

![MQTT Bridging](https://github.com/Fyzel/weather-data-sensor/blob/master/images/mqtt_bridge.png)

The configuration requires MQTT to be installed in two locations. The first is the _Local MQTT Broker_ on the local Raspberry Pi to act as a local broker for queuing weather sensor data. The second is the _Remote MQTT Broker_ on a central server that receives the data and dequeues the data for storage into a remote database.

The Raspberry Pi's Local MQTT Broker service is responsible for transporting the data over a MQTT bridge to a central remote MQTT server.