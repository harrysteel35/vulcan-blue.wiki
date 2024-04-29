# Wireless Network Communications

This project requires wireless communication with the mechanical flower to change its appearance depending on its surrounding environment. These measurements will be made using the sensors that are onboard the Thingy:52, and will be communicated to a nRF58240-DK through BLE transmission using iBeacon packets.


Data can be encoded into the *Major* and *Minor* parameters of an iBeacon broadcast. The Thingy:52 will repeatedly load the data collected from its sensors into these *Major* and *Minor* parameters to be broadcasted using BLE. The nRF58240-DK will receive these packets, extract and interpret the data before transmitting it to the PC GUI using Serial UART communication.

The data received by the GUI will be displayed for a user to see, and will also be published to an MQTT topic. An ESP32 will be set up with an application that is subscribed to that same topic, therefore receiving the sensor data. It will send the raw MQTT transmission via UART to a Nucleo-L496ZG, which will decode the data, and change its PWM outputs as required.

Message protocol diagrams for [BLE](https://github.com/harrysteel35/vulcan-blue/wiki/Bluetooth-Communication-Protocol) and [MQTT](https://github.com/harrysteel35/vulcan-blue/wiki/MQTT-Communication-Protocol) communications can be found on their respective subpages.