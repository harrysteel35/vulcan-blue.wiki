As briefly explained on the [Wireless Network Communications](https://github.com/harrysteel35/vulcan-blue/wiki/Wireless-Network-Communications) page, the PC GUI application will act as a base node for the system. This application will be sending data over MQTT to be received, decoded and displayed using the mechanical flower. Four data points will need to be sent over MQTT from the PC GUI application to the mechanical flower (via an M5Core2), these are:

* Red LED brightness percentage (0 to 255)
* Green LED brightness percentage (0 to 255)
* Blue LED brightness percentage (0 to 255)
* Flower petal open percentage (0 to 100)


These data transmissions should be encoded using JSON format. For example:

```
{
  "Red": 255
  "Green": 128
  "Blue": 0
  "Servo": 45
}
```

## MQTT Message Protocol Diagram

A message protocol diagram for the MQTT communication can be found in the figure below:

<img width="538" alt="mpd from gui" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/1cbe31bc-d859-49f7-b33c-7556210d4e16">


