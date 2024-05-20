# System Requirements

The system will have two different modes of operation, Environmental and Motion. Both of these different modes will use different sensors to control the mechanical flower.

## Devices in Use

**Thingy:52**: This device contains many environmental sensors which will be used to control the mechanical flower. It will broadcast its data using *Eddystone* protocol.

**nRF52840-DK**: This device will act as a node to receive data via Bluetooth communication with a Thingy52 device using *Eddystone* communication protocol. It will send the received data to a PC GUI using serial UART communication. This serial data will be encoded in a JSON format.

**M5Core2**: This device will be used to control the colour and brightness of the RGB LEDs on the flower, and to also drive the servo motor (which controls the flower open/close) using the data which it receives from MQTT.






## Peripherals in use

**CCS811**: CO2 and TVOC Air Quality Sensor. This will be used in the data-fusion algorithm to open/close the petals of the mechanical flower when in environmental mode. The CO2 measurement will also be used to control the colour of the RGB LEDs onboard the flower when in Environmental mode.

**HTS221**: Capacitive digital sensor for relative humidity and temperature. Used to measure the humidity and control the brightness of RGB LEDs when the mechanical flower is in environmental mode.

**LPS22HB**: Air pressure and temperature sensor. Used to measure the temperature which is used in data-fusion algorithm to control open/close of the flower.

**LIS2DH12**: Three-Axis Linear Accelerometer. This will be used to change both the colour and brightness of the RGB LEDs and the open/close of the petals of the mechanical flower when in Motion mode.

