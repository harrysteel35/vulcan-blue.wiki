# System

The system will have three different modes of operation, Environmental, Manual and Extended. Each of these different modes will use different sensors to control the mechanical flower.

## Devices in Use

**ESP32**: This device will be used as a peripheral. It will be subscribed to an MQTT topic, and will send any received messages to a Nucleo-L496ZG using UART.

**Nucleo-L496ZG**: This device will receive data from the ESP32 peripheral, and generate the appropriate PWM outputs to control the mechanical flower's servo motors and RGB LEDs.

**nRF52840-DK**: This device will act as a node to receive data via Bluetooth communication with a Thingy:52 device using iBeacon communication protocol. It will send the received data to a PC GUI using serial UART communication.

**M5Core2**: This device will be used to control the HC-SR04 ultrasonic ranging peripheral, and publish the data to MQTT.

**Thingy:52**: This device contains many environmental sensors which will be used to control the mechanical flower. It will broadcast its data using iBeacon protocol.




## Peripherals in use

## System Diagrams

### Environmental Mode
<img width="553" alt="System Diagram - Environmental" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/aea8552f-df07-41d0-8fd5-fa0f9c29d9ab">

### Manual Mode
<img width="419" alt="System Diagram - Manual" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/697f8c19-8504-4441-91ab-1816d78f0c7c">

### Extended Mode
<img width="554" alt="System Diagram - Extended" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/98306b5a-3abe-48da-a7bc-f935aafa6767">
