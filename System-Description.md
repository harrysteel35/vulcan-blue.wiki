# System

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



## System Diagrams


### Environmental Mode

The open/close of the petals will be dependent on readings from the TVOC readings from the CCS811 sensor onboard the Thingy:52. The brightness of the RGB LEDs will be dependent on the intensity of ambient light as measured by the BH1745NUC sensor onboard the Thingy:52, and colour of these RGB LEDs will change depending on the temperature as measured by the HTS221 sensor onboard the Thingy:52.

<img width="553" alt="System Diagram - Environmental" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/aea8552f-df07-41d0-8fd5-fa0f9c29d9ab">


### Manual Mode

No sensors are required for Manual Mode. The open/close of the petals, as well as the brightness and colour of the RGB LEDs will be controlled by the PC GUI.

<img width="419" alt="System Diagram - Manual" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/697f8c19-8504-4441-91ab-1816d78f0c7c">


### Extended Mode

If both of the Environmental and Manual modes are fully implemented, a third mode will be developed. In this extended mode, the open/close of the flower's petals will vary dependent on the proximity of a person to the flower, as measured by ultrasonic ranging using the HC-SR04 sensor. The colour and brightness of the flower's RGB LEDs will be dependent on the tilt of the Thingy:52 device in the X and Y directions as measured by the onboard accelerometer peripheral (from the LIS2DH12 device)

<img width="554" alt="System Diagram - Extended" src="https://github.com/harrysteel35/vulcan-blue/assets/107891717/98306b5a-3abe-48da-a7bc-f935aafa6767">
