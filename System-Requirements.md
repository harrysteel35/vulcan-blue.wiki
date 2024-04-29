# System Requirements

The system will have three different modes of operation, Environmental, Manual and Extended. Each of these different modes will use different sensors to control the mechanical flower.

## Devices in Use

**ESP32**: This device will be used as a peripheral. It will be subscribed to an MQTT topic, and will send any received messages to a Nucleo-L496ZG using UART.

**Nucleo-L496ZG**: This device will receive data from the ESP32 peripheral, and generate the appropriate PWM outputs to control the mechanical flower's servo motors and RGB LEDs.

**nRF52840-DK**: This device will act as a node to receive data via Bluetooth communication with a Thingy:52 device using iBeacon communication protocol. It will send the received data to a PC GUI using serial UART communication.

**M5Core2**: This device will be used to control the HC-SR04 ultrasonic ranging peripheral, and publish the data to MQTT.

**Thingy:52**: This device contains many environmental sensors which will be used to control the mechanical flower. It will broadcast its data using iBeacon protocol.




## Peripherals in use

**CCS811**: CO2 and TVOC Air Quality Sensor. This will be used to open/close the petals of the mechanical flower when in environmental mode.

**HTS221**: Capacitive digital sensor for relative humidity and temperature. Used to measure the temperature and control the colour of RGB LEDs when the mechanical flower is in environmental mode.

**BH1745NUC**: Colour Sensor. This device can measure the intensity of ambient light and will be used to control the brightness of the RGB LEDs of the mechanical flower when in environmental mode.

**HC-SR04**: Ultrasonic Distance Sensor. This device will be used to open/close the petals of the mechanical flower when it is in extended mode.

**LIS2DH12**: Three-Axis Linear Accelerometer. This will be used to change both the colour and brightness of the RGB LEDs on the mechanical flower when in extended mode.

