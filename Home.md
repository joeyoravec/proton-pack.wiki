# Obtain the parts

- [Raspberry Pi Zero](http://www.microcenter.com/product/486575/zero_w)
- [MakerSpot Proto Board](https://www.amazon.com/MakerSpot-Raspberry-Proto-Breadboard-Prototyping/dp/B01J9JEGZM/ref=sr_1_4?ie=UTF8&qid=1520815791&sr=8-4&keywords=makerspot+prototyping)
- [Adafruit I2S bonnet](https://www.adafruit.com/product/3346)
- M2.5 standoffs: 12mm, 15mm ([link](https://www.amazon.com/gp/product/B072N84VM3/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1))
- 5mm LEDs: red, blue
- Proto board 20mm x 80mm ([link](https://www.amazon.com/gp/product/B01IONQQ3Y/ref=oh_aui_detailpage_o03_s01?ie=UTF8&psc=1))
- [Raspberry Pi Zero stacking header](https://www.amazon.com/gp/product/B075VNBD3R/ref=oh_aui_detailpage_o03_s01?ie=UTF8&psc=1)
- [NTE 54-394 pushbutton](http://www.microcenter.com/product/392764/Pushbutton_Off-On_SPDT_Momentary_Switch)
- [NTE 54-395 switch](http://www.microcenter.com/product/422396/Subminiature_Bat_Handle_Toggle_Switch)

# Configuring Raspbian

Install Raspbian Stretch then

1. On the DOS filesystem `touch ssh` to enable ssh
2. On the DOS filesystem edit `wpa_suplicant.conf` with Unix-style line endings to specify the WiFi access point

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```

3. Boot the Pi, then login with `ssh pi@raspberrypi.local` to setup the software

```
sudo apt-get install pygame
sudo apt-get install pip
pip install transitions

# Set the timezone to Detroit, the new silicon valley
raspi-config
```

4. Setup the i2s adafruit board

# 3D print the brackets

Download and print the cyclotron and power cell brackets: https://www.thingiverse.com/thing:2839822

# Soldering everything together

| Signal | Pin | Pin | Signal |
| ------ | --- | --- | ------ |
| 3.3v | 1 | 2 | 5v |
| Cyclotron | 3 | 4 | 5v |
| Cyclotron | 5 | 6 | GND |
| Cyclotron | 7 | 8 | UART |
| GND | 9 | 10 | UART |
| Cyclotron | 11 | 12 | Bonnet |
| Fire | 13 | 14 | GND |
| Theme | 15 | 16 | Switch |
| 3.3v | 17 | 18 |  |
|  | 19 | 20 | GND |
|  | 21 | 22 |  |
|  | 23 | 24 |  |
| GND | 25 | 26 |  |
|  | 27 | 28 |  |
| Power Cell | 29 | 30 | GND |
| Power Cell | 31 | 32 | Power Cell |
| Power Cell | 33 | 34 | GND |
| Bonnet | 35 | 36 | Power Cell |
| Power Cell | 37 | 38 | Power Cell |
| GND | 39 | 40 | Bonnet |

# Making it run at startup

```
cp proton-pack.service /lib/systemd/system
sudo systemctl enable proton-pack.service
```

# References

- https://packaging.python.org/tutorials/installing-packages/
- https://learn.adafruit.com/adafruit-speaker-bonnet-for-raspberry-pi?view=all
- https://raspberrypi.stackexchange.com/questions/76667/debouncing-buttons-with-rpi-gpio-too-many-events-detected
- https://learn.adafruit.com/read-only-raspberry-pi/overview