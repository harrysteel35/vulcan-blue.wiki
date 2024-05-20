# Wireless Network Communications

This project requires wireless communication with the mechanical flower to change its appearance depending on its surrounding environment. These measurements will be made using the sensors that are onboard the Thingy52, and will be communicated to a nRF58240-DK through BLE transmission using Eddystone packets.


Data can be encoded into the *URL* parameter of an Eddystone broadcast. The Thingy52 will repeatedly load the data collected from its sensors into the *URL* parameter to be broadcasted using BLE. The nRF58240-DK will receive these packets, extract and interpret the data before transmitting it to the PC GUI using Serial UART communication.

The data received by the GUI will be displayed for a user to see, and will also be used in a data fusion algorithm to calculate the required R, G and B values for the RGB LEDs on the flower, and calculate the open/close of the flower petals. These values are published to an MQTT topic. An M5Core2 will be set up to be subscribed to that same topic, therefore receiving the RGB/Servo data. It will decode this, then send out a PWM signal to control the servo motor within the flower, and send a message over serial UART to the flower's RGB LED controller.

Message protocol diagrams for [BLE](https://github.com/harrysteel35/vulcan-blue/wiki/Bluetooth-Communication-Protocol) and [MQTT](https://github.com/harrysteel35/vulcan-blue/wiki/MQTT-Communication-Protocol) communications can be found on their respective subpages.