1. Install the required Raspbian packages

```bash
sudo apt-get install python3 python-rpi.gpio python3-rpi.gpio python-rpi.gpio-dbgsym raspi-gpio
```

2. Enable SSH using _raspi-config_.

```bash
sudo raspi-config
```

Select _Interfacing Options_ and then _P2 SSH_. When prompted with _Would you like the SSH server to be enabled?_, select _Yes_.

3. Enable the I2C kernel module using _raspi-config_.

```bash
sudo raspi-config
```
Select _Interfacing Options_ and then _P5 I2C_. When prompted with _Would you like the ARM I2C interface to be enabled?_, select _Yes_.

4. Reboot the Raspberry Pi

```bash
sudo reboot now
```
