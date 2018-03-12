# Configuring Raspbian

Install Raspbian Stretch then:

```
sudo apt-get install pygame
sudo apt-get install pip
pip install transitions

# Set the timezone to Detroit, the new silicon valley
raspi-config
```

# Soldering everything together

| Signal | Pin | Pin | Signal |
| ------ | --- | --- | ------ |
| 3.3v | 1 | 2 | 5v |
| Cyclotron | 3 | 4 | 5v |
| Cyclotron | 5 | 6 | GND |
| Cyclotron | 7 | 8 |  |
| GND | 9 | 10 |  |
| Cyclotron | 11 | 12 |  |
| Fire | 13 | 14 | GND |
| Theme | 15 | 16 | Switch |
|  | 17 | 18 |  |
|  | 19 | 20 | GND |
|  | 21 | 22 |  |
|  | 23 | 24 |  |
|  | 25 | 26 |  |
|  | 27 | 28 |  |
| Power Cell | 29 | 30 | GND |
| Power Cell | 31 | 32 | Power Cell |
| Power Cell | 33 | 34 | GND |
| Power Cell | 35 | 36 | Power Cell |
| Power Cell | 37 | 38 | Power Cell |
| GND | 39 | 40 |  |

# Making it run at startup

```
cp proton-pack.service /lib/systemd/system
sudo systemctl enable proton-pack.service
```