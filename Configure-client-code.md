Edit the config.ini to set the geographic location of the sensor within the GPS configuration section. The server side code is recommended to obfuscate the detailed location if privacy is a concern).

```ini
[GPS]
elevation = 1000
elevation_units = m
latitude_decimal = 53.445019
longitude_decimal = -113.357488```

In the Readings section, set the polling wait time for the client to read the sensor. The BME280 does not perform continuous sampling, so a poll rate of 60 seconds should be sufficient. For testing purposes, this can be set lower.

The location sea level pressure is in hectoPascals at sea level and is used by the sensor to calibrate "altitude". The value can be searched for on Google, but may need to be converted by kiloPascals.

```ini
[Readings]
wait_time_seconds = 60
location_sea_level_pressure = 1021```

The device section defines the communication protocol to address the BME280 over I2C. The SPI mode is not tested and the code is commented out at this time. The error ranges are provided based on the technical specifications for the BME280.

```ini
[Device]
# mode can be spi or i2c
mode = i2c
humidity_error_range = 0.1
pressure_error_range = 0.1
temperature_error_range = 1```

The MQTT section defines how to connect to the local MQTT broker that bridges to a remote broker. The username and password requires updating.

```ini
[MQTT]
client_name = WeatherSensor
server_name = localhost
server_port = 1883
local_timeout = 120
max_packets = 20
username = weather-api-user
password = secret
topic_humidity = weather/humidity
topic_pressure = weather/pressure
topic_temperature = weather/temperature```