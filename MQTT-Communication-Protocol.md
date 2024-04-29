As briefly explained on the [Wireless Network Communications](https://github.com/harrysteel35/vulcan-blue/wiki/Wireless-Network-Communications) page, the PC GUI application will act as a base node for the system. This application will be sending data over MQTT to be received, decoded and displayed using the mechanical flower. Four data points will need to be sent over MQTT from the PC GUI application to the mechanical flower (via an ESP32), these are:

* Flower petal open percentage (0 to 100)
* Red LED brightness percentage (0 to 100)
* Green LED brightness percentage (0 to 100)
* Blue LED brightness percentage (0 to 100)

These data transmissions should be encoded using JSON format. For example:

```
{
  "Red LED": 100
  "Green LED": 100
  "Blue LED": 100
  "Flower open closed": 100
}
```

## MQTT Message Protocol Diagram

A message protocol diagram for the MQTT communication can be found in the figure below:

<img width="551" alt="MQTT Message Protocol Diagram" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/0970c2e9-ff91-4e6b-a3ad-9de9cf883e46">


