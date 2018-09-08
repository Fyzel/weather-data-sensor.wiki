In order to confirm that the MQTT configuration on the Raspberry Pi functions as expected, perform the following tasks.

1. On the _Local MQTT Broker_, enable the `logging all` option in `/etc/mosquitto/conf.d/default.config` to troubleshoot the connection.

2. Restart Mosquitto.

```bash
sudo service mosquitto stop && sudo service mosquitto start
```

3. tail the Mosquitto log to trace the debugging messages.

```bash
sudo tail -f /var/log/mosquitto/mosquitto.log
```

4. Connect a MQTT subscriber to the _Local MQTT Broker_. Specify the QOS as _2_, the _test_ topic, and the username and password.

```bash
mosquitto_sub -h localhost -p 1883 -q 2 -t "test" -u "weather-api-user" -P "secret"
```

5. A test message can be queued to the _Local MQTT Broker_ to confirm local communication.

```bash
mosquitto_pub -h localhost -p 1883 -t "test" -m "hello password protected world" -u "weather-api-user" -P "secret" -d
```

This will result in the message _hello password protected world_ in the subscriber's output.

6. The _Remote MQTT Broker_'s connectivity can be confirmed by running `mosquitto_sub` on the remote server or installing [mqtt-spy](https://www.eclipse.org/paho/components/mqtt-spy/) and connecting remotely.

There may be a slight delay between the bridged messages.